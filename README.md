# Multi-Tier Microservices on Docker & Azure Kubernetes Service (AKS)

Containerization and orchestration workflow packaging a multi-tier application into lightweight Docker images and deploying them onto Azure Kubernetes Service (AKS).

## Key Implementations
- **Multi-Stage Dockerfiles:** Separated `builder` and minimal `runner` stages to eliminate build dependencies from production images and reduce image size.
- **Azure Container Registry (ACR):** Version-tagged image builds pushed to private ACR repositories with secure AKS pull integration.
- **Kubernetes Orchestration (AKS):** Declarative YAML manifests managing Namespaces, Deployments (rolling updates & rollbacks), `ClusterIP` / `LoadBalancer` Services, ConfigMaps, and Secrets.
- **Troubleshooting & Resilience:** Tested self-healing replica sets, readiness/liveness probes, and root-cause debugging (`kubectl describe`, `kubectl logs --previous`, `kubectl rollout undo`).

## Folder Structure
- `/docker` – Multi-stage `Dockerfile` examples and `.dockerignore` configurations.
- `/k8s-manifests` – Deployment, Service, ConfigMap, and Secret YAML templates.
