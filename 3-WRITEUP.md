# 3 · One-page write-up: features, prioritization and success metrics

8 Dec 2026 · Rahul Katara · [PDF version (one A4 page)](3-WRITEUP-1-PAGE.pdf)

**Problem statement.** Engineers spend most of an alert rebuilding context across consoles and logs; 59% of teams get 500+ cloud alerts a day and 55% have missed critical ones (Orca Security, 2022). Decisions rest on thin evidence and go unrecorded.

**Proposed solution.** Three screens take one engineer from alert to verified resolution: *Alerts Overview* (next alert, owner), *Alert Investigation* (evidence, explained risk, read-only AI) and *Remediation & Resolution* (approved, verified steps, audit trail).

**Proposed features and prioritization.** Scored High, Medium or Low (Risk ↓ = risk reduction). MVP is the shortest safe path to closing a critical alert; Next is what scale and night shifts need; Later waits for trust data from the MVP.

| Feature | Impact | Risk ↓ | Frequency | Urgency | Effort | Depends on | Phase |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Sorted queue, owner, filters | H | M | H | H | L | Ingestion | MVP |
| Evidence, timeline, risk score | H | H | H | H | M | Connectors | MVP |
| Approved remediation | H | H | M | H | H | RBAC, role | MVP |
| Audit trail and export | M | H | H | M | L | Event store | MVP |
| Read-only AI assistant | M | M | H | M | M | Evidence API | MVP |
| Grouping, bulk actions | H | M | H | M | H | Correlation | Next |
| Approver rota, break-glass | M | H | L | M | M | On-call tool | Next |
| Low-risk auto-remediation | M | M | M | L | H | MVP data | Later |

**Design decisions and trade-offs.** A queue, not a dashboard: four counts, no decorative charts. A rule-based score anyone can challenge, though it adapts slower than a model. Read-only AI that labels observation, interpretation and gaps. Approval and typed confirmation only for disruptive steps; success only after verification.

**Success metrics** (record a 4-week baseline, then set targets). **MTTA:** median time from created to acknowledged. **MTTR:** created to resolved. **Investigation time:** alert opened to decision. **Triage accuracy:** verdicts not reversed within 30 days. **Remediation success rate:** actions verified on the first try. **False positive handling:** share closed with a reason, and the rule fixes that follow. **User task completion rate:** alerts closed without leaving CloudGuard.

**Expected outcomes.** Faster, better-evidenced decisions; no unapproved production changes; an audit trail on every closed alert; and evidence of where AI can safely do more.
