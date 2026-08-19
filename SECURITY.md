# Security Policy

## Supported versions

This repository is a **reference lab** for Flux GitOps with upstream Istio Helm charts. Security fixes apply to the latest `main` branch.

## Reporting a vulnerability

If you discover a security issue in this repository:

1. **Do not** open a public GitHub issue for credential leaks or exploitable flaws.
2. Contact ColorTokens through your usual support or security channel, or email security@colortokens.com if you have no other contact.

We will acknowledge reports within a reasonable timeframe.

## Secrets in Git

**Never commit:**

- Git personal access tokens used by Flux `GitRepository` sources
- Registry pull credentials, TLS private keys, or kubeconfig files

Flux bootstrap credentials live in cluster Secret `flux-system` only.

If you accidentally commit a secret:

1. Revoke and rotate the token at your Git host.
2. Remove it from Git history before the repository is public.

## Istio upstream

Istio chart artifacts are pulled from `istio-release.storage.googleapis.com`. Report Istio CVEs to the [Istio security process](https://istio.io/latest/about/security-vulnerabilities/).
