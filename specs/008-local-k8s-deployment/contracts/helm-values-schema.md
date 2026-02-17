# Helm Values Schema: todo-chatbot

**Feature**: `008-local-k8s-deployment` | **Date**: 2026-02-15

This document defines the contract for the Helm chart's `values.yaml` — all configurable parameters, their types, defaults, and descriptions.

## values.yaml Structure

```yaml
# Frontend Configuration
frontend:
  replicaCount: 2                    # Number of frontend pod replicas (FR-004: minimum 2)
  image:
    repository: todo-frontend        # Docker image name
    tag: latest                      # Image tag
    pullPolicy: Never                # Never pull from registry (local images only)
  service:
    type: NodePort                   # Service type (NodePort for Minikube access)
    port: 3000                       # Service port
    targetPort: 3000                 # Container port
    nodePort: 30080                  # Fixed NodePort for predictable access
  resources:
    requests:
      cpu: 100m                      # Minimum CPU
      memory: 128Mi                  # Minimum memory
    limits:
      cpu: 500m                      # Maximum CPU
      memory: 512Mi                  # Maximum memory
  env:
    apiBaseUrl: ""                   # NEXT_PUBLIC_API_BASE_URL (set at install time)

# Backend Configuration
backend:
  replicaCount: 1                    # Number of backend pod replicas (FR-005: minimum 1)
  image:
    repository: todo-backend         # Docker image name
    tag: latest                      # Image tag
    pullPolicy: Never                # Never pull from registry (local images only)
  service:
    type: NodePort                   # Service type (NodePort for Minikube access)
    port: 8000                       # Service port
    targetPort: 8000                 # Container port
    nodePort: 30800                  # Fixed NodePort for predictable access
  resources:
    requests:
      cpu: 100m                      # Minimum CPU
      memory: 256Mi                  # Minimum memory
    limits:
      cpu: 500m                      # Maximum CPU
      memory: 512Mi                  # Maximum memory
  env:
    databaseUrl: ""                  # DATABASE_URL — Neon connection string (SENSITIVE)
    betterAuthSecret: ""             # BETTER_AUTH_SECRET — JWT signing secret (SENSITIVE)
    openaiApiKey: ""                 # OPENAI_API_KEY — OpenAI key (SENSITIVE)
    environment: "production"        # ENVIRONMENT setting
    debug: "false"                   # DEBUG flag
```

## Parameter Reference

| Path | Type | Default | Required at Install | Description |
| ---- | ---- | ------- | ------------------- | ----------- |
| `frontend.replicaCount` | int | `2` | No | Frontend pod replicas |
| `frontend.image.repository` | string | `todo-frontend` | No | Frontend image name |
| `frontend.image.tag` | string | `latest` | No | Frontend image tag |
| `frontend.image.pullPolicy` | string | `Never` | No | Image pull policy |
| `frontend.service.type` | string | `NodePort` | No | K8s service type |
| `frontend.service.port` | int | `3000` | No | Service port |
| `frontend.service.targetPort` | int | `3000` | No | Container port |
| `frontend.service.nodePort` | int | `30080` | No | NodePort port number |
| `frontend.resources.requests.cpu` | string | `100m` | No | CPU request |
| `frontend.resources.requests.memory` | string | `128Mi` | No | Memory request |
| `frontend.resources.limits.cpu` | string | `500m` | No | CPU limit |
| `frontend.resources.limits.memory` | string | `512Mi` | No | Memory limit |
| `frontend.env.apiBaseUrl` | string | `""` | **Yes** | Backend API URL for browser calls |
| `backend.replicaCount` | int | `1` | No | Backend pod replicas |
| `backend.image.repository` | string | `todo-backend` | No | Backend image name |
| `backend.image.tag` | string | `latest` | No | Backend image tag |
| `backend.image.pullPolicy` | string | `Never` | No | Image pull policy |
| `backend.service.type` | string | `NodePort` | No | K8s service type |
| `backend.service.port` | int | `8000` | No | Service port |
| `backend.service.targetPort` | int | `8000` | No | Container port |
| `backend.service.nodePort` | int | `30800` | No | NodePort port number |
| `backend.resources.requests.cpu` | string | `100m` | No | CPU request |
| `backend.resources.requests.memory` | string | `256Mi` | No | Memory request |
| `backend.resources.limits.cpu` | string | `500m` | No | CPU limit |
| `backend.resources.limits.memory` | string | `512Mi` | No | Memory limit |
| `backend.env.databaseUrl` | string | `""` | **Yes** | Neon PostgreSQL URL |
| `backend.env.betterAuthSecret` | string | `""` | **Yes** | JWT secret |
| `backend.env.openaiApiKey` | string | `""` | **Yes** | OpenAI API key |
| `backend.env.environment` | string | `production` | No | Environment name |
| `backend.env.debug` | string | `false` | No | Debug mode |

## Install Command Contract

```bash
helm install todo-chatbot helm/todo-chatbot/ \
  --set backend.env.databaseUrl="<NEON_DATABASE_URL>" \
  --set backend.env.betterAuthSecret="<JWT_SECRET>" \
  --set backend.env.openaiApiKey="<OPENAI_KEY>" \
  --set frontend.env.apiBaseUrl="http://$(minikube ip):30800"
```

## Upgrade Command Contract

```bash
helm upgrade todo-chatbot helm/todo-chatbot/ \
  --set frontend.replicaCount=3 \
  --reuse-values
```

## Uninstall Command Contract

```bash
helm uninstall todo-chatbot
```
