# Research: Local Kubernetes Deployment

**Feature**: `008-local-k8s-deployment` | **Date**: 2026-02-15

## R1: Next.js Docker Containerization Strategy

**Decision**: Multi-stage Docker build with standalone output mode

**Rationale**: Next.js 14 supports `output: 'standalone'` in next.config.js, which produces a minimal self-contained build. A multi-stage build (Stage 1: install + build, Stage 2: copy standalone output) reduces the final image size from ~1GB to ~200MB. The standalone server includes its own HTTP server, eliminating the need for `node_modules` in production.

**Alternatives considered**:
- Single-stage build with full node_modules: Simpler but produces ~1GB images, wasteful for K8s
- Static export (`next export`): Not viable — the app uses server-side features and dynamic routes
- Custom Node.js server: Unnecessary complexity — standalone output handles this

**Key implementation details**:
- Base image: `node:18-alpine` (matches Next.js 14 requirements, small footprint)
- Must add `output: 'standalone'` to `next.config.js` (configuration-only change, not business logic)
- Environment variables passed at runtime via `NEXT_PUBLIC_API_BASE_URL`
- Exposes port 3000

## R2: FastAPI Docker Containerization Strategy

**Decision**: Single-stage Python slim image with pip install

**Rationale**: The backend has a straightforward `requirements.txt` with no native compilation steps beyond `psycopg2-binary` (which ships pre-compiled wheels). A slim Python image keeps size manageable (~300MB). No multi-stage needed since there's no separate build step.

**Alternatives considered**:
- Alpine-based Python: Smaller but requires manual compilation of many wheels (psycopg2-binary, cryptography) — not worth the complexity
- Distroless Python: Minimal attack surface but makes debugging harder, overkill for hackathon local deployment
- Multi-stage with poetry/pipenv: Unnecessary — project uses plain requirements.txt

**Key implementation details**:
- Base image: `python:3.12-slim`
- Copy requirements.txt, install deps, copy source
- Entry point: `uvicorn src.api.main:app --host 0.0.0.0 --port 8000`
- Environment variables: DATABASE_URL, BETTER_AUTH_SECRET, OPENAI_API_KEY, ENVIRONMENT
- Exposes port 8000

## R3: Minikube Image Loading Strategy

**Decision**: Use `minikube image load` to transfer locally-built images

**Rationale**: Minikube provides `minikube image load <image>` which copies Docker images from the host Docker daemon into Minikube's internal container runtime. Combined with `imagePullPolicy: Never` in K8s manifests, this avoids any registry dependency.

**Alternatives considered**:
- `eval $(minikube docker-env)`: Builds directly inside Minikube's Docker daemon — faster but fragile (requires running eval in every shell session)
- Local registry (localhost:5000): More production-like but adds unnecessary complexity for a hackathon
- `minikube image build`: Builds directly in Minikube — possible but less flexible than building on host first

## R4: Kubernetes Service Networking for Frontend-Backend Communication

**Decision**: Backend exposed as ClusterIP service; frontend configured with backend's service DNS name at build time

**Rationale**: Within Kubernetes, services are discoverable via DNS (`<service-name>.<namespace>.svc.cluster.local`). However, since Next.js renders in the browser (client-side API calls), the frontend needs to reach the backend from outside the cluster via the Minikube-exposed backend service URL. The `NEXT_PUBLIC_API_BASE_URL` must point to the Minikube-accessible backend URL.

**Key insight**: The frontend makes API calls from the browser, not from the pod. Therefore:
- Backend needs a NodePort service (or Minikube tunnel) so the browser can reach it
- Frontend also needs a NodePort service for browser access
- `NEXT_PUBLIC_API_BASE_URL` must be set to the backend's NodePort URL (e.g., `http://<minikube-ip>:<backend-nodeport>`)

**Alternatives considered**:
- Backend as ClusterIP only + frontend server-side proxy: Would require modifying application code (violates FR-013)
- Ingress controller: Out of scope per spec
- Minikube tunnel for both: Viable but NodePort is simpler and more transparent for demonstration

## R5: Helm Chart Structure

**Decision**: Single umbrella chart with sub-templates for frontend and backend

**Rationale**: A single Helm chart manages both services as a unified release. Using Helm's template helpers (`_helpers.tpl`), each resource (deployments, services) is templated with values from `values.yaml`. This matches FR-008 (single `helm install`) and FR-009 (all config in values.yaml).

**Structure**:
```
helm/todo-chatbot/
├── Chart.yaml
├── values.yaml
├── templates/
│   ├── _helpers.tpl
│   ├── frontend-deployment.yaml
│   ├── frontend-service.yaml
│   ├── backend-deployment.yaml
│   ├── backend-service.yaml
│   └── backend-secret.yaml
└── .helmignore
```

**Alternatives considered**:
- Separate charts per service: Over-engineered for 2 services, complicates `helm install`
- Subchart architecture: Appropriate for larger systems but unnecessary here
- Kustomize instead of Helm: Doesn't meet Helm requirement from spec

## R6: Environment Variable and Secret Management in K8s

**Decision**: Kubernetes Secret for sensitive values, ConfigMap for non-sensitive values, both managed via Helm values.yaml

**Rationale**: Secrets (DATABASE_URL, BETTER_AUTH_SECRET, OPENAI_API_KEY) must be base64-encoded in K8s Secret resources. Non-sensitive config (ENVIRONMENT, DEBUG, NEXT_PUBLIC_API_BASE_URL) can go in ConfigMap or directly in pod env. Helm's `values.yaml` holds the placeholder structure; actual secret values are supplied at install time via `--set` flags or a separate values file not committed to git.

**Alternatives considered**:
- All in ConfigMap: Insecure for secrets
- External Secrets Operator: Over-engineered for local deployment
- Hardcoded in Deployment manifests: Not configurable, violates FR-009

## R7: CORS Configuration for Kubernetes Deployment

**Decision**: Add Minikube NodePort URLs to CORS allow_origins list via environment variable

**Rationale**: The backend currently hardcodes CORS origins. In K8s, the frontend's accessible URL will be `http://<minikube-ip>:<frontend-nodeport>`. Rather than modifying application code, we pass an additional CORS origin via environment variable. However, the current code hardcodes origins — this is a configuration-level concern. We need a `CORS_ORIGINS` environment variable or we accept the existing localhost:3000 origin and ensure the frontend NodePort maps to port 3000. The simplest approach: use NodePort 30000 for frontend and configure the frontend's API URL, then use the existing `localhost:3000` CORS entry since Minikube with port-forward can map to localhost:3000.

**Implementation approach**: Use `minikube service` or `kubectl port-forward` to access services. The `minikube service` command provides a URL that the browser uses. Since CORS origins are hardcoded, the cleanest solution without modifying app code is to use `kubectl port-forward` to map backend to `localhost:8000` and frontend to `localhost:3000`, which matches existing CORS config. Alternatively, Minikube's NodePort with the app code's existing CORS entries for localhost will work.

## R8: AI DevOps Tools Integration Plan

**Decision**: Use each tool for its strongest use case, document all interactions

**kubectl-ai usage plan**:
1. Generate initial Kubernetes Deployment YAML for frontend
2. Generate initial Kubernetes Deployment YAML for backend
3. Scale frontend deployment to 3 replicas
4. Debug a pod failure scenario (intentionally misconfigure, then fix)

**kagent usage plan**:
1. Analyze cluster health after initial deployment
2. Get resource optimization suggestions for pod resource limits

**Gordon (Docker AI) usage plan**:
1. Generate or review Dockerfile for frontend
2. Generate or review Dockerfile for backend

**Prompt log format**: Markdown document with timestamped entries, each containing: tool name, prompt input, output/result, and outcome assessment.
