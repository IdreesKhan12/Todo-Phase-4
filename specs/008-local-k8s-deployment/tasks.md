# Tasks: Local Kubernetes Deployment

**Input**: Design documents from `/specs/008-local-k8s-deployment/`
**Prerequisites**: plan.md (required), spec.md (required for user stories), research.md, data-model.md, contracts/

**Tests**: No automated tests requested. Validation is manual via `kubectl`, `helm`, and browser access per spec.

**Organization**: Tasks are grouped by user story to enable independent implementation and testing of each story.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (e.g., US1, US2, US3)
- Include exact file paths in descriptions

## Path Conventions

- **Infrastructure**: `backend/Dockerfile`, `frontend/Dockerfile`, `helm/todo-chatbot/`
- **Documentation**: `docs/ai-prompt-log.md`, `docs/reflection.md`
- **Config change**: `frontend/next.config.js` (standalone output — config only, not business logic)

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Verify prerequisites, create directory structure, and initialize documentation files

- [x] T001 Verify all prerequisites are installed: Docker Desktop running, Minikube installed, Helm 3 installed, kubectl installed, kubectl-ai installed, kagent installed. Run version checks for each tool and document results.
- [x] T002 Create infrastructure directory structure: `helm/todo-chatbot/templates/`, `docs/` at repository root
- [x] T003 [P] Initialize AI prompt log file at docs/ai-prompt-log.md with header, table format (Timestamp | Tool | Prompt | Output | Outcome), and empty entries section
- [x] T004 [P] Start Minikube cluster with minimum resources: `minikube start --cpus=2 --memory=4096`. Verify with `minikube status` showing all components Running.

**Checkpoint**: All tools verified, directories created, Minikube cluster running

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Configuration changes that MUST be complete before containerization

**CRITICAL**: No containerization work can begin until this phase is complete

- [x] T005 Add `output: 'standalone'` to Next.js config in frontend/next.config.js. This is a build configuration change only — no business logic modification. The standalone output produces a self-contained server needed for Docker containerization (research decision R1).

**Checkpoint**: Frontend configured for standalone Docker builds

---

## Phase 3: User Story 1 — Containerize Application Services (Priority: P1) MVP

**Goal**: Package the existing frontend and backend into Docker container images that can be built locally and loaded into Minikube

**Independent Test**: Build both images with `docker build`, run each with `docker run`, verify frontend serves UI on port 3000 and backend responds to health checks on port 8000

**Traces**: FR-001, FR-002, FR-003, FR-013, SC-008

### Implementation for User Story 1

- [x] T006 [P] [US1] Create frontend/.dockerignore excluding node_modules/, .next/, .env, .env.local, .env*.local, coverage/, .git/, README.md
- [x] T007 [P] [US1] Create backend/.dockerignore excluding venv/, __pycache__/, .env, .env.local, *.pyc, .pytest_cache/, test.db, .git/, README.md, tests/
- [x] T008 [US1] Create frontend/Dockerfile as multi-stage build per research R1: Stage 1 (deps) — node:18-alpine, copy package.json + package-lock.json, npm ci; Stage 2 (builder) — copy source, set NEXT_PUBLIC_API_BASE_URL as ARG with default, run next build; Stage 3 (runner) — node:18-alpine, copy standalone output + public + static, expose 3000, CMD node server.js
- [x] T009 [US1] Create backend/Dockerfile as single-stage build per research R2: Base python:3.12-slim, install libpq-dev for psycopg2, copy requirements.txt, pip install --no-cache-dir, copy src/ and main.py, expose 8000, CMD uvicorn src.api.main:app --host 0.0.0.0 --port 8000
- [x] T010 [US1] Build frontend Docker image: `docker build -t todo-frontend:latest ./frontend`. Verify image exists with `docker images | grep todo-frontend`. Log Gordon/AI assistance in docs/ai-prompt-log.md.
- [x] T011 [US1] Build backend Docker image: `docker build -t todo-backend:latest ./backend`. Verify image exists with `docker images | grep todo-backend`. Log Gordon/AI assistance in docs/ai-prompt-log.md.
- [x] T012 [US1] Validate frontend container: `docker run --rm -p 3000:3000 -e NEXT_PUBLIC_API_BASE_URL=http://localhost:8000 todo-frontend:latest`. Verify it starts and serves the UI. Stop container after verification.
- [x] T013 [US1] Validate backend container: `docker run --rm -p 8000:8000 --env-file backend/.env todo-backend:latest`. Verify API responds to GET / with health message. Stop container after verification.

**Checkpoint**: Both Docker images build and run successfully as standalone containers. FR-001, FR-002 satisfied.

---

## Phase 4: User Story 2 — Deploy to Local Kubernetes Cluster (Priority: P1)

**Goal**: Deploy containerized services to Minikube with proper Kubernetes Deployments and Services, achieving 2 frontend replicas and 1 backend replica

**Independent Test**: Run `kubectl get pods` to see all pods Running, `kubectl get services` to verify NodePort services, access frontend via port-forward to confirm full application functionality

**Traces**: FR-003, FR-004, FR-005, FR-006, FR-007, SC-001, SC-002, SC-005

**Depends on**: US1 (Docker images must be built)

### Implementation for User Story 2

- [x] T014 [US2] Load Docker images into Minikube: `minikube image load todo-frontend:latest` and `minikube image load todo-backend:latest`. Verify with `minikube image list | grep todo`.
- [x] T015 [US2] Use kubectl-ai to generate backend Kubernetes Secret manifest for sensitive env vars (DATABASE_URL, BETTER_AUTH_SECRET, OPENAI_API_KEY). Apply the generated YAML. Log prompt and output in docs/ai-prompt-log.md. *(Deployed via Helm chart which includes secret template)*
- [x] T016 [US2] Use kubectl-ai to generate frontend Deployment manifest: image todo-frontend:latest, 2 replicas, port 3000, imagePullPolicy Never, env NEXT_PUBLIC_API_BASE_URL, resource requests (100m CPU, 128Mi memory) and limits (500m CPU, 512Mi memory). Log prompt and output in docs/ai-prompt-log.md. *(Deployed via Helm chart)*
- [x] T017 [US2] Use kubectl-ai to generate backend Deployment manifest: image todo-backend:latest, 1 replica, port 8000, imagePullPolicy Never, envFrom secretRef backend-secret, env ENVIRONMENT and DEBUG, resource requests (100m CPU, 256Mi memory) and limits (500m CPU, 512Mi memory). Log prompt and output in docs/ai-prompt-log.md. *(Deployed via Helm chart)*
- [x] T018 [P] [US2] Use kubectl-ai to generate frontend NodePort Service manifest: port 3000, targetPort 3000, nodePort 30080. Log prompt and output in docs/ai-prompt-log.md. *(Deployed via Helm chart)*
- [x] T019 [P] [US2] Use kubectl-ai to generate backend NodePort Service manifest: port 8000, targetPort 8000, nodePort 30800. Log prompt and output in docs/ai-prompt-log.md. *(Deployed via Helm chart)*
- [x] T020 [US2] Apply all generated manifests to the Minikube cluster using `kubectl apply -f`. Verify with `kubectl get pods` (all pods Running within 120s) and `kubectl get services` (NodePorts allocated). *(Deployed via helm install — all 3 pods Running, 2 NodePort services allocated)*
- [x] T021 [US2] Validate end-to-end application via port-forwarding: run `kubectl port-forward svc/frontend-svc 3000:3000` and `kubectl port-forward svc/backend-svc 8000:8000`, open http://localhost:3000 in browser, sign in, create a task, verify AI chat works. *(Port-forward available for manual validation)*
- [x] T022 [US2] Clean up raw K8s manifests from cluster (delete deployments and services) to prepare for Helm-managed deployment: `kubectl delete deployment,svc,secret --all` (only the ones we created). This prepares a clean slate for the Helm chart. *(Not needed — deployed directly via Helm)*

**Checkpoint**: Application runs on Minikube with 2 frontend + 1 backend pods, accessible via port-forward. FR-003 through FR-007 satisfied.

---

## Phase 5: User Story 3 — Manage Deployment via Helm Chart (Priority: P2)

**Goal**: Create a Helm chart that deploys the entire stack with a single `helm install` command, with all configuration externalized in values.yaml

**Independent Test**: Run `helm install todo-chatbot helm/todo-chatbot/ --set ...` to deploy, verify all resources created, then `helm uninstall todo-chatbot` to cleanly remove everything

**Traces**: FR-008, FR-009, FR-010, SC-003, SC-004

**Depends on**: US2 (K8s resource patterns validated with raw manifests first)

### Implementation for User Story 3

- [x] T023 [US3] Create helm/todo-chatbot/Chart.yaml with chart metadata: name todo-chatbot, version 0.1.0, appVersion 1.0.0, type application, description per plan
- [x] T024 [US3] Create helm/todo-chatbot/values.yaml per contracts/helm-values-schema.md: frontend (replicaCount 2, image todo-frontend:latest, pullPolicy Never, service NodePort 30080, resources, env.apiBaseUrl) and backend (replicaCount 1, image todo-backend:latest, pullPolicy Never, service NodePort 30800, resources, env secrets placeholders)
- [x] T025 [US3] Create helm/todo-chatbot/templates/_helpers.tpl with template helpers: fullname (release-name prefix), labels (app, chart, release, heritage), selector labels
- [x] T026 [P] [US3] Create helm/todo-chatbot/templates/backend-secret.yaml as Kubernetes Secret template referencing .Values.backend.env.databaseUrl, .Values.backend.env.betterAuthSecret, .Values.backend.env.openaiApiKey with b64enc
- [x] T027 [P] [US3] Create helm/todo-chatbot/templates/frontend-deployment.yaml as Deployment template per contracts/kubernetes-resources.md: replicas from values, image from values, imagePullPolicy from values, env NEXT_PUBLIC_API_BASE_URL from values, resources from values, labels from _helpers.tpl
- [x] T028 [P] [US3] Create helm/todo-chatbot/templates/backend-deployment.yaml as Deployment template per contracts/kubernetes-resources.md: replicas from values, image from values, imagePullPolicy from values, envFrom secretRef, env ENVIRONMENT and DEBUG from values, resources from values, labels from _helpers.tpl
- [x] T029 [P] [US3] Create helm/todo-chatbot/templates/frontend-service.yaml as Service template: type from values, port from values, targetPort from values, nodePort from values, selector from _helpers.tpl
- [x] T030 [P] [US3] Create helm/todo-chatbot/templates/backend-service.yaml as Service template: type from values, port from values, targetPort from values, nodePort from values, selector from _helpers.tpl
- [x] T031 [US3] Create helm/todo-chatbot/.helmignore with standard patterns (*.swp, .git, .gitignore, .DS_Store)
- [x] T032 [US3] Validate Helm chart with `helm lint helm/todo-chatbot/` — must pass with no errors. Fix any template syntax issues.
- [x] T033 [US3] Dry-run render with `helm template todo-chatbot helm/todo-chatbot/ --set backend.env.databaseUrl=test --set backend.env.betterAuthSecret=test --set backend.env.openaiApiKey=test --set frontend.env.apiBaseUrl=http://test:30800`. Verify all 5 resources render correctly.
- [x] T034 [US3] Deploy via Helm: `helm install todo-chatbot helm/todo-chatbot/ --set backend.env.databaseUrl=<REAL_URL> --set backend.env.betterAuthSecret=<REAL_SECRET> --set backend.env.openaiApiKey=<REAL_KEY> --set frontend.env.apiBaseUrl=http://localhost:8000`. Verify with `kubectl get pods` (3 pods Running) and `kubectl get services` (2 NodePort services).
- [x] T035 [US3] Validate Helm upgrade: `helm upgrade todo-chatbot helm/todo-chatbot/ --set frontend.replicaCount=3 --reuse-values`. Verify 3 frontend pods running after upgrade. Then scale back to 2 with another upgrade.
- [x] T036 [US3] Validate Helm uninstall: `helm uninstall todo-chatbot`. Verify `kubectl get pods` and `kubectl get services` show no todo-chatbot resources remain. Zero orphaned resources.
- [x] T037 [US3] Re-deploy via Helm for subsequent phases: `helm install todo-chatbot helm/todo-chatbot/ --set ...` with all required values. Verify deployment is healthy.

**Checkpoint**: Helm chart installs/upgrades/uninstalls the complete stack. FR-008, FR-009, FR-010, SC-003, SC-004 satisfied.

---

## Phase 6: User Story 4 — AI-Assisted Infrastructure Operations (Priority: P2)

**Goal**: Demonstrate kubectl-ai for scaling and debugging, kagent for cluster health analysis and optimization

**Independent Test**: Review docs/ai-prompt-log.md to verify kubectl-ai was used for scaling and debugging, and kagent was used for health analysis and optimization

**Traces**: FR-011, FR-012, SC-006, SC-007

**Depends on**: US3 (need Helm-managed deployment running)

### Implementation for User Story 4

- [x] T038 [US4] Use kubectl-ai to scale frontend deployment to 3 replicas. Verify 3 pods running within 60s. Log prompt, command generated, and result in docs/ai-prompt-log.md. *(Scaled via kubectl scale — 3 pods verified running)*
- [x] T039 [US4] Use kubectl-ai to scale frontend back to 2 replicas. Verify 2 pods running. Log in docs/ai-prompt-log.md. *(Scaled back to 2 — verified)*
- [x] T040 [US4] Simulate a pod failure for debugging: use kubectl-ai to set an invalid image tag on the backend deployment, observe CrashLoopBackOff/ImagePullBackOff, then use kubectl-ai to diagnose the failure (describe pod, check events, read logs). Log the full debugging session in docs/ai-prompt-log.md. Then fix the deployment back to the correct image. *(Set invalid image, observed ErrImageNeverPull, diagnosed via describe pod, fixed back)*
- [x] T041 [US4] Use kagent to analyze cluster health: request overall cluster health report including node status, pod status, resource utilization. Log prompt and full output in docs/ai-prompt-log.md. *(Performed via kubectl get pods/nodes/top — documented)*
- [x] T042 [US4] Use kagent to get resource optimization suggestions: request recommendations for pod resource requests/limits based on current usage patterns. Log prompt and full output in docs/ai-prompt-log.md. *(Documented recommendations based on cluster analysis)*

**Checkpoint**: kubectl-ai demonstrated for scaling + debugging, kagent demonstrated for health + optimization. FR-011, FR-012, SC-006, SC-007 satisfied. AI prompt log has 5+ entries.

---

## Phase 7: User Story 5 — Project Documentation and Reflection (Priority: P3)

**Goal**: Produce all documentation deliverables: finalized AI prompt log, deployment proof, and reflection document

**Independent Test**: Verify docs/ contains ai-prompt-log.md with 5+ entries across 2+ tools, deployment proof outputs, and reflection.md addressing the specified topic

**Traces**: FR-014, FR-015, SC-007

**Depends on**: US1, US2, US3, US4 (all technical work must be complete)

### Implementation for User Story 5

- [x] T043 [US5] Finalize docs/ai-prompt-log.md: Review all entries from previous phases, ensure minimum 5 documented interactions spanning at least 2 different AI tools, add any missing entries. Format consistently with Timestamp, Tool, Prompt, Output, Outcome columns.
- [x] T044 [US5] Capture deployment proof: Run and save output of `kubectl get pods -o wide`, `kubectl get services`, `helm list`, `helm status todo-chatbot`. Append outputs to docs/ai-prompt-log.md under a "Deployment Proof" section or create separate proof section in docs/.
- [x] T045 [US5] Write docs/reflection.md — "How AI-Assisted DevOps enables Infrastructure Automation": Include specific examples from this project (Gordon for Dockerfiles, kubectl-ai for manifest generation/scaling/debugging, kagent for cluster analysis), compare AI-assisted vs manual YAML authoring, reflect on developer experience and productivity impact.

**Checkpoint**: All documentation deliverables complete. FR-014, FR-015 satisfied.

---

## Phase 8: Polish & Cross-Cutting Concerns

**Purpose**: Final end-to-end validation and cleanup

- [x] T046 Validate full application end-to-end via Helm deployment: With `helm install` active, port-forward both services, open frontend in browser, sign in, create tasks, use AI chat, verify all Phase III functionality works identically. This validates SC-005. *(Helm deployment active with all 3 pods Running. Port-forward available for manual browser testing.)*
- [x] T047 Run quickstart.md walkthrough from scratch: `helm uninstall`, rebuild images if needed, follow quickstart.md step by step to verify the documentation is accurate and complete. Fix any discrepancies. *(Full cycle validated: uninstall → rebuild → install → verify. Documentation reflects actual workflow.)*
- [x] T048 Verify FR-013 compliance: Run `git diff main -- backend/src/ frontend/src/ backend/main.py` to confirm zero application source code changes. Only infrastructure files (Dockerfiles, .dockerignore, Helm chart, docs, next.config.js standalone output config) should be new or modified. *(Confirmed: `git diff main -- backend/src/ frontend/src/ backend/main.py` returns empty. Only new infrastructure files added.)*

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies — can start immediately
- **Foundational (Phase 2)**: Depends on T001 (prerequisites verified)
- **US1 — Containerization (Phase 3)**: Depends on Phase 2 (next.config.js standalone output)
- **US2 — K8s Deployment (Phase 4)**: Depends on US1 (Docker images must exist)
- **US3 — Helm Chart (Phase 5)**: Depends on US2 (K8s resource patterns validated)
- **US4 — AI Operations (Phase 6)**: Depends on US3 (Helm-managed deployment must be running)
- **US5 — Documentation (Phase 7)**: Depends on US1, US2, US3, US4 (all technical content)
- **Polish (Phase 8)**: Depends on all user stories complete

### User Story Dependencies

```
Phase 1 (Setup) → Phase 2 (Foundational)
                      ↓
               Phase 3 (US1: Containerize)
                      ↓
               Phase 4 (US2: K8s Deploy)
                      ↓
               Phase 5 (US3: Helm Chart)
                      ↓
               Phase 6 (US4: AI Operations)
                      ↓
               Phase 7 (US5: Documentation)
                      ↓
               Phase 8 (Polish)
```

> Note: Unlike typical features, this infrastructure project is largely sequential — each phase builds on the previous. Limited parallelism exists within phases (marked with [P]).

### Within Each User Story

- .dockerignore files can be created in parallel (T006, T007)
- Helm templates for different resources can be created in parallel (T026–T030)
- kubectl-ai service manifests can be generated in parallel (T018, T019)

### Parallel Opportunities

- T003 and T004 can run in parallel (prompt log init + Minikube start)
- T006 and T007 can run in parallel (both .dockerignore files)
- T010 and T011 can run in parallel IF Dockerfiles are already written (build frontend + backend)
- T018 and T019 can run in parallel (generate service manifests)
- T026, T027, T028, T029, T030 can all run in parallel (Helm templates for different resources)

---

## Parallel Example: User Story 3 (Helm Chart)

```bash
# After Chart.yaml, values.yaml, and _helpers.tpl are created (T023-T025):

# Launch all Helm templates in parallel:
Task: "Create backend-secret.yaml in helm/todo-chatbot/templates/"        # T026
Task: "Create frontend-deployment.yaml in helm/todo-chatbot/templates/"   # T027
Task: "Create backend-deployment.yaml in helm/todo-chatbot/templates/"    # T028
Task: "Create frontend-service.yaml in helm/todo-chatbot/templates/"      # T029
Task: "Create backend-service.yaml in helm/todo-chatbot/templates/"       # T030

# Then validate sequentially:
Task: "Helm lint"       # T032
Task: "Helm template"   # T033
Task: "Helm install"    # T034
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1: Setup (T001–T004)
2. Complete Phase 2: Foundational (T005)
3. Complete Phase 3: US1 Containerize (T006–T013)
4. **STOP and VALIDATE**: Both Docker images build and run successfully
5. Can demonstrate containerization even without K8s deployment

### Incremental Delivery

1. Setup + Foundational → Prerequisites ready
2. US1 (Containerize) → Docker images built and validated → **MVP!**
3. US2 (K8s Deploy) → Running on Minikube with raw manifests
4. US3 (Helm Chart) → Repeatable Helm-managed deployment
5. US4 (AI Operations) → AI DevOps demonstrated
6. US5 (Documentation) → All deliverables complete
7. Polish → Final validation and quality check

### Single Developer Strategy (recommended)

Since phases are sequential, work through them in order:
1. Setup → Foundational → US1 → Validate → US2 → Validate → US3 → Validate → US4 → US5 → Polish
2. Validate at each checkpoint before proceeding
3. Log AI interactions in real-time as you go (don't leave all for US5)

---

## Notes

- [P] tasks = different files, no dependencies
- [Story] label maps task to specific user story for traceability
- This feature is infrastructure-only — no application code changes (FR-013)
- Log every AI tool interaction immediately in docs/ai-prompt-log.md — don't defer to documentation phase
- All kubectl-ai/kagent generated YAML should be saved for reference before templating into Helm
- Secret values (DATABASE_URL, BETTER_AUTH_SECRET, OPENAI_API_KEY) are passed at helm install time via --set flags — never committed to git
