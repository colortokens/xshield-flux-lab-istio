# xshield-flux-lab-istio

Flux GitOps for **Istio sidecar** control plane (`istio-base` + `istiod`). Sibling of [`xshield-flux-lab-contsec`](https://github.com/colortokens/xshield-flux-lab-contsec/blob/main/IMPLEMENTATION.md) (ColorTokens ct-contsec).

```text
Cluster ready
  → this repo: Istio Helm (istiod Ready) — updates ConfigMap istio / meshConfig
  → this repo: Flux Job rolls out istio-system Deployments
  → xshield-flux-lab-contsec: contsec + ALS already in istiod values
  → namespace onboarding / enforcement
```

This repo **owns** the `istio-system` Helm releases. Do **not** patch the `istio` ConfigMap from the contsec path — ALS providers live in `apps/istio/istiod/values.yaml` here.

Replace placeholders before use:

| Placeholder | Set to |
|-------------|--------|
| `<istio-chart-version>` in `apps/istio/base/helmrelease.yaml` and `apps/istio/istiod/helmrelease.yaml` | Same exact Istio chart semver in both files (e.g. `"1.30.0"`) |
| Git URLs in `clusters/*` | Your fork if not using `github.com/colortokens/*` |

## Layout

```text
apps/istio/                 # HelmRepository + base + istiod (+ meshConfig / ALS values)
apps/istio-rollout/         # Flux Job: kubectl -n istio-system rollout restart deploy
clusters/<name>/
  istio.yaml                # applies apps/istio
  istio-rollout.yaml        # dependsOn istio — restarts istio-system
```

**Cluster overlays:** `clusters/small-eks-yelb-amd-arm` includes a full `flux-system/` bootstrap tree. `clusters/canary-eks` is a slimmer overlay (istio + rollout only) for clusters where Flux is already bootstrapped elsewhere.

## istio-system will be rolled out (read this)

**Flux restarts Deployments in `istio-system` after Istio config changes.** That is intentional.

| Step | What happens |
|------|----------------|
| 1 | Kustomization **`istio`** applies HelmReleases → Helm updates ConfigMap `istio` / istiod from `apps/istio/istiod/values.yaml` |
| 2 | Kustomization **`istio-rollout`** (`dependsOn: istio`) runs Job **`istio-system-rollout`** |
| 3 | Job runs: `kubectl -n istio-system rollout restart deploy` (typically **istiod** pods recycle) |

**Expect brief control-plane disruption** when the rollout Job runs. Sidecar/data-plane pods are **not** restarted by this Job.

### When does the Job re-run?

Bump [`apps/istio-rollout/generation.yaml`](apps/istio-rollout/generation.yaml) `data.generation` in the **same commit** as any change to:

- `apps/istio/istiod/values.yaml` (meshConfig / ALS / extraStatTags)
- istiod or base chart `version` in the HelmReleases

Flux uses `force: true` so the Job is replaced when the generation annotation changes.

The Job image is `docker.io/alpine/kubectl` (multi-arch, `/bin/sh`). `bitnami/kubectl` no longer resolves on Docker Hub — if a rollout Job sits in `ImagePullBackOff`, that stale image is why.

```bash
# after push / reconcile
flux get kustomizations -n flux-system
# istio  Ready
# istio-rollout  Ready

kubectl -n flux-system get job istio-system-rollout
kubectl -n istio-system get pods
```

## One Flux bootstrap only (important)

**Do not run `flux bootstrap` twice on the same cluster** (once for istio, once for contsec).

A second bootstrap **repoints** `GitRepository/flux-system` at the new repo. With `prune: true`, Flux then **removes** the other stack (e.g. bootstrapping contsec after Istio can delete `istio-system` HelmReleases / the namespace).

### Check if Flux is already bootstrapped

Run these on the target cluster **before** any `flux bootstrap`:

```bash
# Controllers present?
kubectl get ns flux-system
kubectl -n flux-system get deploy

# Which Git repo owns the cluster? (this decides bootstrap vs second source)
kubectl -n flux-system get gitrepository flux-system \
  -o jsonpath='{.spec.url}{"\n"}{.spec.ref.branch}{"\n"}'

flux get sources git -n flux-system
flux get kustomizations -n flux-system
```

| Result | Meaning | Next step |
|--------|---------|-----------|
| `flux-system` namespace missing / `NotFound` | Flux **not** installed | Bootstrap **this** (istio) repo below |
| URL ends with `xshield-flux-lab-istio` | Flux already on **istio** | **Do not** re-bootstrap — add contsec as a second GitRepository ([contsec IMPLEMENTATION §4b](https://github.com/colortokens/xshield-flux-lab-contsec/blob/main/IMPLEMENTATION.md#4b-flux-already-bootstrapped-on-istio--add-this-repo-no-second-bootstrap)) |
| URL ends with `xshield-flux-lab-contsec` | Flux already on **contsec** | **Do not** bootstrap this repo — [add as second GitRepository](#add-this-repo-as-a-second-gitrepository-flux-already-on-contsec) below |
| URL is some other repo | Flux owned elsewhere | Do **not** re-bootstrap; add sources carefully or tear down first |

| Situation | What to do |
|-----------|------------|
| New cluster, nothing installed | Prefer bootstrap **this** (istio) repo first, then add contsec as a **second GitRepository** |
| Flux already on contsec | **Do not** bootstrap this repo — add it as a second GitRepository (below) |
| Flux already on istio | Add contsec as a second GitRepository (see [contsec IMPLEMENTATION §4b](https://github.com/colortokens/xshield-flux-lab-contsec/blob/main/IMPLEMENTATION.md#4b-flux-already-bootstrapped-on-istio--add-this-repo-no-second-bootstrap)) |

Preferred order: **Istio Ready → contsec**.

## Bootstrap (new cluster, no Flux yet)

If the [check above](#check-if-flux-is-already-bootstrapped) shows Flux is already installed, skip this section.

```bash
export GIT_TOKEN='<github-pat-read-write>'

flux bootstrap git \
  --url=https://github.com/colortokens/xshield-flux-lab-istio \
  --branch=main \
  --path=clusters/small-eks-yelb-amd-arm \
  --token-auth \
  --username=git \
  --password="${GIT_TOKEN}"
```

That path installs both **`istio`** and **`istio-rollout`**.

## Add this repo as a second GitRepository (Flux already on contsec)

When the [check](#check-if-flux-is-already-bootstrapped) shows Flux is already bootstrapped on [`xshield-flux-lab-contsec`](https://github.com/colortokens/xshield-flux-lab-contsec):

```bash
# Reuse bootstrap credentials if the PAT can read both Git repos
flux create source git xshield-flux-lab-istio \
  --namespace=flux-system \
  --url=https://github.com/colortokens/xshield-flux-lab-istio \
  --branch=main \
  --interval=1m \
  --secret-ref=flux-system

# Path ./apps/istio — HelmReleases directly (sourceRef is this GitRepository, not flux-system)
flux create kustomization istio \
  --namespace=flux-system \
  --source=GitRepository/xshield-flux-lab-istio \
  --path=./apps/istio \
  --prune=true \
  --wait=true \
  --interval=10m \
  --timeout=15m

# Optional: rollout Job after Istio Ready
flux create kustomization istio-rollout \
  --namespace=flux-system \
  --source=GitRepository/xshield-flux-lab-istio \
  --path=./apps/istio-rollout \
  --prune=true \
  --wait=true \
  --interval=30m \
  --timeout=10m \
  --depends-on=istio
```

YAML equivalent (commit into contsec cluster path):  
[`xshield-flux-lab-contsec/examples/istio-gitrepository.example.yaml`](https://github.com/colortokens/xshield-flux-lab-contsec/blob/main/examples/istio-gitrepository.example.yaml).

To add **contsec** when Flux is already on **this** (istio) repo, see [contsec IMPLEMENTATION §4b](https://github.com/colortokens/xshield-flux-lab-contsec/blob/main/IMPLEMENTATION.md#4b-flux-already-bootstrapped-on-istio--add-this-repo-no-second-bootstrap) or [`examples/contsec-gitrepository.example.yaml`](examples/contsec-gitrepository.example.yaml).

Apply examples with `kubectl apply -f` / `flux create` only. Do **not** move them into a directory that a Flux Kustomization applies — a pruning Kustomization would adopt and then delete those objects.

Verify Istio before retrying contsec:

```bash
flux get sources git -n flux-system
flux get kustomizations -n flux-system
flux get helmreleases -n istio-system
kubectl -n istio-system get deploy,pods
```

## Verify

```bash
kubectl -n istio-system get deploy,pods,svc
flux get helmreleases -n istio-system
flux get kustomizations -n flux-system
helm list -n istio-system
```

## Chart version

Set `<istio-chart-version>` in [`apps/istio/istiod/helmrelease.yaml`](apps/istio/istiod/helmrelease.yaml) and [`apps/istio/base/helmrelease.yaml`](apps/istio/base/helmrelease.yaml) (same value in both, e.g. `"1.30.0"`). Sidecar injection via classic `istio-injection=enabled` (not ambient-only). After bumping the pin, bump `apps/istio-rollout/generation.yaml` so Flux rolls out `istio-system`.

## ColorTokens ALS

[`apps/istio/istiod/values.yaml`](apps/istio/istiod/values.yaml) already includes `meshConfig.extensionProviders` for `ct-http-als` / `ct-tcp-als` → `collector.ct-system.svc.cluster.local:9999`.

Changing those values updates the Istio ConfigMap via Helm; bump **generation** so **Flux rolls out `istio-system` Deployments** and istiod loads the new mesh config.

Order still matters: **istiod can be Ready before contsec**, but ALS only delivers traffic after `collector` exists.

## Relationship to xshield-flux-lab-contsec

| Concern | Repo |
|---------|------|
| Istio CRDs + istiod + ALS values + **istio-system Deployment rollout** | **this repo** |
| ct-contsec HelmRelease, auth Secret, namespaces | `xshield-flux-lab-contsec` |
| ALS values snippet (copy source / reminder) | `xshield-flux-lab-contsec/apps/istio-config/` |

After adopting this repo, keep the snippet in `xshield-flux-lab-contsec` in sync when you change providers, or treat **this** `values.yaml` as source of truth.

## Security

See [SECURITY.md](SECURITY.md).
