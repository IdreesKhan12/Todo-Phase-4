---
id: "0006"
title: Fix and Redeploy to Minikube (Session 3)
stage: green
date: 2026-02-18
surface: agent
model: claude-opus-4-6
feature: 008-local-k8s-deployment
branch: 008-local-k8s-deployment
user: idrees_khan
command: continuation from previous session
labels: ["kubernetes", "minikube", "docker", "helm", "deployment", "debugging"]
links:
  spec: specs/008-local-k8s-deployment/spec.md
  ticket: null
  adr: null
  pr: null
files:
  - /home/idrees_khan/.docker/config.json
  - helm/todo-chatbot/values.yaml
tests:
  - Docker build backend — PASS (cached)
  - Docker build frontend — PASS (cached)
  - Minikube image load — PASS (both images loaded)
  - Helm lint — PASS
  - Helm install + upgrade (3 revisions) — PASS
  - kubectl get pods — PASS (3 pods Running: 2 frontend + 1 backend)
  - Port-forward frontend — PASS (HTTP 200 on localhost:3000)
  - Port-forward backend root — PASS ({"message":"Task Management API is running!"})
  - Port-forward backend auth/health — PASS ({"status":"healthy"})
  - CORS preflight — PASS (access-control-allow-origin: http://localhost:3000)
  - Backend DB connection — PASS (SQLAlchemy queries visible in logs)
---

## Prompt

Continue from previous session — fix backend port-forward connectivity issue and get full stack running on Minikube.

## Response snapshot

Resumed deployment from stopped Minikube state:

1. **Fixed Docker credential (again)** — `~/.docker/config.json` had reverted to `credsStore: desktop.exe`, changed to empty string.

2. **Recreated Minikube** — Profile had corrupted empty driver. Deleted and recreated with `minikube start --driver=docker --memory=1856`.

3. **Built Docker images** — Both from cache (backend ~475MB, frontend ~211MB).

4. **Fixed Helm image name mismatch** — `values.yaml` had `todo-frontend`/`todo-backend` but images were built as `todo-chatbot-frontend`/`todo-chatbot-backend`. Updated values.yaml.

5. **Fixed Helm secret key mismatch** — `--set backend.env.DATABASE_URL` didn't match template's `databaseUrl` camelCase. Used correct camelCase keys.

6. **Deployed via Helm** — 3 revisions (initial install, image fix, secret fix + rollout restart). All 3 pods Running.

7. **Validated via port-forward** — Frontend HTTP 200, Backend API + auth/health responding, CORS preflight passing, DB connected.

## Outcome

- Impact: Full-stack app successfully deployed and verified on Minikube
- Tests: 11 validations PASS
- Files: 2 files fixed (~/.docker/config.json, helm/todo-chatbot/values.yaml)
- Next: Manual browser testing, git commit
- Reflection: Three environmental issues (Docker creds, Minikube driver corruption, Helm value key mismatches) required fixing. The port-forward approach remains the reliable access method due to NEXT_PUBLIC bake-time limitation.

## Evaluation notes (flywheel)

- Failure modes: Docker credsStore reverting, Minikube driver corruption on restart, Helm --set key name vs values.yaml camelCase mismatch
- All 11 checks PASS
- Next experiment: Add annotations to deployment template to force pod restart on secret change (checksum/config)
