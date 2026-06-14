# Mock Interview Repository

## Structure

```
mock_interviews/
├── by_topic/
│   ├── kubernetes/
│   ├── aws_services/
│   ├── system_design/
│   ├── incident_management/
│   └── behavioral/
└── by_company/
    ├── amazon_sre/
    ├── google_sre/
    ├── netflix_platform/
    └── [other companies]/
```

## Template: interview_session.md

```markdown
# Mock Interview: [Topic/Company] - Session [#]

## Interview Scenario
- **Role**: Senior SRE / DevOps Engineer
- **Company Context**: [e.g., "High-traffic e-commerce platform"]
- **Interview Stage**: Phone Screen / Technical / System Design
- **Date**: YYYY-MM-DD
- **Duration**: 45-60 minutes

## Question 1: [Question Title]

### The Question
> [Full question as asked]

### Your Answer
[Your response goes here]

### Mentor Feedback
- **Strengths**: [What you did well]
- **Areas to Improve**: [What could be better]
- **Industry Standard Answer**: [How a top candidate would answer]
- **Key Takeaway**: [What to remember]

### Score: __ / 10

---

## Question 2: [Question Title]

[Same structure as Question 1]

---

## Overall Session Feedback

### Strengths
- [What went well overall]

### Development Areas
- [Priority areas to work on]

### Recommended Study Topics
- [Based on this interview, focus on...]

### Next Session Plan
- [What to practice before next session]

---

## Resources Referenced
- [Documentation/articles mentioned]
- [Follow-up reading suggestions]
```

---

## How to Use This

### For Practice
1. **Pick a topic** you want to practice (or have mentor assign one)
2. **Read the question** (or have mentor give you the Q verbally)
3. **Write/speak your answer** - be thorough
4. **Submit for review** - mentor will provide detailed feedback
5. **Refine and retry** - practice weak areas

### For Building Your Bank
As you interview, **document your questions**:
- Questions you actually got asked
- How you answered and what feedback you got
- Similar questions to practice with

### Topics to Cover

**By Frequency at Top Companies:**
- [ ] Kubernetes Architecture & Troubleshooting (very common)
- [ ] AWS Service Architecture (ECS, EKS, Lambda, RDS, etc.)
- [ ] System Design (scaling, availability, cost optimization)
- [ ] Incident Management & Postmortems
- [ ] CI/CD Pipeline Design
- [ ] Infrastructure-as-Code
- [ ] Observability & Monitoring
- [ ] Networking & Load Balancing
- [ ] Behavioral Questions (tell me about a conflict, failure, success)

---

## Sample Question Bank by Difficulty

### Warm-up (Easy)
- Walk me through your understanding of containerization
- What's the difference between stateless and stateful services?
- Explain what a load balancer does

### Intermediate
- Design a CI/CD pipeline for a microservices application
- How would you troubleshoot a pod that's stuck in CrashLoopBackOff?
- Explain your approach to disaster recovery planning

### Advanced (System Design)
- Design a multi-region, highly available system for 1M requests/sec
- How would you migrate a monolithic application to microservices?
- Design an observability system for a large Kubernetes cluster

### Behavioral
- Tell me about a time you resolved a critical production incident
- How do you approach learning a new technology?
- Describe a time you disagreed with your team

---

## Tracking Your Progress

| Session | Topic | Q1 Score | Q2 Score | Q3 Score | Average | Date |
|---------|-------|----------|----------|----------|---------|------|
| 1 | Kubernetes | 6/10 | 7/10 | 6/10 | 6.3 | 2024-01-15 |
| 2 | System Design | 7/10 | 8/10 | 7/10 | 7.3 | 2024-01-22 |

