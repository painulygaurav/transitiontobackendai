# 4-Month Goals: Staff AI/ML Engineer (with strong backend depth)

Window: Dec 15, 2026 to Mar 29, 2027 (about 15 weeks). Start applying in April 2027. Mocks start the last week of March.

## 1. Target
- Role: Staff AI/ML Engineer who knows how backend systems work (Java/Spring Boot, Python/FastAPI, Postgres, Redis, Kafka, AWS, Docker, Kubernetes).
- Level: Staff only. No lower. Skip a company rather than accept a lower level.
- Companies: Databricks, Apple, Google, Amazon, Microsoft, OpenAI, Anthropic, and other top tech companies.
- Goal of this window: be interview-ready at Staff bar, not to have an offer yet.

## 2. Starting point
- 13 years of professional engineering experience. Java ~2 yrs, Python ~2 yrs, Node.js ~2 yrs, JavaScript through ServiceNow development.
- Shipped LLM and agent work: risk rating (multi-prompt, concurrent), Security Review Agent, Compliance Survey Agent. All small scale.
- DSA: knows up to linked lists, theory beyond that still to learn. About 5 problems solved. Following Abdul Bari's course in Java.
- System design, AWS and Kubernetes: no interview-level knowledge.
- Learns more slowly than most, so a retention system is required.

## 3. Success metrics (by Mar 29)
- 150 to 180 DSA problems covering all high-frequency patterns. Can solve a fresh medium in about 25 min in most patterns and attempt hards.
- 10 system designs written up, including 4 AI-system designs.
- 1 deployed flagship project with at least 5 documented failure experiments and measured load-test results.
- 10 or more mock interviews (DSA, system design, AI coding).
- A bank of 8 to 10 behavioral and scope stories.
- Applications start in April.

## 3b. Parallel goal: internal Staff role at ServiceNow
Apply to a Staff-level opening at ServiceNow as a lower-risk option and as a real practice loop before the external ones.

- Check eligibility now: minimum time in current role, manager approval, internal transfer rules and any waiting periods.
- Shortlist Staff roles that match AI/ML plus backend. Save the postings, since they show the Staff bar and help external prep too. Prefer roles that value general backend and AI depth over ServiceNow-platform-specific knowledge.
- Talk to 1 to 2 hiring managers or Staff engineers on target teams before applying. Ask what the role needs and what the interview bar is.
- Timing: prepare the story bank and flagship first. Apply late February or March by default. If a perfect role closes earlier, apply anyway as practice.
- Discuss with your manager how internal moves are handled before applying, so it is not a surprise.
- Present the agent work (risk rating, security review, compliance survey) and the flagship project as evidence of scope and ownership.

## 4. Honesty rule
Never invent scale or stories. Build the system, load-test it, and report only measured numbers. State clearly where something was simulated (for example, LLM provider latency). Every number must survive a deep-dive question.

## 5. DSA plan
Language: Java (matches the Abdul Bari course). Use Python for the AI coding round.

Method for each topic: lectures, then implement from scratch, then 8 to 12 problems.

| Dates | Topics | Problems |
|---|---|---|
| Dec 15 – Jan 11 | Recursion, arrays, hashing, stack and queue, linked list review | ~50 |
| Jan 12 – Feb 8 | Sorting, binary search, trees and BST, heaps | ~45 |
| Feb 9 – Mar 8 | Graphs, backtracking, greedy | ~45 |
| Mar 9 – Mar 29 | Dynamic programming, cold re-solves | ~30 |

If behind, drop the hardest DP problems, not earlier topics. Maintain 2 to 3 problems a day in April.

### Retention system
- Active learning: after each lecture, close the video, implement from a blank file, explain back in 5 lines.
- Struggle 20 to 25 min before any hint. Then read the solution, close it, re-implement next day from memory.
- Problem log per problem: pattern, key insight, mistake, time.
- Spaced review: re-solve failed or assisted problems at day 1, 3, 7, 21 (Anki or a spreadsheet with due dates).
- Daily: first 15 min of the morning DSA block is for due reviews.
- Weekly cold test on Sunday: 5 random old problems, timed, no notes.
- Apply the same system to system design numbers and patterns, Kafka and Redis behaviors, AWS and K8s concepts.

## 6. System design plan
- Phase 1: DDIA ch. 1 to 6, caching, indexing, replication, sharding, 3 classic designs.
- Phase 2: DDIA ch. 7 to 11, 6 more designs (rate limiter, queue, feed, chat, and similar).
- Phase 3: 4 AI-system designs (RAG at scale, inference serving, agent platform, eval pipeline). Total 10.
- Mocks twice a week from the last week of March.

## 7. Flagship project: distributed LLM workload engine
Evolves the existing risk rating, security review and compliance survey agents into three tenants on one platform. The problem: LLM workloads are slow, expensive, rate-limited and flaky, and need backend-grade reliability.

### Core design
- Ingestion: Spring Boot API with idempotency keys, per-tenant quotas, admission control.
- Queueing: Kafka partitioned by tenant and priority, DLQ, retry topic with backoff.
- Execution: Python worker fleet running each assessment as a DAG of prompts, with checkpointed state so crashes resume mid-DAG.
- Rate limiting: global Redis token bucket respecting provider limits across workers, with fair scheduling across tenants.
- Caching: Redis response and semantic cache with stampede protection.
- Storage: Postgres with partitioned results, transactional outbox, audit trail.
- Platform: workers on Kubernetes on AWS, autoscaling on Kafka lag.
- Eval: regression harness that scores output quality when prompts or models change.
- Observability: traces, per-tenant cost accounting, p50/p99 latency, token spend.

### Failure experiments (each gets a written postmortem)
- Kill a Kafka broker mid-run
- Poison messages
- Provider outage or 429 storm
- Redis failover
- Hot tenant
- Duplicate delivery
- Worker crash mid-DAG
- Postgres failover

### Numbers to measure and report
Sustained throughput, p99 under load, recovery time per failure, cost per 1,000 assessments, zero duplicate or lost results across chaos runs.

### Phases
| Dates | Work |
|---|---|
| Dec 15 – Jan 25 | Pick domain, design doc, skeleton (Spring Boot + FastAPI + Postgres, Docker) |
| Jan 26 – Mar 1 | Kafka pipeline, Redis cache and rate limits, AI inference service, deploy to K8s on AWS |
| Mar 2 – Mar 29 | Chaos tests, write-ups, README and diagrams |

## 8. Infra and applied AI plan
- Phase 1: Redis patterns, Docker, Postgres internals.
- Phase 2: Kafka (partitions, offsets, exactly-once), Kubernetes, core AWS.
- Phase 3: AI coding round practice, mock prep.
- Story bank: 15 min a day to build 8 to 10 stories (technical decision, incident, cross-team effort, failure). Present ServiceNow work as enterprise workflow and platform engineering.

## 9. Weekly schedule (about 33.5h)
| Day | Hours | Shape |
|---|---|---|
| Mon | 3 | 7:30–9:00 DSA, 7:30–9:00 pm system design |
| Tue | 3 | 7:30–9:00 DSA, 8:30–10:00 pm project (meeting 7–8 pm) |
| Wed | 3 | 7:30–9:00 DSA, 7:30–9:00 pm project |
| Thu | 3 | 7:30–9:00 DSA, 8:30–10:00 pm infra and AI (meeting 7–8 pm) |
| Fri | 8 | Learning day at office, 9:30–5:30: DSA 2h, project 3h, system design 1.5h, infra and AI 1.5h. Evening free for family. |
| Sat | 7 | 9:00–12:30 and 3:30–7:00: DSA timed set and review, system design write-up, project |
| Sun | 6.5 | DSA 2h, project 2.5h, infra and AI 1h, weekly review 1h. Family time in the afternoon. From the last week of March, mock interviews. |

Weekly time per topic: DSA about 14h, system design about 5h, project about 9h, infra and AI about 5h, review and stories about 1.5h.

Family time: Mon and Wed 6:00–7:30 pm. Tue and Thu 6:00–7:00 pm, then the meeting, then 8:00–8:30 dinner and a break.

## 10. Daily routine and health
- Weekdays: wake 6:00, water and 5 min mobility, exercise 6:15–7:00, shower and breakfast 7:00–7:30, DSA 7:30–9:00, job 9:30–6:00 with a 20 min lunch walk (no screens), evening blocks as above, wind-down 10:00–10:30, lights out 10:45, asleep by 11:00.
- Weekends: wake 6:30.
- Exercise: strength Mon, Wed, Fri. Zone 2 cardio Tue and Thu. Saturday 60 min longer cardio or a sport (with your son if possible). Sunday 30–40 min walk and mobility.
- Sleep is about 7h and is not cut.
- No caffeine after 2 pm. Phone out of the bedroom. Fixed meal times. Sunday meal prep with high-protein food.
- If energy drops, cut Sunday's project block before cutting sleep. Take a lighter day every 2 weeks if needed.

## 11. Milestone checkpoints
- Jan 11: ~50 problems, recursion to linked lists done, design doc written.
- Feb 8: ~95 problems, trees and heaps done, skeleton running in Docker.
- Mar 1: ~140 problems, graphs underway, pipeline deployed on K8s on AWS.
- Mar 22: DP underway, chaos tests done, 10 designs written.
- Jan 11: eligibility checked and internal Staff roles shortlisted.
- Feb 8: spoken to 1 to 2 hiring managers or Staff engineers.
- Late Feb / March: apply to the internal Staff role.
- Mar 24 onward: mocks begin.
- April: apply.
