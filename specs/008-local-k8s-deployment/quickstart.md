# Quickstart: Local Kubernetes Deployment

**Feature**: `008-local-k8s-deployment` | **Date**: 2026-02-15

## Prerequisites

- Docker Desktop installed and running
- Minikube installed (`minikube version` responds)
- Helm 3 installed (`helm version` responds)
- kubectl installed (`kubectl version` responds)
- kubectl-ai installed
- kagent installed

## Step 1: Start Minikube

```bash
minikube start --cpus=2 --memory=4096
```

Verify:
```bash
minikube status
# Expected: host: Running, kubelet: Running, apiserver: Running
```

## WSL2 Note

If running on WSL2 and `docker build` fails with `error getting credentials - err: fork/exec /usr/bin/docker-credential-desktop.exe: exec format error`, fix by editing `~/.docker/config.json`:

```bash
# Change "credsStore": "desktop.exe" to "credsStore": ""
```

## Step 2: Build Docker Images

```bash
# Build frontend image
docker build -t todo-frontend:latest ./frontend

# Build backend image
docker build -t todo-backend:latest ./backend
```

Verify:
```bash
docker images | grep todo
# Expected: todo-frontend and todo-backend images listed
```

## Step 3: Load Images into Minikube

```bash
minikube image load todo-frontend:latest
minikube image load todo-backend:latest
```

Verify:
```bash
minikube image list | grep todo
# Expected: Both images listed
```

## Step 4: Deploy with Helm

```bash
# Install the Helm chart (use localhost:8000 for CORS compatibility with port-forward)
helm install todo-chatbot helm/todo-chatbot/ \
  --set backend.env.databaseUrl="<YOUR_NEON_DATABASE_URL>" \
  --set backend.env.betterAuthSecret="<YOUR_JWT_SECRET>" \
  --set backend.env.openaiApiKey="<YOUR_OPENAI_KEY>" \
  --set frontend.env.apiBaseUrl="http://localhost:8000"
```

Verify:
```bash
# Check pods are running
kubectl get pods
# Expected: 2 frontend pods + 1 backend pod, all Running

# Check services
kubectl get services
# Expected: frontend-svc (NodePort:30080) + backend-svc (NodePort:30800)

# Check Helm release
helm list
# Expected: todo-chatbot release with STATUS: deployed
```

## Step 5: Access the Application

### Option A: Port Forwarding (recommended for CORS compatibility)

```bash
# Terminal 1: Forward frontend
kubectl port-forward svc/todo-chatbot-frontend-svc 3000:3000

# Terminal 2: Forward backend
kubectl port-forward svc/todo-chatbot-backend-svc 8000:8000
```

Access: Open `http://localhost:3000` in your browser.

### Option B: NodePort Direct Access

```bash
minikube service todo-chatbot-frontend-svc --url
# Opens browser or prints URL like http://<minikube-ip>:30080
```

> Note: Direct NodePort access may require updating CORS configuration if `http://<minikube-ip>:30080` is not in the backend's allow list.

## Step 6: Verify End-to-End

1. Open the frontend URL in your browser
2. Sign in with existing credentials
3. Create a new task
4. Open the AI chat and send a message
5. Verify all functionality works identically to Phase III

## Scaling

```bash
# Scale frontend to 3 replicas
kubectl scale deployment todo-chatbot-frontend --replicas=3

# Or via Helm upgrade
helm upgrade todo-chatbot helm/todo-chatbot/ \
  --set frontend.replicaCount=3 \
  --reuse-values
```

## Teardown

```bash
# Remove all Kubernetes resources
helm uninstall todo-chatbot

# Verify cleanup
kubectl get pods    # No todo-chatbot pods
kubectl get svc     # No todo-chatbot services

# Stop Minikube (optional)
minikube stop
```

## Troubleshooting

| Symptom | Likely Cause | Fix |
| ------- | ------------ | --- |
| Pod in `ImagePullBackOff` | Image not loaded into Minikube | Re-run `minikube image load` |
| Pod in `ErrImageNeverPull` | Image not present and imagePullPolicy is Never | Re-run `minikube image load <image>` |
| Docker credential error in WSL2 | `credsStore` set to `desktop.exe` | Set `"credsStore": ""` in `~/.docker/config.json` |
| Pod in `CrashLoopBackOff` | Missing env vars or build error | `kubectl logs <pod-name>` to check |
| Frontend shows blank page | `NEXT_PUBLIC_API_BASE_URL` not set | Rebuild frontend image with correct URL |
| Backend returns 500 | DATABASE_URL invalid or Neon unreachable | Check secret values and network connectivity |
| `helm install` fails | Chart syntax error | `helm lint helm/todo-chatbot/` to validate |
