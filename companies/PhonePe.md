# PhonePe

## Company Profile
- **Founded**: 2015
- **HQ**: Bangalore, India
- **Team Size**: ~1000+ engineers
- **Funding**: Acquired by Walmart (2020), now independent division
- **What They Do**: Digital payments, wallet, UPI, bill payments, e-commerce

## AWS & SRE Profile
- **AWS Adoption Level**: Cloud-Native (massive scale, multi-region)
- **DevOps Maturity**: Advanced CI/CD, Kubernetes-first architecture
- **Infrastructure**: AWS + self-managed Kubernetes clusters
- **Scale**: 100M+ users, 50M+ daily active users, handles 200K+ TPS
- **Philosophy**: "Reliability at massive scale, India's payment backbone"

## Compensation & Benefits (50 LPA INR Target)
- **Salary Range**: 50-65 LPA INR for Senior SRE/DevOps
- **Bonus**: 15-20% of base (strong performer expectation)
- **Stock**: RSUs (Walmart-backed, can be significant)
- **Benefits**:
  - Health: Comprehensive health insurance
  - Relocation: Fully covered for senior roles
  - PTO: 20+ days
  - WFH: Flexible (2-3 days in office)
  - Learning: Strong learning budget
- **Remote Policy**: Hybrid, Bangalore preferred for senior roles

## Tech Stack
| Layer | Technologies |
|-------|--------------|
| Cloud | AWS (EC2, S3, RDS, DynamoDB, Lambda, SQS, SNS) |
| Containerization | Docker, Kubernetes (self-managed + EKS) |
| Orchestration | Kubernetes heavily (this is critical) |
| IaC | Terraform, Helm, custom tools |
| CI/CD | GitLab CI, internal tools, Argo CD |
| Monitoring | Prometheus, Grafana, ELK, DataDog |
| Databases | Cassandra, MySQL, Redis, Elasticsearch |
| Languages | Java (primary), Python, Go |
| Message Queue | Kafka (heavy usage) |

## Why PhonePe is Different
PhonePe is not just a payments app - it's a **super app** with complex backend:
- Payment processing (UPI, cards, wallet)
- Merchant services
- Insurance products
- Bill payments
- Financial services integration
- E-commerce integration

This means SRE/DevOps must handle:
- Complex service dependencies
- Multiple compliance frameworks
- Real-time settlements
- Cross-service reliability
- India-scale operations

## Role Opportunities
| Position | Level | Key Focus | Status |
|----------|-------|-----------|--------|
| Senior SRE | Senior (IC4) | Platform reliability, incident response, Kubernetes | Active |
| SRE Manager | Manager | Leading teams, strategy | Periodic |
| DevOps Engineer | Senior | Infrastructure, automation | Always |
| Platform Engineer | IC4-IC5 | Core platform services | Sometimes |

## Interview Process
- **Stage 1: Phone Screen** (45 min)
  - Culture fit + Kubernetes basics
  - "Describe a production incident and your role in resolution"
  - Focus: Communication, technical depth, incident understanding

- **Stage 2: Kubernetes Deep-Dive** (90 min) ⚠️ CRITICAL
  - You will be tested heavily on Kubernetes
  - "Troubleshoot a pod stuck in CrashLoopBackOff with resource limits"
  - "Design Kubernetes manifests for a distributed payment system"
  - "How would you handle 100+ microservices upgrades safely?"
  - This round separates candidates significantly

- **Stage 3: System Design** (90 min)
  - "Design payment processing pipeline at PhonePe scale"
  - Focus: Multi-region, failure modes, compliance
  - Expect: "How do you ensure idempotency?" "What about network partitions?"

- **Stage 4: AWS + Infrastructure** (60 min)
  - Deep AWS knowledge
  - "Design a disaster recovery strategy for payment services"
  - Focus: Cost optimization, high availability

- **Stage 5: Hiring Manager** (45 min)
  - Career goals, growth opportunity
  - Culture and values alignment
  - Why PhonePe? Why now?

**Typical Timeline**: 4-8 weeks
**Acceptance Rate Estimate**: ~5-8% (very selective, pays top dollar)

## Critical Knowledge Areas for PhonePe

### Must-Know Topics (Non-Negotiable)
1. **Kubernetes expertise** (not just basic knowledge)
   - Pod lifecycle, health checks, resource management
   - StatefulSets, DaemonSets, operators
   - Custom Resource Definitions (CRDs)
   - Network policies, ingress, service mesh (Istio?)
   - Cluster autoscaling, node management
   - Troubleshooting common issues

2. **Payment Systems at Scale**
   - UPI protocol and ecosystem
   - Settlement and reconciliation
   - Idempotency and duplicate handling
   - Fraud detection systems
   - Compliance (RBI, PCI)

3. **Distributed Systems**
   - Multi-region architecture
   - Data consistency models
   - Failure modes and recovery
   - Circuit breakers, retries, timeouts

4. **Observability**
   - Prometheus + Grafana deep knowledge
   - ELK Stack for log aggregation
   - Distributed tracing (if they use it)
   - SLI/SLO definition and monitoring

### Interview Questions You'll Face
- "Walk me through your Kubernetes clusters - how many nodes, how do you scale?"
- "How would you handle a 10x traffic spike in UPI payments?"
- "Design a circuit breaker for payment retries"
- "How do you handle database failover while processing payments?"
- "Tell us about your most complex incident at scale"
- "How would you upgrade Kubernetes from 1.24 to 1.28 with zero downtime?"

## Your Fit Assessment
**Current Status**: [To be assessed]

**PhonePe-Specific Requirements**:
- Kubernetes knowledge: Must be 8+/10 (critical differentiator)
- System design: Must handle large-scale systems
- Incident experience: Real production incident stories preferred
- Payment domain: Nice to have, but can learn

**What You Need to Prep**:
1. Kubernetes: Invest 40% of prep time here
2. System design: 30%
3. Payment systems: 20%
4. AWS: 10%

## Why PhonePe is Great for 50 LPA+
✅ Pays at top of 50 LPA range (often 55-65 LPA)  
✅ Walmart-backed stability  
✅ Scale: 100M+ users (impressive)  
✅ Technical credibility (payment infrastructure)  
✅ Strong learning environment  
✅ RSU upside potential  

## Red Flags to Avoid in Interviews
- Saying you don't know Kubernetes well (it's core)
- Not having production incident stories
- Weak system design thinking
- Inability to estimate scale correctly
- Not understanding compliance/reliability in payments

## Networking & Referrals
- **LinkedIn**: Search "PhonePe SRE", "PhonePe DevOps" - many eng managers active
- **Glassdoor**: Check recent interviews (they post questions!)
- **Referral Value**: High (can jump phone screen if referred)
- **Employee Referral Bonus**: 1 LPA (ask your referrer)

## Your Action Plan
- [ ] Deep Kubernetes study (this is the differentiator)
- [ ] Learn payment systems fundamentals
- [ ] Prepare 5+ incident response stories
- [ ] System design: Design PhonePe architecture
- [ ] Get referral if possible (dramatically increases chances)
- [ ] Mock interview: Heavy Kubernetes focus

## Compensation Negotiation Strategy
PhonePe negotiation points:
- **Base Salary**: Less negotiable (standardized), but senior hires can get +5%
- **Bonus**: Tied to company performance + your performance
- **RSU**: Ask about vesting schedule, refresh policy
- **Sign-on**: New hires sometimes get 2-3 LPA
- **Relocation**: Full coverage usually offered

## Status
- **Priority for 50 LPA**: 🔴 **CRITICAL** (Pays well, hiring actively, scale impressive)
- **Interview Difficulty**: Hard (Kubernetes mastery required)
- **Timeline**: Needs 4-6 weeks serious prep
- **Success Probability**: 70% if Kubernetes prep is solid
- **Last Updated**: 2024-01-22

---

**Key Message**: PhonePe will test you on Kubernetes heavily. This is your make-or-break topic. If you're weak on K8s, PhonePe will be tough. But if you master Kubernetes, you'll stand out.
