# Rolling Updates & Rollbacks - One Page Cheat Sheet

## What is a Rolling Update?
When you update a Deployment (new image, config change), Kubernetes replaces old pods
with new ones **gradually** — never taking all pods down at once. Traffic keeps flowing
throughout. No downtime.

## Why do you need it?
Without rolling updates, you'd have to take the entire app down to deploy a new version.
Rolling updates let you deploy at 2am without a maintenance window.

## How it works (step by step):
1. You update the Deployment (e.g. new image tag)
2. Kubernetes creates 1 new pod with the new version
3. Waits for it to pass **readiness probe**
4. Removes 1 old pod
5. Repeats until all old pods are replaced
6. If new pods keep failing → rollout stalls (does NOT auto-rollback)

## Key Fields:
```yaml
spec:
  strategy:
    type: RollingUpdate       # Default — can also be "Recreate"
    rollingUpdate:
      maxSurge: 1             # How many EXTRA pods above desired count during update
      maxUnavailable: 0       # How many pods can be unavailable during update
  replicas: 3
```

**maxSurge: 1, maxUnavailable: 0** → Safest: always 3 pods running, briefly 4 during update  
**maxSurge: 0, maxUnavailable: 1** → Saves resources: drops to 2 pods briefly, never exceeds 3  
**maxSurge: 25%, maxUnavailable: 25%** → Default Kubernetes values (percentage of replicas)

## Recreate Strategy (the other option):
```yaml
strategy:
  type: Recreate   # Kill ALL old pods first, then create new ones
```
Use when: old and new versions CANNOT run at the same time (e.g. exclusive DB migrations)  
Downside: There IS downtime (gap between kill and create)

## Essential Commands:
```bash
# Trigger a rolling update (change image)
kubectl set image deployment/sre nginx=nginx:1.27-alpine

# Watch rollout in real-time
kubectl rollout status deployment/sre

# See revision history
kubectl rollout history deployment/sre

# Rollback to previous version
kubectl rollout undo deployment/sre

# Rollback to a specific revision
kubectl rollout undo deployment/sre --to-revision=2

# Pause a rollout (stop mid-way for inspection)
kubectl rollout pause deployment/sre

# Resume a paused rollout
kubectl rollout resume deployment/sre
```

## Rollback: How it works
- Every update creates a new **revision** in rollout history
- `kubectl rollout undo` swaps back to the previous revision's pod template
- Pod template is swapped → rolling update runs in reverse
- Old pods are NOT kept running — they are recreated from the saved template

## Interview Questions:

**Q: "Your rolling update is stuck — half old pods, half new pods. What happened?"**
A: "The new pods are likely failing their readiness probe. Kubernetes stalls the rollout
   when new pods don't become Ready — it won't remove old pods until new ones are healthy.
   I'd check `kubectl rollout status` to confirm it's stalled, then `kubectl describe pod`
   on a new pod to see the probe failure reason. Fix the issue and resume, or roll back
   with `kubectl rollout undo`."

**Q: "How do you do a zero-downtime deployment?"**
A: "Use RollingUpdate strategy with maxUnavailable: 0 and a readiness probe configured.
   Kubernetes won't remove old pods until new ones pass readiness — so there's always
   at least one ready pod serving traffic at every point in the rollout."

**Q: "Does Kubernetes auto-rollback if a deployment fails?"**
A: "No. Kubernetes stalls the rollout but does NOT auto-rollback. You have to manually
   run `kubectl rollout undo`. This is intentional — Kubernetes doesn't know if a stalled
   rollout is a real failure or just a slow startup."

## Common Gotchas:
- Rollout stalls silently — always run `kubectl rollout status` after deploying
- No readiness probe = new pods added to traffic before they're ready (defeats the point)
- `kubectl apply` doesn't show you if rollout succeeded — check status separately
- Rolling back doesn't delete the revision — history is preserved

## Key Difference:
| | RollingUpdate | Recreate |
|---|---|---|
| Downtime | None | Yes (brief gap) |
| Both versions run simultaneously | Yes (briefly) | No |
| Use when | Most web apps | DB-migration-sensitive apps |

---

## Quick Memory Hook:
**ROLLING UPDATE = RELAY RACE** → New runner (pod) starts before old one stops.
The baton (traffic) is never dropped. If the new runner trips (fails readiness), the race
pauses — old runners keep going until you fix it or call off the race (rollback).
