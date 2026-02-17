# Data Model: Local Kubernetes Deployment

**Feature**: `008-local-k8s-deployment` | **Date**: 2026-02-15

> This feature does not modify any application data models. The "entities" below describe the infrastructure resources created and managed by this feature.

## Infrastructure Entities

### Container Image

Represents a Docker image built from application source code.

| Attribute | Description | Example |
| --------- | ----------- | ------- |
| name | Image repository name | `todo-frontend`, `todo-backend` |
| tag | Image version tag | `latest` |
| base | Base image used | `node:18-alpine`, `python:3.12-slim` |
| port | Exposed container port | `3000`, `8000` |
| build_context | Docker build context path | `./frontend`, `./backend` |

**Relationships**: Referenced by Kubernetes Deployment `.spec.containers[].image`

### Kubernetes Deployment

Declares the desired state for a set of identical pods.

| Attribute | Description | Frontend Default | Backend Default |
| --------- | ----------- | ---------------- | --------------- |
| name | Deployment name | `frontend` | `backend` |
| replicas | Desired pod count | `2` | `1` |
| image | Container image reference | `todo-frontend:latest` | `todo-backend:latest` |
| containerPort | Port the app listens on | `3000` | `8000` |
| imagePullPolicy | Image pull behavior | `Never` (local) | `Never` (local) |
| resources.requests.cpu | Minimum CPU | `100m` | `100m` |
| resources.requests.memory | Minimum memory | `128Mi` | `256Mi` |
| resources.limits.cpu | Maximum CPU | `500m` | `500m` |
| resources.limits.memory | Maximum memory | `512Mi` | `512Mi` |
| env | Environment variables | `NEXT_PUBLIC_API_BASE_URL` | `DATABASE_URL`, `BETTER_AUTH_SECRET`, `OPENAI_API_KEY`, `ENVIRONMENT` |

**Relationships**: Managed by Helm Release; exposes pods to Kubernetes Service via label selector.

### Kubernetes Service

Provides stable network endpoints for pods.

| Attribute | Description | Frontend Default | Backend Default |
| --------- | ----------- | ---------------- | --------------- |
| name | Service name | `frontend-svc` | `backend-svc` |
| type | Service type | `NodePort` | `NodePort` |
| port | Service port | `3000` | `8000` |
| targetPort | Pod container port | `3000` | `8000` |
| nodePort | Fixed NodePort | `30080` | `30800` |
| selector | Pod label match | `app: frontend` | `app: backend` |

**Relationships**: Routes traffic to Deployment pods matched by label selector.

### Kubernetes Secret

Stores sensitive configuration values.

| Attribute | Description |
| --------- | ----------- |
| name | `backend-secret` |
| type | `Opaque` |
| data.DATABASE_URL | Neon PostgreSQL connection string (base64-encoded) |
| data.BETTER_AUTH_SECRET | JWT signing secret (base64-encoded) |
| data.OPENAI_API_KEY | OpenAI API key (base64-encoded) |

**Relationships**: Referenced by Backend Deployment via `envFrom.secretRef`.

### Helm Chart

A package containing all Kubernetes resource templates.

| Attribute | Description | Value |
| --------- | ----------- | ----- |
| name | Chart name | `todo-chatbot` |
| version | Chart version | `0.1.0` |
| appVersion | Application version | `1.0.0` |
| type | Chart type | `application` |

**Relationships**: Contains all Deployment, Service, and Secret templates. Configured via values.yaml.

### Helm Release

An installed instance of the Helm chart in a cluster.

| Attribute | Description | Example |
| --------- | ----------- | ------- |
| name | Release name | `todo-chatbot` |
| namespace | K8s namespace | `default` |
| chart | Source chart | `helm/todo-chatbot` |
| values | Override values | Supplied via `--set` or values file |

**Relationships**: Creates and manages all K8s resources defined in the Helm Chart templates.

## Entity Relationship Diagram

```
Helm Chart
  └── Helm Release (installed instance)
        ├── Kubernetes Secret (backend-secret)
        ├── Kubernetes Deployment (frontend, 2 replicas)
        │     └── Container Image (todo-frontend:latest)
        ├── Kubernetes Deployment (backend, 1 replica)
        │     ├── Container Image (todo-backend:latest)
        │     └── envFrom → Kubernetes Secret
        ├── Kubernetes Service (frontend-svc, NodePort)
        │     └── selector → frontend Deployment pods
        └── Kubernetes Service (backend-svc, NodePort)
              └── selector → backend Deployment pods
```

## Application Data (Unchanged)

The following application entities exist in the external Neon PostgreSQL database and are **not modified** by this feature:

- **User** — user accounts with authentication credentials
- **Task** — todo items owned by users
- **Conversation** — AI chat conversations
- **Message** — individual messages within conversations

These are managed by the existing SQLModel ORM in the backend application code.
