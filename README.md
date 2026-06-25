# MERN Ecommerce GitOps Repository

This repository contains the declarative Kubernetes manifests and Helm configurations for managing the deployment of the MERN stack ecommerce application in a production-ready, GitOps-managed Kubernetes cluster (specifically optimized for Amazon EKS).

---

## 📁 Repository Structure

```text
mern-ecommerce-gitops-exercise23/
├── helm/                          # Shared reusable Helm chart
│   ├── Chart.yaml                  # Chart metadata definition
│   ├── values.yaml                 # Default production-ready configurations
│   └── templates/                  # Manifest templates
│       ├── _helpers.tpl            # Helper definitions for naming and labeling
│       ├── configmap.yaml          # Env variables configuration map
│       ├── secret.yaml             # Sensitive environment variables secrets
│       ├── serviceaccount.yaml     # ServiceAccount with EKS IRSA support
│       ├── deployment.yaml         # App deployment with rolling updates & probes
│       ├── service.yaml            # Service specification (ClusterIP/NodePort)
│       ├── ingress.yaml            # Ingress configuration (AWS ALB Ingress Controller)
│       └── hpa.yaml                # Horizontal Pod Autoscaling limits
└── README.md                       # Comprehensive GitOps guide
```

---

## 🚀 Helm Command Guide

This Helm chart is designed as a **generic, reusable application deployment chart**. It is parametrized so that the same chart can deploy different services (such as frontend, backend, or mongodb) just by overriding the default parameters.

### 1. Installation
To install the chart manually with default values:
```bash
helm install mern-frontend ./helm -f values-frontend.yaml --namespace mern-app --create-namespace
```

### 2. Upgrade
To upgrade an existing release safely:
```bash
helm upgrade mern-frontend ./helm -f values-frontend.yaml --namespace mern-app
```

### 3. Dry-Run / Template Rendering
To render templates locally for testing:
```bash
helm template test-release ./helm -f values-frontend.yaml
```

---

## ⚙️ Reusability & Multi-Component Deployments

Since this chart is reusable, you can deploy different components of your MERN stack using specialized values files.

### Example Backend Config (`values-backend.yaml`):
```yaml
component: backend
replicaCount: 3

image:
  repository: 123456789012.dkr.ecr.us-east-1.amazonaws.com/mern-backend
  tag: v1.1.0

service:
  type: ClusterIP
  port: 5000

env:
  NODE_ENV: production
  PORT: "5000"
  MONGO_URI: mongodb://mongodb.mern-app.svc.cluster.local:27017/mern_ecommerce
  CLIENT_URL: https://ecommerce.mycompany.com

secretEnv:
  JWT_SECRET: "your_super_secret_jwt_key"
  SMTP_PASS: "smtp_pass"

resources:
  limits:
    cpu: 1000m
    memory: 1Gi
  requests:
    cpu: 250m
    memory: 256Mi

probes:
  liveness:
    path: /api/health
    initialDelaySeconds: 45
  readiness:
    path: /api/health
    initialDelaySeconds: 20
```

---

## ☁️ Amazon EKS Compatibility & Production Best Practices

This chart is fully optimized for running on **Amazon EKS**:

1. **AWS ALB Ingress Controller (AWS Load Balancer Controller)**:
   The `ingress.yaml` template has native support for Ingress annotations required by AWS Application Load Balancers. By enabling `ingress.enabled=true` and setting the correct ingress annotations, EKS automatically provisions an internet-facing or internal Application Load Balancer (ALB) and routes traffic to targets using their IP addresses.
2. **IAM Roles for Service Accounts (IRSA)**:
   By adding annotations to `serviceAccount.annotations`, such as `eks.amazonaws.com/role-arn: arn:aws:iam::<ACCOUNT_ID>:role/<ROLE_NAME>`, your pods can obtain fine-grained AWS IAM permissions using OpenID Connect (OIDC) federated credentials, avoiding hardcoded AWS access keys in secrets.
3. **Security Context**:
   The pods run as a non-root user (UID 1000) and drop all default Linux capabilities, aligning with AWS EKS security best practices.
4. **Rolling Updates**:
   Strategy is configured as `RollingUpdate` with `maxSurge: 25%` and `maxUnavailable: 0` to guarantee zero downtime. Also, configurations include a checksum hash of `configmap` and `secret` templates to force a rolling upgrade when environment configurations change.

---

## 🔄 GitOps & ArgoCD Integration

This repository acts as the single source of truth for the Kubernetes cluster state.

### 1. GitOps Workflow

```mermaid
graph LR
    Dev[Developer] -->|Push Code| AppRepo[App Code Repo]
    AppRepo -->|CI Pipeline Builds Docker Image| Registry[Container Registry ECR]
    AppRepo -->|CI Updates tag in GitOps Repo| GitOpsRepo[GitOps Manifest Repo]
    GitOpsRepo -->|ArgoCD Triggers Auto-Sync| EKS[Amazon EKS Cluster]
    Registry -->|EKS Pulls Image| EKS
```

1. Developers commit code to the Application Repository (`mern-ecommerce-devops`).
2. A CI workflow (GitHub Actions, GitLab CI, etc.) compiles, tests, and builds the container image.
3. The image is pushed to Amazon ECR (or Docker Hub) with a unique tag (e.g., git commit SHA).
4. The CI pipeline then edits the `values.yaml` (or values override files) inside this GitOps Repository (`mern-ecommerce-gitops-exercise23`), modifying the `image.tag` value.
5. ArgoCD detects the change in this GitOps Repository and applies the delta to the EKS cluster.

### 2. ArgoCD Application Configuration (Auto Sync)

Deploy this Helm chart via ArgoCD by using the following `Application` manifest:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: mern-frontend-prod
  namespace: argocd
spec:
  project: default
  source:
    repoURL: 'https://github.com/tharaneshtharanesh431-design/mern-ecommerce-gitops-exercise23.git'
    targetRevision: HEAD
    path: helm
    helm:
      valueFiles:
        - values-frontend.yaml
  destination:
    server: 'https://kubernetes.default.svc'
    namespace: mern-app
  syncPolicy:
    automated:
      prune: true        # Deletes resources no longer defined in Git
      selfHeal: true     # Reverts manual overrides in the cluster
    syncOptions:
      - CreateNamespace=true
```

To deploy the backend, define a similar application pointing to `values-backend.yaml` as the value file.
