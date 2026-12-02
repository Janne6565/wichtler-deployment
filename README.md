# wichtler-deployment

Kustomize manifests for [Wichtler](https://wichtler.jannekeipert.de), reconciled by ArgoCD
(registered in `cluster-deployment` as `apps/wichtler.yaml`, namespace `wichtler`).

- `base/`: backend, frontend (nginx-unprivileged), Postgres 18 StatefulSet, security headers.
- `overlays/main/`: namespace, ingress with a per-host cert-manager certificate, sealed secrets
  and the image pins that CI in `wichtler-backend` / `wichtler-frontend` rewrites on every push.

Secrets are SealedSecrets only. The OAuth client in `wichtler-oauth-secret` must match the
`WICHTLER_OAUTH_*` keys in cluster-deployment's `authentik-secrets`.
