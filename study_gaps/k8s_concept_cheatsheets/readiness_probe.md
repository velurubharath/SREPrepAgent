# Readiness Probe - One Page Cheat Sheet

## What is it?
Kubernetes checks if your container is **ready to receive traffic**. If the check fails,
Kubernetes removes the pod from the Service's load balancer — but does NOT restart it.
Think of it as a "open for business" sign.

## Why do you need it?
Imagine your app just started but it's still loading config, warming up cache, or connecting
to a database. The container is alive, but it can't handle requests yet. Without a readiness
probe, Kubernetes would send traffic to it anyway and users get errors.

## When to use?
- App has a slow startup (loading DB connections, warming caches)
- App temporarily can't handle traffic (high load, dependencies down)
- You want zero-downtime rolling deployments
- Example: Java app that takes 45 seconds to fully initialize

## When NOT to use?
- For detecting if app has crashed (use liveness for that)
- When your app is always instantly ready (simple scripts, batch jobs)
- When you want the pod restarted on failure (readiness never restarts)

## Simple Example:
```yaml
readinessProbe:
  httpGet:              # Check via HTTP
    path: /ready       # Call this endpoint
    port: 8080         # On this port
  initialDelaySeconds: 10  # Wait 10 sec after pod starts before first check
  periodSeconds: 5         # Check every 5 seconds
  failureThreshold: 3      # Remove from LB after 3 consecutive failures
  successThreshold: 1      # Back in LB after 1 success
```

## How it works (step by step):
1. Pod starts
2. Wait 10 seconds (initialDelaySeconds)
3. Call GET /ready:8080
4. If returns 200 → pod is added to Service (traffic flows in)
5. If fails → pod removed from Service (no traffic sent to it)
6. Pod stays RUNNING — it is NOT restarted
7. Keeps checking — if app recovers, pod is added back automatically

## Both Probes Together:
```yaml
livenessProbe:
  httpGet:
    path: /health
    port: 8080
  initialDelaySeconds: 30
  periodSeconds: 10
  failureThreshold: 3

readinessProbe:
  httpGet:
    path: /ready
    port: 8080
  initialDelaySeconds: 10
  periodSeconds: 5
  failureThreshold: 3
```

## Interview Questions:

**Q: "What's the difference between liveness and readiness probes?"**
A: "Liveness checks if the app is alive — failure causes a restart. Readiness checks
   if the app can serve traffic — failure removes it from the load balancer without
   restarting. Liveness = CPR, Readiness = 'open for business' sign."

**Q: "Pod is Running but shows Not Ready. What happened?"**
A: "The readiness probe is failing. The pod is alive but Kubernetes has removed it
   from the Service endpoints — no traffic is going to it. Check `kubectl describe pod`
   to see probe failures, then check logs to find why /ready is failing."

**Q: "Why use readiness for rolling deployments?"**
A: "During a rolling update, new pods must pass readiness before old pods are removed.
   This ensures there's always at least one ready pod serving traffic — zero downtime."

## Common Gotcha:
- Pod shows `Running` but `0/1 READY` → readiness probe is failing
- Traffic still going to bad pod? → Missing readiness probe (liveness alone won't stop traffic)
- App works fine but readiness keeps failing → Wrong path or port in probe config

## Key Difference (to remember):
- **Readiness** = "Can it handle traffic?" → if no, stop sending traffic (no restart)
- **Liveness** = "Is it alive?" → if no, restart it

---

## Quick Memory Hook:
**READINESS = READY** → If it fails, the pod gets pulled from rotation (like a "closed" sign on a shop — shop still exists, just not serving customers)
