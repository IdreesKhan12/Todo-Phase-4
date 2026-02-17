# Implementation Plan: Local Kubernetes Deployment

**Branch**: `008-local-k8s-deployment` | **Date**: 2026-02-15 | **Spec**: [spec.md](./spec.md)
**Input**: Feature specification from `/specs/008-local-k8s-deployment/spec.md`

## Summary

Transform the existing Phase III Todo Chatbot (Next.js frontend + FastAPI backend) into a containerized, locally-orchestrated Kubernetes deployment using Minikube and Helm, with AI-assisted DevOps tooling (kubectl-ai, kagent, Gordon). No application source code modifications — infrastructure files only. The Neon PostgreSQL database remains external. All Kubernetes manifests are AI-generated or Helm-templated.

## Technical Context

**Language/Version**: Python 3.12 (backend), Node.js 18 / TypeScript (frontend)
**Primary Dependencies**: FastAPI 0.115+, SQLModel 0.0.22+, Next.js 14.0.4, React 18.2, Docker, Minikube, Helm 3, kubectl-ai, kagent
**Storage**: Neon Serverless PostgreSQL (external, no changes)
**Testing**: Manual validation via `kubectl get pods/services`, `helm test`, browser access
**Target Platform**: Local Minikube cluster on developer machine (Linux WSL2)
**Project Type**: Web application (frontend + backend)
**Performance Goals**: Services healthy within 120s of deployment, scaling within 60s
**Constraints**: No app code changes, local-only deployment, no public registry, no CI/CD
**Scale/Scope**: 2 frontend replicas, 1 backend replica, single Minikube cluster

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle | Status | Notes |
| --------- | ------ | ----- |
| I. Spec-Driven Development | PASS | All work derived from approved spec `008-local-k8s-deployment/spec.md` |
| II. Agentic Execution | PASS | All infrastructure files generated via Claude Code + AI DevOps tools |
| III. Deterministic Development | PASS | Helm chart + values.yaml ensure reproducible deployments |
| IV. Security-First Design | PASS | Secrets managed via K8s Secrets; JWT auth unchanged; no new attack surface |
| V. Separation of Concerns | PASS | Infrastructure layer fully separated from application code (FR-013) |
| VI. Reviewability | PASS | Helm chart is auditable; AI prompt log tracks all decisions |
| VII–XI. AI/MCP Principles | N/A | Phase IV is infrastructure-only; no AI agent or MCP tool code changes |

**Post-Phase-1 Re-check**: All gates still PASS. No constitution violations.

## Project Structure

### Documentation (this feature)

```text
specs/008-local-k8s-deployment/
├── plan.md              # This file
├── research.md          # Phase 0 output — technology decisions
├── data-model.md        # Phase 1 output — infrastructure entities
├── quickstart.md        # Phase 1 output — deployment guide
├── contracts/           # Phase 1 output — Helm values schema, K8s resource specs
└── tasks.md             # Phase 2 output (created by /sp.tasks)
```

### Source Code (repository root)

```text
# Existing (UNCHANGED — FR-013)
backend/
├── src/
│   ├── api/             # FastAPI routes (tasks, chat, auth)
│   ├── auth/            # JWT authentication
│   ├── config/          # Settings (env vars)
│   ├── models/          # SQLModel models (task, user, conversation, message)
│   ├── services/        # Business logic
│   └── agent/           # AI agent + MCP server
├── main.py              # Entry point (uvicorn, port 8000)
├── requirements.txt     # Python dependencies
└── .env                 # Environment variables (not committed)

frontend/
├── src/
│   ├── app/             # Next.js App Router pages
│   ├── components/      # React components
│   ├── config/          # API config (NEXT_PUBLIC_API_BASE_URL)
│   ├── context/         # Auth + Theme contexts
│   └── services/        # Axios API client
├── package.json         # Node dependencies
├── next.config.js       # Next.js config (add standalone output)
└── .env                 # Environment variables (not committed)

# NEW — Infrastructure files
backend/Dockerfile                  # FastAPI container (Python 3.12-slim)
frontend/Dockerfile                 # Next.js container (node:18-alpine, standalone)
frontend/.dockerignore              # Exclude node_modules, .next, .env
backend/.dockerignore               # Exclude venv, __pycache__, .env

helm/
└── todo-chatbot/                   # Helm chart
    ├── Chart.yaml                  # Chart metadata
    ├── values.yaml                 # All configurable parameters
    ├── .helmignore                 # Helm ignore patterns
    └── templates/
        ├── _helpers.tpl            # Template helpers (labels, names)
        ├── frontend-deployment.yaml
        ├── frontend-service.yaml
        ├── backend-deployment.yaml
        ├── backend-service.yaml
        └── backend-secret.yaml     # K8s Secret for sensitive env vars

docs/
├── ai-prompt-log.md               # Documented AI tool interactions
└── reflection.md                   # "How AI-Assisted DevOps enables Infrastructure Automation"
```

**Structure Decision**: Infrastructure files are added alongside existing code. `backend/Dockerfile` and `frontend/Dockerfile` live in their respective service directories (Docker build context). The Helm chart lives at `helm/todo-chatbot/` at the repo root. Documentation deliverables live in `docs/`.

## Architecture

### Deployment Topology

```
┌─────────────────────────────────────────────────────────┐
│                    Developer Machine (WSL2)              │
│                                                         │
│  ┌───────────────────────────────────────────────────┐  │
│  │              Minikube Cluster                      │  │
│  │                                                    │  │
│  │  ┌──────────────────┐  ┌──────────────────┐       │  │
│  │  │ frontend-deploy  │  │ backend-deploy   │       │  │
│  │  │ (2 replicas)     │  │ (1 replica)      │       │  │
│  │  │ ┌──────────────┐ │  │ ┌──────────────┐ │       │  │
│  │  │ │ Next.js :3000│ │  │ │FastAPI :8000 │ │       │  │
│  │  │ └──────────────┘ │  │ └──────┬───────┘ │       │  │
│  │  └────────┬─────────┘  └────────┼─────────┘       │  │
│  │           │                     │                  │  │
│  │  ┌────────▼─────────┐  ┌───────▼──────────┐       │  │
│  │  │ frontend-svc     │  │ backend-svc      │       │  │
│  │  │ (NodePort:30080) │  │ (NodePort:30800) │       │  │
│  │  └────────┬─────────┘  └───────┬──────────┘       │  │
│  │           │                     │                  │  │
│  └───────────┼─────────────────────┼──────────────────┘  │
│              │                     │                     │
│   Browser ◄──┘                     │                     │
│   http://<minikube-ip>:30080       │                     │
│                                    │                     │
└────────────────────────────────────┼─────────────────────┘
                                     │
                           ┌─────────▼──────────┐
                           │  Neon PostgreSQL    │
                           │  (External managed) │
                           └────────────────────┘
```

### Service Communication Flow

1. **Browser → Frontend**: User accesses `http://<minikube-ip>:30080` → hits frontend NodePort service → routes to one of 2 frontend pods
2. **Browser → Backend**: Frontend JavaScript makes API calls to `http://<minikube-ip>:30800` → hits backend NodePort service → routes to backend pod
3. **Backend → Neon DB**: Backend pod connects to external Neon PostgreSQL via `DATABASE_URL` (outbound internet from Minikube)

### Key Design Decision: NodePort for Both Services

The frontend is a client-rendered application — API calls happen in the browser, not server-side. Therefore:
- Both frontend and backend need browser-accessible URLs
- NodePort services expose fixed ports on the Minikube node IP
- `NEXT_PUBLIC_API_BASE_URL` is set at build time to `http://<minikube-ip>:30800`
- CORS on the backend must allow `http://<minikube-ip>:30080`

Since CORS origins are hardcoded in the app code and we cannot modify app code (FR-013), we have two approaches:
1. **Port-forwarding approach**: Use `kubectl port-forward` to map services to `localhost:3000` and `localhost:8000`, matching existing CORS config
2. **Environment-aware CORS**: The backend already allows `http://localhost:3000` — if we access via localhost port-forward, it works without changes

**Selected approach**: NodePort services for K8s resource demonstration (important for judges), combined with `kubectl port-forward` for actual browser access to match existing CORS whitelist. The Helm values document both NodePort and port-forward access methods.

## Implementation Phases

### Phase 1: Containerization (FR-001, FR-002, FR-003)

**Objective**: Package both services as Docker images and load them into Minikube.

1. **Create `frontend/Dockerfile`** — Multi-stage build:
   - Stage 1 (`deps`): `node:18-alpine`, install dependencies from package.json
   - Stage 2 (`builder`): Copy source, run `next build` with standalone output
   - Stage 3 (`runner`): `node:18-alpine`, copy standalone output, expose 3000
   - Add `output: 'standalone'` to `next.config.js` (config-only change)

2. **Create `backend/Dockerfile`** — Single stage:
   - Base: `python:3.12-slim`
   - Install system deps for psycopg2-binary
   - Copy requirements.txt, pip install
   - Copy source code
   - Expose 8000, CMD: uvicorn

3. **Create `.dockerignore` files** for both services to exclude dev artifacts

4. **Build and load images**:
   ```
   docker build -t todo-frontend:latest ./frontend
   docker build -t todo-backend:latest ./backend
   minikube image load todo-frontend:latest
   minikube image load todo-backend:latest
   ```

**AI tool usage**: Docker AI (Gordon) assists with Dockerfile generation. Document in prompt log.

### Phase 2: Kubernetes Deployment (FR-004, FR-005, FR-006, FR-007)

**Objective**: Deploy containers to Minikube with proper services.

1. **Use kubectl-ai** to generate deployment manifests:
   - Frontend Deployment: 2 replicas, image `todo-frontend:latest`, port 3000
   - Backend Deployment: 1 replica, image `todo-backend:latest`, port 8000, env vars from Secret
   - Frontend Service: NodePort type, targetPort 3000
   - Backend Service: NodePort type, targetPort 8000

2. **Apply and validate**:
   - `kubectl apply -f` generated manifests
   - `kubectl get pods` — all Running
   - `kubectl get services` — NodePorts allocated
   - Access frontend via `minikube service frontend-svc --url`

**AI tool usage**: kubectl-ai generates deployment/service YAML. Document in prompt log.

### Phase 3: Helm Chart (FR-008, FR-009)

**Objective**: Package all K8s resources into a Helm chart.

1. **Create `helm/todo-chatbot/Chart.yaml`**: Chart metadata (name, version, description)

2. **Create `helm/todo-chatbot/values.yaml`**: Externalize all config:
   - `frontend.image.repository`, `frontend.image.tag`, `frontend.replicaCount`
   - `backend.image.repository`, `backend.image.tag`, `backend.replicaCount`
   - `frontend.service.type`, `frontend.service.port`, `frontend.service.nodePort`
   - `backend.service.type`, `backend.service.port`, `backend.service.nodePort`
   - `backend.env.databaseUrl`, `backend.env.betterAuthSecret`, `backend.env.openaiApiKey`
   - `frontend.env.apiBaseUrl`

3. **Create Helm templates** from the kubectl-ai generated manifests:
   - Replace hardcoded values with `{{ .Values.x.y }}` references
   - Add `_helpers.tpl` for common labels and name generation
   - Create `backend-secret.yaml` for sensitive environment variables

4. **Validate**:
   - `helm lint helm/todo-chatbot/`
   - `helm template todo-chatbot helm/todo-chatbot/` — dry-run render
   - `helm install todo-chatbot helm/todo-chatbot/ --set backend.env.databaseUrl=... --set backend.env.betterAuthSecret=...`
   - Verify all pods running and services accessible

### Phase 4: AI-Assisted Operations (FR-011, FR-012)

**Objective**: Demonstrate kubectl-ai and kagent for operational tasks.

1. **kubectl-ai operations**:
   - Scale frontend to 3 replicas: `kubectl-ai "scale frontend deployment to 3 replicas"`
   - Debug scenario: Intentionally set wrong image tag, use kubectl-ai to diagnose, then fix
   - Log all prompts and outputs

2. **kagent operations**:
   - Cluster health analysis: Request overall health report
   - Resource optimization: Request suggestions for resource limits/requests
   - Log all prompts and outputs

### Phase 5: Documentation (FR-014, FR-015)

**Objective**: Produce all documentation deliverables.

1. **AI Prompt Log** (`docs/ai-prompt-log.md`):
   - Timestamped entries for every Gordon, kubectl-ai, and kagent interaction
   - Format: Tool | Prompt | Output | Outcome
   - Minimum 5 entries across 2+ tools

2. **Deployment Proof**:
   - Capture `kubectl get pods -o wide` output
   - Capture `kubectl get services` output
   - Capture `helm list` output

3. **Reflection** (`docs/reflection.md`):
   - Title: "How AI-Assisted DevOps enables Infrastructure Automation"
   - Specific examples from this project
   - Comparison of AI-assisted vs manual YAML authoring

## Validation Strategy

| Validation | Command | Expected Result |
| ---------- | ------- | --------------- |
| Docker build (frontend) | `docker build -t todo-frontend:latest ./frontend` | Image builds successfully |
| Docker build (backend) | `docker build -t todo-backend:latest ./backend` | Image builds successfully |
| Docker run (frontend) | `docker run -p 3000:3000 todo-frontend:latest` | Serves UI on localhost:3000 |
| Docker run (backend) | `docker run -p 8000:8000 --env-file backend/.env todo-backend:latest` | API responds on localhost:8000 |
| Image load | `minikube image load todo-frontend:latest todo-backend:latest` | Images available in Minikube |
| Helm lint | `helm lint helm/todo-chatbot/` | No errors |
| Helm install | `helm install todo-chatbot helm/todo-chatbot/ --set ...` | All resources created |
| Pods running | `kubectl get pods` | All pods Running, containers ready |
| Services up | `kubectl get services` | NodePort services with allocated ports |
| Frontend accessible | `kubectl port-forward svc/frontend-svc 3000:3000` | UI loads in browser |
| Backend accessible | `kubectl port-forward svc/backend-svc 8000:8000` | API responds to health check |
| Full app functional | Login, create task, chat | End-to-end works identical to Phase III |
| Helm uninstall | `helm uninstall todo-chatbot` | All resources cleanly removed |
| Scale test | `kubectl scale deployment frontend --replicas=3` | 3 pods running within 60s |

## Risk Analysis

| Risk | Likelihood | Impact | Mitigation |
| ---- | ---------- | ------ | ---------- |
| Minikube resource exhaustion (CPU/RAM) | Medium | High — pods crash | Set resource requests/limits in Helm values; document minimum Minikube allocation (2 CPU, 4GB) |
| Neon DB unreachable from Minikube | Low | High — backend fails | Minikube uses host network for outbound by default; document DNS/firewall requirements |
| Next.js standalone build fails | Low | Medium — blocks containerization | Test `next build` locally before Docker; ensure `output: 'standalone'` is correctly set |

## Complexity Tracking

No constitution violations to justify.

## Follow-ups

- Phase V will take this Helm chart and deploy to a cloud Kubernetes service (EKS, GKE, or AKS)
- Consider adding liveness/readiness probes in Helm templates for production readiness
- CORS configuration could be made environment-aware via env variable in future phases
