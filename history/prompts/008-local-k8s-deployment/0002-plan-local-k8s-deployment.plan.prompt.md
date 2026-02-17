---
id: "0002"
title: "Plan Local K8s Deployment Architecture"
stage: plan
date: 2026-02-15
surface: agent
model: claude-opus-4-6
feature: 008-local-k8s-deployment
branch: 008-local-k8s-deployment
user: idrees_khan
command: /sp.plan
labels: ["kubernetes", "docker", "helm", "minikube", "architecture", "infrastructure"]
links:
  spec: specs/008-local-k8s-deployment/spec.md
  ticket: null
  adr: null
  pr: null
files:
  - specs/008-local-k8s-deployment/plan.md
  - specs/008-local-k8s-deployment/research.md
  - specs/008-local-k8s-deployment/data-model.md
  - specs/008-local-k8s-deployment/quickstart.md
  - specs/008-local-k8s-deployment/contracts/helm-values-schema.md
  - specs/008-local-k8s-deployment/contracts/kubernetes-resources.md
tests:
  - Constitution check passed (all 6 applicable principles PASS, 5 N/A)
  - Post-Phase-1 re-check passed
---

## Prompt

/sp.plan

Create:
- Architecture sketch (local cloud-native deployment layout)
- Infrastructure section structure
- Implementation approach
- Validation and quality assurance strategy

Architecture sketch:
Design a local cloud-native architecture where:

- Next.js frontend runs in a Kubernetes Deployment (2 replicas)
- FastAPI backend runs in a Kubernetes Deployment (1+ replica)
- Services manage internal communication
- Docker images are built locally and loaded into Minikube
- Helm chart manages all Kubernetes resources
- kubectl-ai and kagent assist with deployment, scaling, debugging, and optimization
- Neon PostgreSQL remains external managed database
- Application is exposed locally using Minikube service

Section structure:

1. Infrastructure Overview
2. Containerization Strategy
3. Local Kubernetes Cluster Setup (Minikube)
4. Kubernetes Resource Design (Deployments, Services)
5. Helm Chart Structure and Templating
6. AI-Assisted DevOps Workflow
7. Deployment Validation Strategy
8. Operational Testing & Scaling Strategy
9. Risk Analysis and Mitigation

Implementation approach:

Phase 1 – Containerization
- Generate Dockerfiles for frontend and backend
- Build images locally
- Load images into Minikube

Phase 2 – Kubernetes Resource Deployme [truncated]

## Response snapshot

Generated comprehensive implementation plan with 5 phases:
1. **Phase 1: Containerization** — Multi-stage Dockerfile for Next.js (standalone output), single-stage for FastAPI (python:3.12-slim), .dockerignore files, minikube image load
2. **Phase 2: Kubernetes Deployment** — kubectl-ai generated Deployments (2 frontend, 1 backend replicas) and NodePort Services (30080 frontend, 30800 backend)
3. **Phase 3: Helm Chart** — Single umbrella chart at `helm/todo-chatbot/` with templated deployments, services, secrets, and fully externalized values.yaml
4. **Phase 4: AI-Assisted Operations** — kubectl-ai scaling/debugging, kagent cluster health analysis
5. **Phase 5: Documentation** — AI prompt log, deployment proof, reflection document

Key architecture decisions:
- NodePort services for both frontend and backend (browser-side API calls require both to be externally accessible)
- kubectl port-forward for CORS compatibility (matching existing localhost:3000/8000 whitelist without modifying app code)
- K8s Secrets for sensitive env vars (DATABASE_URL, BETTER_AUTH_SECRET, OPENAI_API_KEY)
- `output: 'standalone'` in next.config.js for optimized Docker image (~200MB vs ~1GB)

Produced 6 artifacts: plan.md, research.md (8 research decisions), data-model.md (6 infrastructure entities), quickstart.md, helm-values-schema.md, kubernetes-resources.md.

## Outcome

- ✅ Impact: Complete implementation plan with architecture, 5-phase approach, validation strategy, risk analysis
- 🧪 Tests: Constitution check PASS (all applicable principles); validation matrix with 14 test cases
- 📁 Files: 6 files created (plan.md, research.md, data-model.md, quickstart.md, 2 contracts)
- 🔁 Next prompts: `/sp.tasks` to generate actionable task breakdown from this plan
- 🧠 Reflection: Infrastructure-only feature required adapting data-model and contracts to describe K8s resources rather than app entities. CORS compatibility without app code changes was the key design challenge — solved via port-forwarding approach.

## Evaluation notes (flywheel)

- Failure modes observed: None — all phases planned with clear validation steps
- Graders run and results (PASS/FAIL): Constitution check PASS (pre and post Phase 1)
- Prompt variant (if applicable): Standard /sp.plan flow with infrastructure focus
- Next experiment (smallest change to try): N/A — proceed to task generation
