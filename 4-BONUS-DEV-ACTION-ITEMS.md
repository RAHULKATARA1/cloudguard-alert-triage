# 4 · Bonus: development action items

8 Dec 2026 · Rahul Katara · [PDF version](appendix/pdf/cloudguard-dev-action-items.pdf)

28 tasks in seven areas take the three screens to a working MVP. P0 is required for the MVP and P1 ships if time allows. Each task lists its dependencies, the outcome it buys and how we know it is done.

## Build order

1. **Foundations:** DATA-1, SEC-1, SEC-4, FE-1.
2. **Queue:** CI-1, BE-5, BE-1, FE-2.
3. **Investigation:** BE-2, AI-1, AI-2, FE-3.
4. **Remediation:** CI-3, SEC-2, SEC-3, BE-3, FE-4.
5. **Launch readiness:** QA-1 to QA-4, then the P1 items: BE-4, FE-5, CI-2, CI-4, DATA-2, DATA-3, AI-3.

## Frontend

| ID | Task | Priority | Depends on | Expected outcome | Acceptance criteria |
| --- | --- | --- | --- | --- | --- |
| FE-1 | **App shell and design tokens.** Sidebar, header with global search, notifications and profile, and breadcrumbs, using the Figma colour, type and spacing variables as CSS tokens. | P0 | None | Every screen shares one shell and one token set. | Tokens generated from the Figma variables; all text pairs pass WCAG AA 4.5:1; a visible focus ring on every control. |
| FE-2 | **Alerts Overview (Screen 01).** KPI cards that apply filters, filters and search kept in the URL, a table with open Critical alerts pinned above the rest, owner and status, pagination, loading, empty and error states. | P0 | BE-1 | An engineer picks the next alert without hunting. | Open Critical alerts stay pinned on top, then newest first; filters survive reload and sharing; 50 rows render in under 1 s (p95). |
| FE-3 | **Alert Investigation (Screen 02).** Summary and actions, key facts, risk factors, evidence, merged timeline and the AI panel with its labels. | P0 | BE-2, AI-1 | All context for one alert on one screen. | Risk factors add up to the score shown; every AI statement carries a label; timeline is in time order with a source per line. |
| FE-4 | **Remediation and Resolution (Screen 03).** Runbook steps, approval card, confirm dialog with typed identity name, live progress, verification result, failure state, resolution and audit trail. | P0 | BE-3, SEC-2 | Disruptive actions are safe and visible. | Confirm stays disabled until the typed name matches; success never shows before verification; Resolve stays disabled until required steps are done. |
| FE-5 | **Live updates and notifications.** Push new Critical and High alerts and action results over server-sent events; toasts in a polite live region. | P1 | BE-4 | Results appear without a page refresh. | Updates arrive within 5 s of the backend event (p95); toasts are announced by screen readers. |

## Backend

| ID | Task | Priority | Depends on | Expected outcome | Acceptance criteria |
| --- | --- | --- | --- | --- | --- |
| BE-1 | **Alerts API.** List, filter, sort and paginate alerts; KPI counts; assignment and status changes. | P0 | DATA-1 | A fast queue for Screen 01. | p95 under 300 ms with 10,000 open alerts; filters combine with AND; every change writes an audit event. |
| BE-2 | **Investigation API.** Alert detail, evidence events, merged timeline, risk factor breakdown and notes. | P0 | CI-1, DATA-1 | Screen 02 loads from a few predictable calls. | Each evidence item links to its raw event ID; the score equals the sum of stored factor points. |
| BE-3 | **Remediation service.** Runbook definitions, step execution on a job queue, permission pre-checks, a verification call per action, safe retries. | P0 | SEC-2, CI-3 | Actions are safe to retry and never half-applied. | Pre-check runs before any change; an idempotency key stops a step running twice; a failed step reports whether anything changed. |
| BE-4 | **Events and on-call routing.** Events for alert and action changes; routing of new alerts to the on-call engineer through Slack and email. | P1 | BE-1 | The right person hears about a critical alert. | A new Critical alert reaches the on-call engineer within 1 min of creation. |
| BE-5 | **Rule-based scoring engine.** Versioned rules with weighted factors; returns the score and the factors that produced it. | P0 | DATA-1 | Every score can be explained and challenged. | Same inputs give the same score; the response lists each factor, its points and the rule version. |

## Cloud integrations

| ID | Task | Priority | Depends on | Expected outcome | Acceptance criteria |
| --- | --- | --- | --- | --- | --- |
| CI-1 | **AWS ingestion.** CloudTrail management events (via EventBridge or S3), Security Hub findings and IAM metadata such as policies and MFA devices. | P0 | DATA-1 | AWS alerts arrive with their context. | Events are normalised within 1 min of delivery; each source reports its current delay. |
| CI-2 | **Azure and Google Cloud ingestion.** Azure Activity Log and Entra ID sign-in logs, Google Cloud Audit Logs, plus Defender for Cloud and Security Command Center findings. | P1 | CI-1 | One queue for all three clouds. | Same normalised schema as AWS; per-source delay shown in the header. |
| CI-3 | **AWS remediation role.** Cross-account role limited to the runbook actions: revoke sessions, reset the login profile, rotate access keys and attach the MFA policy; deployed with StackSets. | P0 | SEC-1 | Remediation runs with least privilege. | The role can perform only the listed actions; every change is tagged with the alert ID; tested in a sandbox account. |
| CI-4 | **Identity owner mapping.** Map identities to owners through the identity provider or resource tags, with a contact channel for confirmation. | P1 | CI-1 | Owner confirmation takes minutes, not hours. | At least 90% of production identities resolve to an owner; unmapped identities are flagged. |

## Security

| ID | Task | Priority | Depends on | Expected outcome | Acceptance criteria |
| --- | --- | --- | --- | --- | --- |
| SEC-1 | **Authentication and roles.** SSO over SAML or OIDC with MFA; roles Viewer, Engineer, Security Lead and Admin. | P0 | None | Only the right people can act. | Every API checks the role; role changes are audited; no shared accounts. |
| SEC-2 | **Approvals (two-person rule).** Approval records scoped to alert, steps and target, expiring after 1 hour; a break-glass path with mandatory review comes later. | P0 | SEC-1, DATA-1 | No unapproved production change. | Disruptive endpoints reject requests without a valid approval from another person; expired approvals are refused. |
| SEC-3 | **Audit log.** Append-only, hash-chained audit events with CSV and JSON export; logs kept for at least 180 days, as CERT-In requires. | P0 | DATA-1 | Every action can be traced. | State changes, raw-log views, approvals and actions record actor, time, before and after; the export matches the screen. |
| SEC-4 | **API and secrets hardening.** TLS everywhere, signed short-lived tokens, rate limits, input validation, secrets in a vault, short-lived cloud credentials. | P0 | None | The platform itself is hard to attack. | OWASP ASVS level 2 checks pass; no long-lived keys in code or configuration. |

## AI

| ID | Task | Priority | Depends on | Expected outcome | Acceptance criteria |
| --- | --- | --- | --- | --- | --- |
| AI-1 | **Evidence-grounded summary.** Summary built only from the alert's evidence events; each statement cites event IDs and carries an Observation, Interpretation or Missing info label, with a confidence and its reason. | P0 | BE-2 | Engineers understand an alert faster. | Statements without a citation are dropped; no threat-intelligence claim unless a connected source returned data. |
| AI-2 | **AI guardrails.** Read-only tools only; log fields treated as data, never as instructions; personal data redacted where it is not needed. | P0 | AI-1, SEC-4 | AI can never change production. | The AI service holds no remediation credentials; prompt-injection test cases pass. |
| AI-3 | **Feedback and evaluation.** Useful or not useful feedback, override tracking and an offline set of 50 labelled alerts. | P1 | AI-1 | AI quality is measured, not assumed. | Weekly report of accuracy and unsupported claims; the feature can be switched off per workspace. |

## Data

| ID | Task | Priority | Depends on | Expected outcome | Acceptance criteria |
| --- | --- | --- | --- | --- | --- |
| DATA-1 | **Schema and alert lifecycle.** Tables listed in the data model below; the status state machine is enforced in the service. | P0 | None | One source of truth for every alert. | Invalid transitions are rejected, for example Resolved before required steps are verified; migrations are versioned. |
| DATA-2 | **Retention, privacy and isolation.** Retention per data type, logging of raw-log access, and workspace isolation. | P1 | DATA-1, SEC-3 | Storage meets policy. | Data is deleted when its retention ends; one workspace cannot query another (tested). |
| DATA-3 | **Metrics pipeline.** MTTA, MTTR, investigation time, triage accuracy, remediation success, false-positive handling and task completion, computed from audit events. | P1 | DATA-1, BE-4 | A 4-week baseline before targets are set. | Each metric can be recomputed from audit events alone. |

## Testing

| ID | Task | Priority | Depends on | Expected outcome | Acceptance criteria |
| --- | --- | --- | --- | --- | --- |
| QA-1 | **Unit and contract tests.** Scoring engine, state machine, approval checks and API contracts. | P0 | BE-1 to BE-5 | Regressions are caught before release. | At least 80% line coverage on scoring, lifecycle and approval modules; contract tests run on every merge. |
| QA-2 | **End-to-end scenario in sandbox accounts.** Replay the CG-2026-00421 scenario in AWS, Azure and Google Cloud test accounts, including the AccessDenied failure. | P0 | CI-1, CI-3, BE-3 | Real actions behave as designed. | Nightly run: revoke is verified; the failed reset changes nothing; the retry succeeds. |
| QA-3 | **Accessibility and usability.** Automated axe checks, a keyboard-only and screen-reader pass, and five moderated sessions with SOC analysts. | P1 | FE-1 to FE-4 | Usable under pressure. | No serious axe issues; four of five participants triage the scenario without help. |
| QA-4 | **Security testing.** Threat model, static and dynamic scans, and a penetration test focused on approval bypass and AI prompt injection. | P0 | SEC-1 to SEC-4, AI-2 | Safe to ship. | No high-severity finding open at release. |

## Data model

| Entity | Key fields | Notes |
| --- | --- | --- |
| alert | id, title, severity, risk_score, rule_id, rule_version, cloud, account_id, resource_ref, detected_at, status, assignee_id, verdict, resolved_at | status: New, Investigating, Escalated, Resolved, False positive |
| evidence_event | id, alert_id, source, raw_event_id, event_time, actor, action, source_ip, result | Points to the raw log record; never edited |
| risk_factor | alert_id, factor_key, points, explanation, rule_version | Points add up to risk_score |
| assignment | alert_id, assignee_id, assigned_by, assigned_at, reason | reason: on-call routing or manual |
| note | id, alert_id, author_id, body, created_at | Shown in the timeline |
| remediation_run | id, alert_id, runbook_id, started_by, status, started_at, finished_at | One per remediation attempt |
| remediation_step | id, run_id, step_key, status, approval_id, idempotency_key, verification_result, error_code, changed | changed says whether anything was modified |
| approval | id, alert_id, steps, target, requested_by, approved_by, approved_at, expires_at, status | approved_by must differ from the executor |
| audit_event | id, alert_id, actor_id, action, before, after, at, prev_hash, hash | Append-only, hash-chained |
| identity_owner | identity_ref, owner_id, source, last_confirmed_at | source: identity provider or tag |

## Alert lifecycle

![Alert lifecycle](appendix/diagrams/alert-lifecycle.png)

Remediation runs inside Investigating. Each step moves from awaiting approval to approved, running, then verified or failed, and a failed step can be retried. Resolved requires every required step to be verified.
