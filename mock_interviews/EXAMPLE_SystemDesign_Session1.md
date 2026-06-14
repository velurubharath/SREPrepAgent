# Mock Interview: System Design - Session 1

## Interview Scenario
- **Role**: Senior SRE / DevOps Engineer
- **Company Context**: High-traffic e-commerce platform (Amazon-like scale)
- **Interview Stage**: Technical Round
- **Date**: 2024-01-20
- **Duration**: 60 minutes

---

## Question 1: Design a Multi-Region, Highly Available System

### The Question
> You're designing the infrastructure for an e-commerce platform that processes 1 million requests per second globally. The business requires:
> - 99.99% availability (4 nines)
> - Sub-100ms response times globally
> - Automatic failover in case of region failure
> - Compliance with multiple regional data residency laws
> 
> Walk me through your architecture, including compute, storage, networking, and operational aspects. How would you handle a regional AWS outage?

### Your Answer

**Initial Understanding & Clarifications:**
I'd first confirm:
- Is this read-heavy or balanced read/write?
- Can we replicate data globally, or must some data stay in-region?
- What's the acceptable data loss in a disaster?
- Budget constraints?

Assuming: 60% reads, 40% writes, eventual consistency acceptable, <1 min RPO (Recovery Point Objective)

**Architecture Overview:**

```
Global Traffic → Route53 (health-checked routing)
                 ↓
    ┌──────────────────────────┐
    │   US-EAST-1 (Primary)    │
    │   ALB → ECS/EKS Cluster  │
    │   ↓ (replication)        │
    │   RDS Aurora (primary)   │
    └────────────┬─────────────┘
                 │
    ┌────────────┴──────────────┐
    │                           │
    │ EU-WEST-1 (Secondary)    │ AP-SOUTHEAST-1 (Tertiary)
    │ ALB → EKS Cluster        │ ALB → EKS Cluster
    │ RDS Aurora (read-replica)│ RDS Aurora (read-replica)
    └───────────────────────────┘
```

**Components:**

1. **DNS & Routing**
   - Route53 with health checks on each region
   - Failover policy: healthy region always gets traffic
   - TTL: 10-30 seconds for quick failover

2. **Compute**
   - EKS cluster in each region (3+ AZs per region)
   - Auto-scaling groups: min 3, max based on load
   - Pod disruption budgets to maintain availability during failures

3. **Data Layer**
   - RDS Aurora MySQL with cross-region read replicas
   - Promotion strategy for replica if primary fails
   - DynamoDB for session storage (built-in global tables)
   - ElastiCache Redis for caching (replicated globally)

4. **Static Content & Media**
   - S3 with cross-region replication
   - CloudFront CDN in front of S3
   - Object versioning enabled for data protection

5. **Message Queue & Events**
   - SQS for async operations (DLQ for failed messages)
   - SNS for notifications
   - Each region has its own queues + cross-region replication for resilience

6. **Monitoring & Observability**
   - CloudWatch in primary + cross-region aggregation
   - X-Ray for distributed tracing
   - Custom metrics for business KPIs
   - Alarms with multi-region health dashboard

**Handling Regional Outage:**

*Scenario: US-EAST-1 becomes unhealthy*

1. **Detection (2-5 minutes)**
   - Route53 health check fails on US-EAST-1 ALB
   - CloudWatch alarm triggers

2. **Automatic Failover (10-30 seconds)**
   - Route53 stops routing to affected region
   - Traffic shifts to EU-WEST-1 + AP-SOUTHEAST-1
   - Read-replicas are already warm in those regions

3. **Promotion (5-15 minutes)**
   - If US-EAST-1 truly failed, promote read-replica to primary
   - DNS updated to point to new primary
   - Write traffic routed to new primary region

4. **Recovery**
   - Investigate root cause while running on secondary
   - Don't rush to failback to primary
   - Add region capacity if needed to handle consolidated load

**Operational Aspects:**

- **Data Consistency**: Eventual consistency within 100ms for reads, strong consistency for critical operations (checkout)
- **Disaster Recovery**: Regular failover drills (monthly)
- **Cost Optimization**: Multi-region adds ~2.5x cost; justified by availability requirement
- **Compliance**: Data residency enforced at application layer; routing rules respect regional laws

### Mentor Feedback

**Strengths:** ✅
- Good high-level architecture with clear component separation
- Understood the multi-AZ + multi-region strategy for 4 nines
- Addressed data consistency concerns
- Thought about operational automation (Route53 health checks)
- Mentioned disaster recovery strategy

**Areas to Improve:** ⚠️
- Didn't explicitly discuss costs (should have mentioned 2.5x budget impact)
- Skipped network architecture (VPC, peering, transit gateway)
- No mention of circuit breakers or chaos engineering practices
- Didn't quantify failover time targets
- Missed operational runbooks for incident response

**Industry Standard Answer:**
A top candidate would additionally discuss:
- **Network**: Direct Connect for private, consistent connectivity; VPC peering strategy
- **Operational Excellence**: Runbooks for each failure scenario, post-mortems process
- **Testing**: Chaos engineering - intentionally failing regions to test detection/recovery
- **Cost**: Break down infrastructure costs + strategies to optimize (reserved capacity, spot instances)
- **Automation**: Infrastructure-as-Code (CDK/Terraform) for reproducible deployments

**Key Takeaway:**
> Always quantify your assumptions and failures modes. "We fail over in X seconds and accept Y data loss" is better than leaving it ambiguous. Also, think about operational reality - infrastructure doesn't just appear, you need CI/CD, runbooks, and testing.

### Score: 7.5 / 10

**Breakdown:**
- Architecture: 8/10
- Failover Strategy: 7/10
- Operational Thinking: 6/10
- Communication: 8/10
- Depth: 7/10

---

## Question 2: Troubleshooting Scenario - Pods Stuck in CrashLoopBackOff

### The Question
> You get an alert that 30% of pods in your EKS cluster are in CrashLoopBackOff state. The rollout happened 10 minutes ago. Walk me through:
> 1. How you'd diagnose the issue
> 2. What tools you'd use
> 3. How you'd mitigate immediately
> 4. How you'd prevent this in the future

### Your Answer

**Immediate Diagnosis (First 2 minutes):**

```bash
# 1. Confirm the issue
kubectl get pods -n production | grep CrashLoop

# 2. Get pod status
kubectl describe pod <pod-name> -n production
# Look for: Error messages, Exit codes, Resource issues

# 3. Check logs
kubectl logs <pod-name> -n production --previous
# (--previous gets logs from crashed container)

# 4. Check recent events
kubectl get events -n production --sort-by='.lastTimestamp'
```

**Triage Questions:**
- When did this start? (Within 10 min of rollout = likely deployment issue)
- Are older pod versions still running? (Compare deployment manifest)
- Is it every pod or a subset? (Indicates image vs. environment issue)
- What changed? (Check git diff on deployment)

**Likely Causes (in order of probability):**

1. **Application code crash** (40%)
   - New code has bug causing immediate exit
   - Check logs for stack traces
   - Rollback immediately

2. **Missing dependency/secret** (30%)
   - New container image is missing a library
   - ConfigMap/Secret not mounted
   - Check `kubectl get cm`, `kubectl get secrets`

3. **Resource constraints** (15%)
   - Pod can't get requested memory/CPU
   - Check node capacity: `kubectl top nodes`
   - Check pod requests vs. limits

4. **Health check failures** (10%)
   - Liveness probe failing immediately
   - Check probe configuration in deployment
   - Temporarily disable if it's failing prematurely

5. **Networking/DNS** (5%)
   - Pod can't reach external services
   - Check DNS: `kubectl run -it --rm=true debug --image=busybox -- nslookup`

**Immediate Mitigation (0-5 minutes):**

Option 1 (Fast): Rollback the deployment
```bash
kubectl rollout undo deployment/myapp -n production
kubectl rollout status deployment/myapp -n production
```

Option 2 (Smart): If you know the issue
```bash
# Update deployment with fix (e.g., add missing secret)
kubectl set env deployment/myapp -n production NEW_VAR=value
kubectl rollout status deployment/myapp -n production
```

**Prevention for the Future:**

1. **Pre-deployment validation**
   - Dry-run in staging environment for 5 minutes
   - Load test critical endpoints
   - Check resource availability before pushing

2. **Better deployment practices**
   - Use canary deployments (10% traffic to new version first)
   - Implement readiness checks before marking healthy
   - Set liveness probe with appropriate initial delay

3. **Monitoring & Alerting**
   - Alert on CrashLoopBackOff immediately
   - Track deployment success rate
   - Monitor pod restart count

4. **Infrastructure-as-Code**
   - Store deployment YAML in git with reviews
   - Use Helm/Kustomize to template configurations
   - Validate manifests before deploy: `kubeval`

### Mentor Feedback

**Strengths:** ✅
- Systematic diagnostic approach (confirm → triage → investigate)
- Knew the right kubectl commands
- Prioritized immediate mitigation (rollback) over just debugging
- Understood root causes and probability order
- Thought about prevention

**Areas to Improve:** ⚠️
- Didn't mention using monitoring/alerting tools (DataDog, Prometheus)
- No discussion of how to communicate status to stakeholders during incident
- Didn't discuss post-incident review/blameless postmortem
- Could have been faster in making rollback decision
- Missed mentioning init containers as potential issue

**Industry Standard Answer:**
Top candidates add:
- **Incident Communication**: "I'd notify #incidents Slack channel and create incident ticket"
- **Staged Rollback**: Don't always rollback immediately - sometimes staging issue is better investigated
- **Observability**: Show how dashboards would have alerted earlier
- **Automation**: "We have a GitOps operator that detects failed deployments and auto-reverts"

**Key Takeaway:**
> In real incidents, speed matters but decisions matter more. You don't always rollback immediately - sometimes you need 30 seconds to understand if it's safe. But you DO need to make a decision quickly and involve the right people.

### Score: 8 / 10

**Breakdown:**
- Diagnosis Process: 8/10
- Tools Knowledge: 8/10
- Mitigation Speed: 7/10
- Prevention Thinking: 8/10
- Communication: 7/10

---

## Overall Session Feedback

### Strengths
- Clear thinking about complex systems
- Good command of Kubernetes and AWS
- Systematic approach to troubleshooting
- Balanced between speed and accuracy

### Development Areas
- **Operational Communication**: Include stakeholder updates in your process
- **Cost/Budget Awareness**: Remember to discuss cost implications
- **Chaos Engineering**: Think about intentional failure testing
- **Automation**: Always mention how you'd automate this in the future

### Recommended Study Topics
Based on this interview, focus next week on:
1. **Disaster Recovery Drills**: Practice full-region failover scenarios
2. **Operational Runbooks**: Create playbooks for common incidents
3. **Infrastructure-as-Code**: Deep dive on Terraform/CDK for reliability
4. **Kubernetes Advanced**: StatefulSets, DaemonSets, custom operators

### Next Session Plan
- **Topic**: System Design - Build a CI/CD pipeline for 100 deploys/day
- **Difficulty**: Intermediate-Advanced
- **Prepare**: Think about stages, gates, rollback strategy

---

## Resources Referenced
- [AWS Multi-Region Architecture](https://docs.aws.amazon.com/whitepapers/latest/multi-region-application-architecture/)
- [Kubernetes Troubleshooting Guide](https://kubernetes.io/docs/tasks/debug-application-cluster/debug-pod-replication-controller/)
- [AWS Well-Architected Framework - Reliability Pillar](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/)
