# glpi-gitops-cicd

GitOps state for the GLPI 12 deployment. **ArgoCD is the only writer to the
cluster**; this repo is the only thing ArgoCD reads values from.

```
glpi-app-cicd (Jenkins)  ──build/push──►  Docker Hub
        │                                     │
        │ commit digest                       │ pull
        ▼                                     ▼
glpi-gitops-cicd  ──ArgoCD sync──►  k3s  ◄── glpi-chart-cicd (renders)
```

| File | Purpose |
|---|---|
| `values-prod.yaml` | Production overrides. CI rewrites only `.image.tag` and `.nginx.image.tag`. |
| `argocd/application.yaml` | The ArgoCD Application (chart repo + this repo as a second source). |
| `k8s/secret.example.yaml` | Template for the Secret the chart expects. **Never commit real values.** |

## What CI does

`ci/publish.sh` pushes the images and records their manifest digests.
`ci/bump.sh` then changes exactly four keys in `values-prod.yaml`:

```yaml
image.tag:        "12.0.2@sha256:<php digest>"
nginx.image.tag:  "12.0.2@sha256:<nginx digest>"
```

ArgoCD notices the commit and rolls the Deployment. Rollback is
`git revert <commit>` — no imperative commands, no drift.

## Bootstrap (once)

```bash
# 1. Namespace + credentials (do NOT commit the real values)
kubectl create namespace glpi
kubectl -n glpi create secret generic my-test-app-auth \
  --from-literal=mariadb-user-password='<user-pw>' \
  --from-literal=mariadb-root-password='<root-pw>' \
  --from-literal=mariadb-replication-password='<repl-pw>' \
  --from-literal=valkey-password='<valkey-pw>'

# 2. Register the app (needs ArgoCD's repo credentials if the repos are private;
#    these are public, so nothing extra is required)
kubectl apply -f argocd/application.yaml

# 3. Watch it converge
argocd app get glpi --refresh
```

The first sync runs the chart's hook chain: `verify-dir` → `db-install` →
`db-configure` → `cache`. It only goes green once the image contains the five
`glpi-*.sh` scripts (still an open item — see `glpi-app-cicd/ROADMAP.md`, step 4).
