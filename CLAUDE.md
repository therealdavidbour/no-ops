# Project Overview
This repository will be used to perform continuous integration (CI) and continous delivery (CD) of the open source software, Keycloak. The repository will use GitOps as the delivery mechanism and semvar for versioning releases. ArgoCD will be used as the GitOps CD tool while Github Actions will be used as the CI runner.

# Infrastructure
- "In local development, we will use K3D with Tilt"
- "In production, we should be able to deploy using the same settings we used in K3D but with different variables."
- "Helm charts using statefulsets will be used to deploy Keycloak"
- "ArgoCD applicationsets should be used for managing multiple Keycloak environments"
- "Environment promotion should only involve copying configurations to different environment folders"

# Workflow Preferences
- "Don't commit unless asked"
- "Prefer editing existing code over abstractions"
- "Prefer simplicity before deciding on edge cases"
