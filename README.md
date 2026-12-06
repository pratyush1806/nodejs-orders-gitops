# NodeJS Orders App - GitOps
This repository contains Kubernetes deployment manifests for the nodejs-orders-app application. It serves as the single source of truth for application deployment configurations and is managed using GitOps principles with ArgoCD.

### Deployment
ArgoCD monitors the GitOps repository for changes.

Whenever Jenkins updates the application image version and pushes the changes to the repository, ArgoCD detects the changes and synchronizes the Kubernetes deployment.

### GitOps Workflow
Application CI and Kubernetes CD are maintained independently.

Jenkins is responsible for building and publishing application images, while ArgoCD is responsible for deploying and maintaining the desired application state in Kubernetes.

### Create an Argo CD Application.
```
kubectl apply -f argocd/nodejs-orders-app.yaml
```