# Liveness Probe - One Page Cheat Sheet

## What is it?
Kubernetes checks if your container/app is still alive. If the check fails, 
Kubernetes restarts the pod. Think of it as a heartbeat monitor.

## Why do you need it?
Imagine your app crashes but the container still exists. Kubernetes wouldn't know 
and wouldn't restart it. Liveness probe catches this.

## When to use?
- When your app can crash silently (good for web apps)
- You WANT automatic restarts
- Example: Web server that stops responding

## When NOT to use?
- During app startup (too early = false restart)
- For detecting "not ready to handle traffic" (use readiness for that)
- For apps that shouldn't restart automatically

## Simple Example:
```yaml
livenessProbe:
  httpGet:              # Check via HTTP
    path: /health      # Call this endpoint
    port: 8080         # On this port
  initialDelaySeconds: 30  # Wait 30 sec after pod starts before checking
  periodSeconds: 10       # Check every 10 seconds
  failureThreshold: 3     # Restart after 3 consecutive failures
  #timeoutSeconds: 10        # Wait max 2 sec for response - Better to not use
```

## How it works (step by step):
1. Pod starts
2. Wait 30 seconds (initialDelaySeconds)
3. Call GET /health:8080
4. If returns 200 = healthy
5. If fails, wait
6. After 3 failures, RESTART pod
7. Repeat forever

## Interview Question:
Q: "Why would you set initialDelaySeconds to 30?"
A: "To give the app time to start up. If we check too early, the app 
   might not be ready yet, causing false restarts (restart storms)."

## Common Gotcha:
If initialDelaySeconds is too low, pod keeps restarting = CrashLoopBackOff

## Key Difference (to remember):
- Liveness = "Is it alive?" (if no, restart it)
- Readiness = "Can it handle traffic?" (if no, don't send traffic)

---

## Quick Memory Hook:
**LIVENESS = LIFE** → If it fails, the pod gets restarted (like CPR)
