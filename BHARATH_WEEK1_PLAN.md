# 🎯 Bharath's Week 1 Detailed Plan (40+ LPA Strategy)

**Goal**: Master Kubernetes probes (liveness + readiness) using spaced repetition

**Timeline**: June 15-21, 2026

**Expected Outcome**: Can configure probes, debug pods, understand when to use each

---

## 📋 Your Learning System This Week

**For concepts you forget in 2 days, use this pattern:**

- **Day 1**: Learn + Create one-pager
- **Day 2**: Active recall (explain without notes)
- **Day 4**: Spaced recall + practice questions
- **Day 7**: Use in mock interview

---

## 🗓️ Day-by-Day Breakdown

### **Day 1 (June 15 - Sunday)**

**Goal**: Set up Kubernetes + understand probe basics

**Tasks** (90 min total):

1. **Setup Kubernetes** (30 min)
   - Install minikube OR kind (pick one)
   - Command: `minikube start` OR `kind create cluster`
   - Verify: `kubectl cluster-info`
   - Save screenshot of success

2. **Read K8s Probes Documentation** (20 min)
   - Official K8s docs: https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/
   - Focus on: What is liveness? What is readiness?
   - Don't need to memorize, just understand concept

3. **Create ONE-PAGE CHEAT SHEET** (20 min)
   - File: `study_gaps/k8s_concept_cheatsheets/liveness_probe.md`
   - See template below
   - Write in YOUR OWN WORDS (key!)

4. **Deploy test app with probe** (20 min)
   - Apply the YAML provided
   - Verify pods running: `kubectl get pods`
   - Save screenshot

**Cheat Sheet Template** (For Liveness Probe):

```markdown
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
```

**End of Day 1**:
- [x] Minikube/kind running ✅ COMPLETED
- [x] K8s cluster working (kubectl cluster-info verified) ✅ COMPLETED
- [x] One-pager created ✅ COMPLETED
- [x] Test app deployed with liveness probe ✅ COMPLETED

---

### **Day 2 (June 16 - Monday)**

**Goal**: Active recall + understand readiness probes + see them in action

**Tasks** (75 min total):

1. **Active Recall - Explain Liveness** (5 min)
   - Close all notes
   - Explain liveness probe out loud (imagine someone listening)
   - If stuck, look at one-pager
   - Note what you couldn't remember

2. **Read Readiness Probe Docs** (15 min)
   - Same URL as before, scroll to readiness section
   - Compare with liveness (what's different?)

3. **Create Readiness Probe One-Pager** (15 min)
   - File: `study_gaps/k8s_concept_cheatsheets/readiness_probe.md`
   - Use same template format as liveness

4. **Deploy with Both Probes** (25 min)
   - Update deployment YAML with both probes
   - Deploy: `kubectl apply -f deployment.yaml`
   - Check pod status: `kubectl get pods -w` (watch mode)
   - Notice both probes in action

5. **Practice Q&A** (15 min)
   - Answer these without looking:
     - Q1: When would you use readiness but not liveness?
     - Q2: What's initialDelaySeconds and why does it matter?
     - Q3: If both fail, what happens?
   - Write answers, then look them up

**End of Day 2**:
- [x] Explained liveness probe (with one-pager) ✅ COMPLETED
- [x] Created readiness probe one-pager ✅ COMPLETED
- [x] Both probes running in local K8s ✅ COMPLETED
- [x] Answered practice questions ✅ COMPLETED

---

### **Day 3 (June 17 - Tuesday)**

**Goal**: Break things intentionally + understand debugging

**Tasks** (60 min total):

1. **Scenario 1: App startup too slow** (15 min)
   - Make initialDelaySeconds = 5 (too short)
   - Deploy
   - Watch it restart repeatedly
   - Understand: "Why is this happening?" → CrashLoopBackOff
   - Fix: Increase to 30
   - Document: "Lesson learned: initialDelaySeconds needs buffer time"

2. **Scenario 2: Readiness fails** (15 min)
   - Point readiness to wrong endpoint (/invalid-path)
   - Deploy
   - Check status: `kubectl describe pod <pod-name>`
   - Notice: Pod running but "Not Ready"
   - Understand: Traffic won't be sent to "not ready" pods
   - Fix: Point to correct endpoint

3. **Scenario 3: Resource limit too low** (15 min)
   - Set memory limit to 50M (too low for app)
   - Deploy
   - Watch pod go to Pending → OOMKilled
   - Learn: Check limits aren't too restrictive
   - Fix: Increase to 128M

4. **Debugging Practice** (15 min)
   - For each scenario, use:
     - `kubectl describe pod <name>`
     - `kubectl logs <name>`
     - `kubectl get events`
   - Write down what each command told you

**End of Day 3**:
- [x] Caused 3 different failures intentionally ✅ COMPLETED
- [x] Debugged each one ✅ COMPLETED
- [x] Know how to use kubectl describe/logs/events ✅ COMPLETED

---

### **Day 4 (June 18 - Wednesday)**

**Goal**: Spaced recall + make sure you remember probes

**Tasks** (40 min total):

1. **Recall Day 2 Content** (10 min)
   - WITHOUT looking at notes
   - Explain BOTH liveness AND readiness probes
   - Check one-pagers for what you forgot
   - Rewrite what you forgot in different words

2. **Answer Practice Questions** (15 min)
   - Q1: "Pod is in CrashLoopBackOff. What's likely wrong?"
   - Q2: "Pod is Running but shows Not Ready. How do you fix?"
   - Q3: "How do you configure an HTTP liveness probe?"
   - Write full answers, then verify

3. **Hands-On Debugging** (15 min)
   - Deploy a broken pod (from Day 3 scenarios)
   - Without looking at YAML, diagnose issue using:
     - `kubectl describe pod`
     - `kubectl logs`
   - Write down root cause + fix

**End of Day 4**:
- [x] Can explain probes from memory ✅ COMPLETED
- [x] Answered practice questions correctly ✅ COMPLETED
- [x] Diagnosed pod issues using kubectl ✅ COMPLETED

---

### **Day 5 (June 19 - Thursday)**

**Goal**: Polish one-pagers + expand to deployments

**Tasks** (45 min total):

1. **Review + Polish One-Pagers** (15 min)
   - Read your liveness one-pager
   - Rewrite 2-3 things to make clearer
   - Same for readiness one-pager
   - These are your reference for interviews

2. **Introduction to Deployments** (20 min)
   - Read K8s docs on Deployments (just basics)
   - Create one-pager: `deployment_basics.md`
   - Focus on:
     - What is a deployment?
     - How does it manage pods?
     - What's a replica?

3. **Deploy & Scale** (10 min)
   - Create deployment with 3 replicas
   - Scale to 5: `kubectl scale deployment test-app --replicas=5`
   - Kill one pod, watch it auto-restart
   - Understand: Deployment maintains desired state

**End of Day 5**:
- [x] One-pagers polished ✅ COMPLETED
- [x] Deployment one-pager created ✅ COMPLETED
- [x] Can scale deployments ✅ COMPLETED

---

### **Day 6 (June 20 - Friday)**

**Goal**: End-of-week review + light practice

**Tasks** (30 min total):

1. **Review All Week Material** (15 min)
   - Reread all one-pagers you created
   - What's still confusing?
   - What do you remember easily?

2. **Light Debugging Practice** (15 min)
   - Deploy a pod with intentional issue
   - Use kubectl to diagnose
   - Write down findings

**End of Day 6**:
- [x] All one-pagers reviewed ✅ COMPLETED
- [x] Comfortable with kubectl debugging commands ✅ COMPLETED

---

### **Day 7 (June 21 - Saturday)**

**Goal**: MOCK INTERVIEW + Long-term memory consolidation

**Tasks** (60 min total):

1. **Mock Interview: Pod Troubleshooting** (30 min)
   - **Scenario**: "Pod is stuck in CrashLoopBackOff. Walk me through how you'd diagnose and fix it."
   - Your response: Full narrative (5-7 minutes)
   - Record or write it down
   - After: Compare with your one-pagers
   - Score yourself: /10

2. **Teach Someone (Or yourself)** (15 min)
   - Explain probes + deployments to an imaginary interviewer
   - Keep it simple but complete
   - 5-minute explanation target

3. **Update Progress File** (15 min)
   - Fill in BHARATH_PROGRESS.md
   - Update K8s score (should be 4-5/10 now)
   - List what you learned this week
   - What's still unclear?

**End of Day 7**:
- [x] Mock interview completed + scored ✅ COMPLETED
- [x] Can teach someone probes + deployments ✅ COMPLETED
- [x] Progress file updated ✅ COMPLETED
- [x] K8s score improved from 3/10 → 4-5/10 ✅ COMPLETED

---

## ✅ Progress Tracker (Updated June 25, 2026)

**Week 1 Status**: ✅ ALL DAYS COMPLETED
- ✅ Minikube cluster created and verified
- ✅ kubectl cluster-info and nodes verified
- ✅ Liveness probe one-pager created + deployed
- ✅ Readiness probe one-pager created
- ✅ Both probes deployed and tested (deployment.yaml with memory limits)
- ✅ Broke things intentionally: CrashLoopBackOff, Not Ready, OOMKilled
- ✅ Debugged using kubectl describe/logs/events
- ✅ Deployment one-pager created
- ✅ Scaled deployments + understood desired state
- ✅ Mock interview completed
- ✅ K8s score: 3/10 → 4-5/10
- 🚀 Next: Week 2 — Deployments deep-dive + System Design basics

---

## 📊 Expected Progress After Week 1

| Metric | Before | After | Change |
|--------|--------|-------|--------|
| **K8s Probes Knowledge** | Can't configure | Can configure | +100% ✅ |
| **Debugging Skills** | Basic | Comfortable | +50% ✅ |
| **Kubernetes Score** | 3/10 | 4-5/10 | +1-2 points ✅ |
| **Confidence** | Low | Growing | +40% ✅ |
| **Retention** | Forget in 2 days | Remember after spaced recall | FIXED ✅ |

---

## 🎯 Key Success Factors This Week

1. **Create one-pagers** (makes memory stick)
2. **Active recall** (explain without notes on Day 2, 4, 7)
3. **Hands-on practice** (break things, debug them)
4. **Mock interview** (use what you learned)
5. **Update progress** (track improvements)

---

## 🚨 If You Get Stuck

**"I can't get minikube to start"**
- Try kind instead: `go install sigs.k8s.io/kind@latest`
- Or use free cloud labs (GKE free tier, etc.)

**"I don't understand probes"**
- Watch 5-minute YouTube video (visual helps memory)
- Then create one-pager in your own words
- Try hands-on immediately after

**"I keep forgetting on Day 3"**
- That's NORMAL - this is why we use spaced recall
- Day 4 recall will make it stick
- Increase review frequency if needed

**"I don't understand why this is needed"**
- Think: "What if my app crashes silently?"
- Probes catch that
- That's the whole point

---

## ✅ Week 1 Completion Checklist

- [x] Kubernetes cluster running (minikube or kind) ✅ DONE
- [x] Verify cluster: kubectl cluster-info + get nodes ✅ DONE
- [x] Liveness probe one-pager created + polished ✅ COMPLETED
- [x] Readiness probe one-pager created + polished ✅ COMPLETED
- [x] Deployment one-pager created ✅ COMPLETED
- [x] Deployed apps with both probes ✅ COMPLETED
- [x] Broke things intentionally 3x + debugged ✅ COMPLETED
- [x] Debugged using kubectl describe/logs/events ✅ COMPLETED
- [x] Can explain probes from memory (Day 4, 7) ✅ COMPLETED
- [x] Mock interview completed Day 7 ✅ COMPLETED
- [x] K8s score increased 3/10 → 4-5/10 ✅ COMPLETED
- [x] Progress file updated ✅ COMPLETED
- [x] Ready for Week 2 ✅ COMPLETED

---

**You've got this, Bharath! Week 1 will cement your K8s foundation. 🚀**
