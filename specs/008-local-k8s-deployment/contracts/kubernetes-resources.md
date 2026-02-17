# Kubernetes Resource Specifications

**Feature**: `008-local-k8s-deployment` | **Date**: 2026-02-15

This document defines the expected Kubernetes resources created by the Helm chart installation.

## Resource Inventory

| Resource Type | Name | Namespace |
| ------------- | ---- | --------- |
| Deployment | `todo-chatbot-frontend` | default |
| Deployment | `todo-chatbot-backend` | default |
| Service | `todo-chatbot-frontend-svc` | default |
| Service | `todo-chatbot-backend-svc` | default |
| Secret | `todo-chatbot-backend-secret` | default |

## Frontend Deployment Spec

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ release }}-frontend
  labels:
    app: frontend
    chart: todo-chatbot
spec:
  replicas: {{ frontend.replicaCount }}     # Default: 2
  selector:
    matchLabels:
      app: frontend
  template:
    metadata:
      labels:
        app: frontend
    spec:
      containers:
        - name: frontend
          image: "{{ frontend.image.repository }}:{{ frontend.image.tag }}"
          imagePullPolicy: {{ frontend.image.pullPolicy }}
          ports:
            - containerPort: {{ frontend.service.targetPort }}
          env:
            - name: NEXT_PUBLIC_API_BASE_URL
              value: "{{ frontend.env.apiBaseUrl }}"
          resources:
            requests:
              cpu: {{ frontend.resources.requests.cpu }}
              memory: {{ frontend.resources.requests.memory }}
            limits:
              cpu: {{ frontend.resources.limits.cpu }}
              memory: {{ frontend.resources.limits.memory }}
```

## Backend Deployment Spec

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ release }}-backend
  labels:
    app: backend
    chart: todo-chatbot
spec:
  replicas: {{ backend.replicaCount }}      # Default: 1
  selector:
    matchLabels:
      app: backend
  template:
    metadata:
      labels:
        app: backend
    spec:
      containers:
        - name: backend
          image: "{{ backend.image.repository }}:{{ backend.image.tag }}"
          imagePullPolicy: {{ backend.image.pullPolicy }}
          ports:
            - containerPort: {{ backend.service.targetPort }}
          envFrom:
            - secretRef:
                name: {{ release }}-backend-secret
          env:
            - name: ENVIRONMENT
              value: "{{ backend.env.environment }}"
            - name: DEBUG
              value: "{{ backend.env.debug }}"
          resources:
            requests:
              cpu: {{ backend.resources.requests.cpu }}
              memory: {{ backend.resources.requests.memory }}
            limits:
              cpu: {{ backend.resources.limits.cpu }}
              memory: {{ backend.resources.limits.memory }}
```

## Frontend Service Spec

```yaml
apiVersion: v1
kind: Service
metadata:
  name: {{ release }}-frontend-svc
spec:
  type: {{ frontend.service.type }}
  selector:
    app: frontend
  ports:
    - port: {{ frontend.service.port }}
      targetPort: {{ frontend.service.targetPort }}
      nodePort: {{ frontend.service.nodePort }}
      protocol: TCP
```

## Backend Service Spec

```yaml
apiVersion: v1
kind: Service
metadata:
  name: {{ release }}-backend-svc
spec:
  type: {{ backend.service.type }}
  selector:
    app: backend
  ports:
    - port: {{ backend.service.port }}
      targetPort: {{ backend.service.targetPort }}
      nodePort: {{ backend.service.nodePort }}
      protocol: TCP
```

## Backend Secret Spec

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: {{ release }}-backend-secret
type: Opaque
data:
  DATABASE_URL: {{ backend.env.databaseUrl | b64enc }}
  BETTER_AUTH_SECRET: {{ backend.env.betterAuthSecret | b64enc }}
  OPENAI_API_KEY: {{ backend.env.openaiApiKey | b64enc }}
```

## Dockerfile Specifications

### Frontend Dockerfile Contract

| Stage | Base Image | Purpose |
| ----- | ---------- | ------- |
| deps | `node:18-alpine` | Install npm dependencies |
| builder | `node:18-alpine` | Build Next.js standalone output |
| runner | `node:18-alpine` | Minimal production runtime |

- **Build args**: None required
- **Runtime env**: `NEXT_PUBLIC_API_BASE_URL` (set as build-time arg or runtime env)
- **Exposed port**: 3000
- **Entry point**: `node server.js` (standalone output)
- **Expected image size**: ~200MB

### Backend Dockerfile Contract

| Stage | Base Image | Purpose |
| ----- | ---------- | ------- |
| (single) | `python:3.12-slim` | Install deps and run application |

- **System dependencies**: `libpq-dev` (for psycopg2-binary)
- **Runtime env**: `DATABASE_URL`, `BETTER_AUTH_SECRET`, `OPENAI_API_KEY`, `ENVIRONMENT`, `DEBUG`
- **Exposed port**: 8000
- **Entry point**: `uvicorn src.api.main:app --host 0.0.0.0 --port 8000`
- **Expected image size**: ~300MB
