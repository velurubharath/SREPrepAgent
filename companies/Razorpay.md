# Razorpay

## Company Profile
- **Founded**: 2014
- **HQ**: Bangalore, India
- **Team Size**: ~200+ engineers
- **Funding**: Well-funded, Series E
- **What They Do**: Payment infrastructure for India (payments, settlements, compliance)

## AWS & SRE Profile
- **AWS Adoption Level**: Cloud-Native (built on AWS from day 1)
- **DevOps Maturity**: Fully automated CI/CD, Kubernetes-heavy
- **Infrastructure**: AWS across multiple regions, EKS clusters
- **Scale**: Processes millions of transactions daily, sub-50ms p99 latency critical
- **Philosophy**: "Payment reliability is non-negotiable"

## Compensation & Benefits (50 LPA INR Target)
- **Salary Range**: 45-55 LPA INR for Senior SRE/DevOps
- **Bonus**: 10-15% of base (performance-based)
- **Stock Options**: 0.1-0.5% (can be significant given growth trajectory)
- **Benefits**: 
  - Health: Full health insurance + dependent coverage
  - Relocation: Covered for senior roles
  - PTO: 20+ days
  - WFH: 2-3 days/week
  - Learning Budget: Yes
- **Remote Policy**: Hybrid, primarily Bangalore office

## Tech Stack
| Layer | Technologies |
|-------|--------------|
| Cloud | AWS (EC2, ECS, EKS, RDS, DynamoDB, Lambda, S3) |
| Containerization | Docker, Kubernetes (EKS primary) |
| IaC | Terraform, CloudFormation |
| CI/CD | In-house tools + Jenkins, GitLab CI |
| Monitoring | DataDog, CloudWatch, custom dashboards |
| Databases | PostgreSQL, Redis, DynamoDB |
| Languages | Go (primary for backend), Python, Bash |

## Role Opportunities
| Position | Level | Key Focus | Status |
|----------|-------|-----------|--------|
| Senior SRE | Senior (IC4) | Platform reliability, incident response | Likely open |
| DevOps Engineer | Senior | Infrastructure automation, Kubernetes | Likely open |
| SRE Manager | Manager | Leading SRE team, process | Seasonal |

## Interview Process
- **Stage 1: Phone Screen** (30 min)
  - Culture fit, experience overview
  - Behavioral: "Tell us about a major incident you handled"
  - Focus: Communication, decision-making under pressure

- **Stage 2: Technical Round 1** (60 min)
  - System design: "Design a payment processing pipeline"
  - Focus: Scaling, reliability, trade-offs
  - Expect questions about idempotency, distributed transactions

- **Stage 3: Technical Round 2** (60 min)
  - Kubernetes deep-dive: "Troubleshoot a production issue"
  - Focus: Hands-on knowledge, debugging skills
  - Might get: "How would you migrate 100 microservices from EC2 to EKS?"

- **Stage 4: Technical Round 3** (60 min, optional)
  - Incident response simulation
  - Focus: Thinking under pressure, communication with non-tech teams

- **Stage 5: Hiring Manager** (45 min)
  - Career goals, growth, culture alignment
  - Why Razorpay? Why now?

**Typical Timeline**: 4-6 weeks
**Acceptance Rate Estimate**: ~10% (very selective)

## Why Razorpay for 50 LPA Target?
✅ Strong comp for Indian startup  
✅ Growth trajectory (now unicorn)  
✅ Serious infrastructure challenges  
✅ Stock options can make total comp 55-65 LPA  
✅ Great learning experience  

## Key Prep Areas for Razorpay

### Critical Knowledge
1. **Payment Systems**
   - Understand UPI, NEFT, RTGS, card processing
   - Idempotency in payment systems
   - Settlement and reconciliation
   - PCI compliance (basics)

2. **Distributed Systems at Payment Scale**
   - Multi-region consistency
   - Handling transaction guarantees
   - Failure modes in payment systems
   - Real-time settlement requirements

3. **Kubernetes + AWS for Payments**
   - StatefulSets vs Deployments for payment services
   - Database replication and failover
   - Load balancing for transaction consistency
   - Disaster recovery for payment data

4. **Incident Management**
   - Payment outage scenarios
   - Root cause analysis skills
   - Communication during financial incidents
   - Postmortem culture

### Interview Questions You Should Master
- "Design a payment processing system that handles 1M TPS globally"
- "How would you ensure no duplicate payments in an async system?"
- "Tell me about the most critical incident you managed"
- "How would you handle data corruption in production?"
- "What's your approach to Kubernetes disaster recovery?"

### Sample Conversation Starters
- Ask about their on-call rotation (understand severity levels)
- Ask about their incident response process (look for blameless culture)
- Ask about their Kubernetes maturity (understand their challenges)
- Ask about learning opportunities (shows you're long-term player)

## Competition Analysis
- Strong applicants will have payment domain knowledge
- Many applicants will have startup experience
- Differentiator: Can you handle financial system reliability?

## Your Fit Assessment
**Current Status**: [To be assessed in first mentor session]

**What You Need**:
- Payment systems knowledge (learn this fast)
- Strong Kubernetes troubleshooting
- Incident response stories (or create through mocks)
- System design at scale

## Contact & Networking
- **LinkedIn**: Search "Razorpay SRE" or "Razorpay DevOps" for current employees
- **Glassdoor**: Read recent interviews (valid till 3 months ago)
- **Events**: RazorCon (annual conference), DevOps meetups
- **Referrals**: Who do you know at Razorpay? (adds 10-15% interview pass rate)

## Compensation Negotiation Points
If you get an offer:
- **Stock**: Ask about option pool size and typical vesting
- **Sign-on Bonus**: First-time senior hire? Try to negotiate 5-10 LPA
- **Relocation**: Already in Bangalore? Skip. Not in Bangalore? Ask for full coverage
- **Performance Bonus**: Ask about metrics (what triggers 10% vs 15%)
- **Stock Refresh**: After vesting, do they refresh? Ask this.

## Your Next Actions
- [ ] Learn payment systems basics (UPI, NEFT, etc.)
- [ ] Master Kubernetes troubleshooting
- [ ] Prepare 3 incident management stories
- [ ] Practice system design: payment processing pipeline
- [ ] Get referral introduction if possible
- [ ] Mock interview on payment systems question

## Status
- **Priority for 50 LPA**: 🔴 **VERY HIGH** (strong fit, active hiring, growth trajectory)
- **Interview Readiness**: Needs payment domain + K8s polish
- **Timeline**: Start prep now, aim for application in 2-3 weeks
- **Success Probability**: 80% if well-prepped (they're hiring, growth company)
- **Last Updated**: 2024-01-22
