# 🎯 Bharath's Week 2 Detailed Plan (40+ LPA Strategy)

**Goal**: Master K8s Deployments + Debugging deeply + Start System Design basics

**Timeline**: June 22-28, 2026

**K8s Target**: 5-6/10 (from 4-5/10 after Week 1)

**Expected Outcome**: Ready for CAPGEMINI/INFOSYS phone screen; can handle deployment + debugging questions

---

## 📋 Week 2 Learning System

Same pattern as Week 1 (spaced repetition):
- **Day 1**: Learn + Create one-pager
- **Day 2**: Active recall + practice
- **Day 4**: Spaced recall + hands-on
- **Day 7**: Mock interview + integrate everything

**Week 2 Topics**:
1. Rolling updates & rollbacks (K8s)
2. StatefulSets vs Deployments
3. Resource management (QoS classes, limits, requests)
4. System design basics (multi-region, load balancing)
5. Incident response narrative building

---

## 🗓️ Day-by-Day Breakdown

### **Day 1 (June 22 - Monday)**

**Goal**: Deep-dive Rolling Updates + Rollbacks (building on Week 1 deployment basics)

**Tasks** (75 min total):

1. **Spaced Recall — Week 1 Review** (10 min)
   - Without notes: Explain liveness probe, readiness probe, and deployment basics
   - Write what you couldn't remember → fill gaps from your one-pagers

2. **Learn Rolling Updates** (20 min)
   - How does Kubernetes update pods without downtime?
   - Key fields: `maxSurge`, `maxUnavailable`
   - Recreate vs RollingUpdate strategy

3. **Create One-Pager: rolling_updates.md** (15 min)
   - File: `study_gaps/k8s_concept_cheatsheets/rolling_updates.md`
   - Cover: How it works, maxSurge, maxUnavailable, rollback command

4. **Hands-On Practice** (30 min)
   - Update your deployment.yaml image version
   - Watch rollout: `kubectl rollout status deployment sre`
   - Simulate bad deploy (wrong image): `kubectl set image deployment/sre nginx=nginx:bad-tag`
   - Watch it fail → rollback: `kubectl rollout undo deployment/sre`
   - Verify: `kubectl rollout history deployment/sre`

**Key Commands to Learn**:
```bash
kubectl rollout status deployment <name>      # Watch rollout progress
kubectl rollout history deployment <name>     # See revision history
kubectl rollout undo deployment <name>        # Rollback to previous version
kubectl rollout undo deployment <name> --to-revision=2  # Rollback to specific version
kubectl set image deployment/<name> <container>=<image>:<tag>  # Update image
```

**End of Day 1**:
- [x] Recalled Week 1 concepts (liveness, readiness, deployment) ✅ COMPLETED
- [x] Understand rolling update strategy ✅ COMPLETED
- [x] rolling_updates.md one-pager created ✅ COMPLETED
- [ ] Practiced rollout + rollback hands-on

---

### **Day 2 (June 23 - Tuesday)**

**Goal**: StatefulSets — understand when NOT to use Deployments

**Tasks** (75 min total):

1. **Active Recall — Rolling Updates** (5 min)
   - Explain rolling update without notes
   - What are maxSurge and maxUnavailable?

2. **Learn StatefulSets** (20 min)
   - What problem do StatefulSets solve?
   - Stable network identity (pod-0, pod-1, pod-2)
   - Ordered startup and shutdown
   - Persistent storage (PVC per pod)
   - When to use: databases, Kafka, Zookeeper

3. **Create One-Pager: statefulsets.md** (15 min)
   - File: `study_gaps/k8s_concept_cheatsheets/statefulsets.md`
   - Cover: Definition, when to use vs Deployment, key differences

4. **Practice Q&A** (20 min)
   - Q1: "When would you use a StatefulSet instead of a Deployment?"
   - Q2: "What happens if a StatefulSet pod crashes — does it get a new name?"
   - Q3: "Can you scale a StatefulSet the same way as a Deployment?"
   - Write full answers, then verify

5. **Hands-On** (15 min)
   - Review: `kubectl get statefulsets` (even if none running — understand the output format)
   - Read the StatefulSet docs section: https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/

**End of Day 2**:
- [ ] Explained rolling updates from memory
- [ ] Understand StatefulSet vs Deployment
- [ ] statefulsets.md one-pager created
- [ ] Answered StatefulSet Q&A correctly

---

### **Day 3 (June 24 - Wednesday)**

**Goal**: Resource Management deep-dive (QoS classes, limits, requests)

**Tasks** (60 min total):

1. **Learn QoS Classes** (20 min)
   - **Guaranteed**: requests == limits (both set and equal)
   - **Burstable**: requests < limits (some headroom)
   - **BestEffort**: no requests or limits set at all
   - What happens during node pressure → eviction order: BestEffort first → Burstable → Guaranteed last

2. **Create One-Pager: resource_management.md** (15 min)
   - File: `study_gaps/k8s_concept_cheatsheets/resource_management.md`
   - Cover: requests vs limits, QoS classes, OOMKilled, CPU throttling

3. **Hands-On: Trigger OOMKilled** (15 min)
   - Already did this in Week 1 Day 3 with 50M limit
   - This time: understand WHY via `kubectl describe pod` Events section
   - Look for: `OOMKilled`, `Reason: OOMKilled`, `Exit Code: 137`
   - Fix: Increase memory to 128Mi, redeploy

4. **Scenario: CPU Throttling** (10 min)
   - Set CPU limit very low (cpu: "10m")
   - Notice pod runs but slowly (not killed — CPU is throttled, not killed)
   - Understand: CPU limits throttle, memory limits kill

**End of Day 3**:
- [ ] Understand Guaranteed vs Burstable vs BestEffort
- [ ] resource_management.md one-pager created
- [ ] Observed OOMKilled + understood exit code 137
- [ ] Understand difference: CPU throttling vs memory OOMKill

---

### **Day 4 (June 25 - Thursday)**

**Goal**: Spaced recall + Start System Design basics

**Tasks** (60 min total):

1. **Spaced Recall: Week 2 Concepts** (15 min)
   - WITHOUT notes: explain rolling updates, StatefulSets, QoS classes
   - What did you forget? Go back to one-pager → rewrite in different words

2. **Introduction to System Design** (25 min)
   - Read: https://github.com/donnemartin/system-design-primer (README only today)
   - Focus on understanding these terms:
     - Load balancer (what it does, why needed)
     - Horizontal vs vertical scaling
     - Single point of failure (SPOF)
     - CAP theorem (Consistency, Availability, Partition tolerance)

3. **Create One-Pager: system_design_basics.md** (15 min)
   - File: `study_gaps/system_design/system_design_basics.md` (create new folder)
   - Cover: load balancer, horizontal scaling, SPOF, CAP theorem definition

4. **Answer Practice Questions** (5 min)
   - Q1: "Pod OOMKilled. What does that mean and what do you do?"
   - Q2: "Your Deployment has 5 replicas. You update the image. Describe what happens step by step."
   - Q3: "Why would you use a StatefulSet for a database but a Deployment for a web server?"

**End of Day 4**:
- [ ] Recalled Week 2 K8s concepts from memory
- [ ] Understand basic system design terms
- [ ] system_design_basics.md one-pager created
- [ ] Answered all 3 practice questions

---

### **Day 5 (June 26 - Friday)**

**Goal**: Kubectl debugging mastery + ConfigMaps & Secrets

**Tasks** (60 min total):

1. **Master kubectl debugging commands** (20 min)
   - Practice each command on your running deployment:
   ```bash
   kubectl get pods -o wide                    # See which node each pod is on
   kubectl describe pod <name>                 # Full detail: events, limits, probes
   kubectl logs <name>                         # Container stdout
   kubectl logs <name> --previous             # Logs from crashed container
   kubectl exec -it <name> -- /bin/sh         # Shell into running container
   kubectl top pods                            # CPU/memory usage (if metrics-server installed)
   kubectl get events --sort-by=.lastTimestamp # Events sorted by time
   ```

2. **Learn ConfigMaps & Secrets** (20 min)
   - ConfigMap: Store non-sensitive config (env vars, config files)
   - Secret: Store sensitive data (passwords, API keys) — base64 encoded
   - How to mount them in pods (env var vs volume)

3. **Hands-On: Add ConfigMap to your deployment** (15 min)
   - Create a ConfigMap with an env var
   - Mount it in your nginx deployment
   - Verify env var inside pod: `kubectl exec -it <pod> -- env`

4. **One-Pager: configmaps_secrets.md** (5 min)
   - File: `study_gaps/k8s_concept_cheatsheets/configmaps_secrets.md`
   - Cover: difference, when to use each, how to mount

**End of Day 5**:
- [ ] Comfortable with all kubectl debugging commands
- [ ] Understand ConfigMaps vs Secrets
- [ ] ConfigMap added to deployment + verified
- [ ] configmaps_secrets.md created

---

### **Day 6 (June 27 - Saturday)**

**Goal**: Build your first incident response narrative

**Tasks** (45 min total):

1. **Learn Incident Response Structure** (10 min)
   - STAR format for SRE incidents:
     - **S**ituation: What was happening in production?
     - **T**ask: What was your responsibility?
     - **A**ction: What did you do step by step?
     - **R**esult: What was the outcome?

2. **Write YOUR Incident Story** (25 min)
   - Think of a real production incident from IBM/previous work
   - If none: use a realistic scenario based on what you've learned this week
   - **Example scenario to write about**:
     > "Our nginx pods started OOMKilling repeatedly during peak traffic. I used kubectl describe pod to find the OOMKilled events, checked resource limits — they were too low (50Mi). Increased to 128Mi, redeployed with rolling update, monitored rollout status. No downtime. Added memory alerting after."
   - File: `mock_interviews/incident_response_1.md`
   - Make it 3-5 minutes when spoken aloud

3. **Polish + Time yourself** (10 min)
   - Read it aloud — does it take 3-5 minutes?
   - Trim if too long, add detail if too short
   - Focus on YOUR actions (I did X, I checked Y, I decided Z)

**End of Day 6**:
- [ ] Understand STAR format for incidents
- [ ] First incident story written + polished
- [ ] Can tell it in 3-5 minutes

---

### **Day 7 (June 28 - Sunday)**

**Goal**: MOCK INTERVIEW — Deployment + Debugging + Early System Design

**Tasks** (60 min total):

1. **Mock Interview: K8s Deployment Scenario** (25 min)
   - **Scenario A**: "You deployed a new version of your app. 2 minutes later, half the pods are in CrashLoopBackOff and the rest are healthy. Walk me through how you diagnose and fix it."
   - Answer out loud — full narrative (5-7 min)
   - Key points to hit:
     - Check rollout status
     - kubectl describe + kubectl logs
     - Identify the bad image/config
     - Roll back: `kubectl rollout undo`
     - Verify pods healthy
     - Root cause + prevention

2. **Mock Interview: Resource Question** (15 min)
   - **Q**: "What's the difference between resource requests and limits? What happens when a pod exceeds its memory limit?"
   - Answer: Cover requests (scheduling), limits (enforcement), OOMKilled, exit 137

3. **Mock Interview: System Design Intro** (10 min)
   - **Q**: "How would you design a highly available web service? Walk me through the basics."
   - Answer: Load balancer → multiple pods → health checks → auto-restart on failure
   - Keep it simple — this is Week 2, you'll go deeper in Week 3

4. **Score + Update Progress** (10 min)
   - Score each answer /10
   - Update BHARATH_PROGRESS.md with Week 2 K8s score
   - List what you still find unclear → that's Week 3 focus

**End of Day 7**:
- [ ] Mock interview A completed + scored
- [ ] Can explain resource requests/limits/OOMKilled clearly
- [ ] Gave basic system design answer
- [ ] Progress file updated with Week 2 K8s score

---

## ✅ Week 2 Completion Checklist

### K8s Concepts
- [x] Rolling updates one-pager created + practiced rollback ✅ COMPLETED
- [ ] StatefulSets one-pager created + know when to use
- [ ] Resource management one-pager (QoS, OOMKilled, throttling)
- [ ] ConfigMaps + Secrets one-pager + hands-on
- [ ] kubectl debugging commands practiced (logs, describe, exec, events)

### System Design
- [ ] system_design_basics.md one-pager created
- [ ] Know: load balancer, horizontal scaling, SPOF, CAP theorem

### Incident Response
- [ ] First incident story written (STAR format)
- [ ] Can tell it in 3-5 minutes

### Mock Interview
- [ ] Week 2 mock interview completed + scored
- [ ] K8s score updated: 4-5/10 → 5-6/10
- [ ] Progress file updated
- [ ] Ready for Week 3

---

## 📊 Expected Progress After Week 2

| Metric | After Week 1 | After Week 2 | Change |
|--------|-------------|--------------|--------|
| **K8s Score** | 4-5/10 | 5-6/10 | +1 point |
| **Deployment Skills** | Basic | Rolling updates + rollbacks | +Advanced |
| **Debugging** | Basic kubectl | Full debugging toolkit | +Complete |
| **System Design** | 0/10 | 2/10 (basics started) | First steps |
| **Incident Response** | 0 stories | 1 polished story | Foundation |
| **Interview Readiness** | Not ready | CAPGEMINI/INFOSYS screenable | Ready |

---

## 🗂️ One-Pagers to Create This Week

```
study_gaps/k8s_concept_cheatsheets/
├── rolling_updates.md          ← Day 1
├── statefulsets.md             ← Day 2
├── resource_management.md      ← Day 3
├── configmaps_secrets.md       ← Day 5

study_gaps/system_design/
└── system_design_basics.md     ← Day 4 (new folder)

mock_interviews/
└── incident_response_1.md      ← Day 6
```

---

## 🚨 If You Get Stuck

**"I don't understand StatefulSets"**
- Think: database with 3 replicas. Each needs its OWN disk. They need stable names so they can find each other.
- Deployment gives random names + shared disk. StatefulSet gives pod-0, pod-1, pod-2 + individual disks.

**"System design feels overwhelming"**
- Start tiny: "How does traffic reach your nginx pod?" → Load balancer → Service → Pod
- That IS system design. Build from what you know.

**"I can't think of an incident story"**
- Use the OOMKilled scenario from Day 3 this week — you lived it hands-on
- Treat it as real: "In a production scenario I was debugging..."

**"Rolling update rollback isn't working"**
- Check `kubectl rollout history` to see revisions
- Make sure your deployment has `revisionHistoryLimit` > 0 (default is 10, so you're fine)

---

## 📅 Week 3 Preview (System Design + AWS)

After Week 2, you'll have K8s at 5-6/10. Week 3 shifts focus:
- **Multi-region architecture** (your DR experience as foundation)
- **Load balancing + auto-scaling**
- **AWS EKS** (you have ECS exp — EKS is similar)
- **Monitoring + alerting** (builds on your Dynatrace strength)
- **Goal**: System Design score 6/10 → Ready for Freshworks/MYNTRA screens

---

**You completed Week 1 — Week 2 is where you become interview-ready. Keep the momentum! 🚀**
