# no-ops

GitOps delivery for Keycloak using ArgoCD, Helm, and GitHub Actions.

## Prerequisites

| Tool | Purpose |
|------|---------|
| [k3d](https://k3d.io) | Local Kubernetes cluster |
| [Tilt](https://tilt.dev) | Local dev orchestration |
| [kubectl](https://kubernetes.io/docs/tasks/tools/) | Kubernetes CLI |
| [Helm](https://helm.sh) | Chart rendering and linting |
| [ArgoCD CLI](https://argo-cd.readthedocs.io/en/stable/cli_installation/) | Local app sync |

## Local development

```bash
tilt up
```

That's it. Tilt will:

1. Create a K3D cluster named `gitops` (if it doesn't exist)
2. Install ArgoCD into the cluster
3. Apply `bootstrap.yaml` to start the App-of-Apps
4. Watch `charts/keycloak/` and `environments/local/values.yaml` — any change triggers `argocd app sync --local`, so ArgoCD reconciles immediately without a Git push

The ArgoCD UI is available at **http://localhost:8090** once the stack is ready.
Default credentials: `admin` / retrieve with:

```bash
kubectl get secret argocd-initial-admin-secret -n argocd \
  -o jsonpath="{.data.password}" | base64 -d
```

## Repository layout

```
bootstrap.yaml              # Seed: apply once to register the App-of-Apps with ArgoCD
bootstrap/
  k3d-config.yaml           # K3D cluster definition
  argocd/
    argocd-config.yaml      # ArgoCD server config (insecure mode for local nginx TLS offload)
apps/
  keycloak-appset.yaml      # ApplicationSet — one ArgoCD App per environments/*/
charts/keycloak/            # Keycloak Helm chart (StatefulSet-based)
environments/
  local/                    # start-dev, embedded H2, no TLS
  staging/                  # start, postgres, auto-generated TLS cert
  production/               # start, postgres, 3 replicas, strict hostname
.github/workflows/
  ci.yaml                   # Helm lint + render on PR; staging promotion PR on tag push
```

## Adding a new environment

1. Create `environments/<name>/config.yaml` with the cluster URL and namespace:

```yaml
environment: <name>
clusterURL: https://<cluster-api-endpoint>
namespace: keycloak
```

2. Create `environments/<name>/values.yaml` with environment-specific overrides.
3. Register the target cluster with ArgoCD:

```bash
argocd cluster add <kubectl-context-name> --name <name>
```

4. Open a PR — ArgoCD will pick up the new Application automatically on merge.

## Promoting a release

**Staging** is promoted automatically when a semver tag is pushed:

```bash
git tag v26.1.0
git push origin v26.1.0
```

GitHub Actions opens a PR that bumps the image tag in `environments/staging/values.yaml`. Merging it triggers ArgoCD to sync staging.

**Production** promotion is manual — copy staging values into production and open a PR:

```bash
cp environments/staging/values.yaml environments/production/values.yaml
# adjust replicas, hostname, resource limits as needed
git checkout -b db/promote-production-26.1.0
git add environments/production/values.yaml
git commit -m "chore: promote keycloak 26.1.0 to production"
git push origin db/promote-production-26.1.0
```

ArgoCD syncs production automatically after the PR is merged.
