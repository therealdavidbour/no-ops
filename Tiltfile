ARGOCD_VERSION = "v2.12.0"
ARGOCD_INSTALL_URL = "https://raw.githubusercontent.com/argoproj/argo-cd/{}/manifests/install.yaml".format(ARGOCD_VERSION)
ARGOCD_NAMESPACE = "argocd"
ARGOCD_PORT = 8090  # local port for ArgoCD UI

# ── 1. K3D cluster ────────────────────────────────────────────────────────────

local_resource(
    "k3d-cluster",
    cmd = "k3d cluster list | grep -q gitops || k3d cluster create --config bootstrap/k3d-config.yaml",
    labels = ["infra"],
)

# ── 2. ArgoCD install ─────────────────────────────────────────────────────────

local_resource(
    "argocd-namespace",
    cmd = "kubectl get namespace {} || kubectl create namespace {}".format(ARGOCD_NAMESPACE, ARGOCD_NAMESPACE),
    resource_deps = ["k3d-cluster"],
    labels = ["infra"],
)

local_resource(
    "argocd-install",
    cmd = "kubectl apply -n {} -f {}".format(ARGOCD_NAMESPACE, ARGOCD_INSTALL_URL),
    resource_deps = ["argocd-namespace"],
    labels = ["infra"],
)

local_resource(
    "argocd-config",
    cmd = "kubectl apply -f bootstrap/argocd/argocd-config.yaml",
    resource_deps = ["argocd-install"],
    labels = ["infra"],
)

local_resource(
    "argocd-ready",
    cmd = "kubectl rollout status deployment/argocd-server -n {} --timeout=120s".format(ARGOCD_NAMESPACE),
    resource_deps = ["argocd-config"],
    labels = ["infra"],
)

# ── 3. App-of-Apps bootstrap ──────────────────────────────────────────────────

local_resource(
    "argocd-bootstrap",
    cmd = "kubectl apply -f bootstrap.yaml",
    resource_deps = ["argocd-ready"],
    labels = ["infra"],
)

# ── 4. Local sync — ArgoCD renders local chart files without needing a Git push
#       This is the core of "GitOps even locally":
#       ArgoCD owns the resources; Tilt feeds it the local working tree. ────────

local_resource(
    "keycloak-sync",
    cmd = (
        "argocd app sync keycloak-local --local charts/keycloak " +
        "--helm-set-file values=environments/local/values.yaml " +
        "--assumeYes"
    ),
    deps = [
        "charts/keycloak",
        "environments/local/values.yaml",
    ],
    resource_deps = ["argocd-bootstrap"],
    labels = ["app"],
)

# ── 5. Port-forward ArgoCD UI ─────────────────────────────────────────────────

local_resource(
    "argocd-ui",
    serve_cmd = "kubectl port-forward svc/argocd-server -n {} {}:80".format(ARGOCD_NAMESPACE, ARGOCD_PORT),
    resource_deps = ["argocd-ready"],
    links = [link("http://localhost:{}".format(ARGOCD_PORT), "ArgoCD UI")],
    labels = ["infra"],
)
