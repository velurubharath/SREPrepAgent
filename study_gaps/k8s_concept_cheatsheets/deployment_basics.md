# Kubernetes Deployment - One Page Cheat Sheet

## What is a Deployment?
A Deployment is a Kubernetes object that manages a set of identical pods. You tell it
"I want 3 copies of my app running" and it makes sure that's always true — even if pods
crash, nodes die, or you push a new version. You manage the Deployment; it manages the pods.

## Why do you need it?
Without a Deployment, if your pod crashes it's gone — no automatic recovery. A Deployment
acts as a supervisor: if a pod dies, it creates a new one. If you want to update your app,
it handles the rollout without downtime.

## What is a Replica?
A replica is one running copy of your pod. If you set `replicas: 3`, you have 3 identical
pods running simultaneously. This gives you:
- **High availability** — if one pod crashes, 2 others are still serving traffic
- **Load distribution** — traffic is spread across all 3 pods

## Simple Example:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
spec:
  replicas: 3                  # Run 3 copies of the pod
  selector:
    matchLabels:
      app: my-app              # Manages pods with this label
  template:
    metadata:
      labels:
        app: my-app
    spec:
      containers:
      - name: my-app
        image: nginx:1.27-alpine
        ports:
        - containerPort: 80
        livenessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 10
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 5
          periodSeconds: 5
```

## How it manages pods (step by step):
1. You apply the Deployment YAML
2. Deployment creates a **ReplicaSet** (the actual pod supervisor)
3. ReplicaSet creates 3 pods matching the template
4. Kubernetes schedules pods onto nodes
5. If a pod dies → ReplicaSet detects count dropped to 2 → creates a new pod
6. Desired state (3) is always maintained automatically

## Key Commands:
```bash
kubectl apply -f deployment.yaml        # Create or update deployment
kubectl get deployments                 # List deployments
kubectl get pods                        # See pods the deployment manages
kubectl describe deployment my-app     # Detailed status + events
kubectl scale deployment my-app --replicas=5   # Scale up/down
kubectl rollout status deployment my-app       # Watch rollout progress
kubectl rollout undo deployment my-app         # Rollback to previous version
```

## Rolling Update (Zero Downtime):
When you update the image, Deployment does this automatically:
1. Creates 1 new pod with new image
2. Waits for it to pass readiness probe
3. Removes 1 old pod
4. Repeats until all pods are updated
→ Traffic always has at least 1 healthy pod serving it

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 1        # Create 1 extra pod during update
    maxUnavailable: 0  # Never go below desired replica count
```

## Interview Questions:

**Q: "What's the difference between a Pod and a Deployment?"**
A: "A Pod is a single running instance of your app — if it crashes, it's gone. A Deployment
   is a controller that manages pods: it maintains your desired replica count, handles
   rolling updates, and provides rollback. In production you always use Deployments, never
   bare pods."

**Q: "A pod in your Deployment crashed. What happens?"**
A: "The Deployment's ReplicaSet detects that the actual count (e.g. 2) is less than desired
   (3). It automatically creates a new pod to bring the count back to 3. No manual
   intervention needed."

**Q: "How do you scale a Deployment with zero downtime?"**
A: "Use `kubectl scale deployment my-app --replicas=5`. Kubernetes adds new pods gradually.
   Since existing pods keep running, there's no downtime. You can also set HPA
   (HorizontalPodAutoscaler) to scale automatically based on CPU/memory."

## Common Gotchas:
- `selector.matchLabels` must match `template.metadata.labels` exactly — mismatch = no pods created
- Scaling to 0 replicas stops all pods (useful for maintenance): `--replicas=0`
- `kubectl delete pod <name>` on a Deployment pod just creates a new one — to stop it, delete the Deployment

## Deployment vs ReplicaSet:
| | Deployment | ReplicaSet |
|---|---|---|
| Manages | ReplicaSets | Pods |
| Handles updates | Yes (rolling) | No |
| Rollback | Yes | No |
| Use in prod? | Always | Never directly |

---

## Quick Memory Hook:
**DEPLOYMENT = MANAGER** → You tell it what you want (3 replicas of nginx), it makes it happen
and keeps it that way forever. It's the difference between "run this pod once" and "always keep 3 running."
