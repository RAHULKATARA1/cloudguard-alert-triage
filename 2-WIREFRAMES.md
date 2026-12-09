# 2 · Wireframes: three annotated screens

- **Figma file** (opens at “Start here”): [CloudGuard — Alert Triage Workflow](https://www.figma.com/design/cMkVV4W1PpPjQEPJuVQjHn/CloudGuard-%E2%80%94-Alert-Triage-Workflow?node-id=23-1031)
- **Clickable prototype** (starts at Screen 01): [open the prototype](https://www.figma.com/proto/cMkVV4W1PpPjQEPJuVQjHn/CloudGuard-%E2%80%94-Alert-Triage-Workflow?node-id=2-39&starting-point-node-id=2%3A39&scaling=scale-down)
- **Click path:** first alert (CG-2026-00421) → Initiate remediation → Revoke sessions… → Revoke sessions → *(moves on by itself)* → Reset credentials… → Retry → Back to alerts.

## The scenario

All three screens follow one fictional incident, **CG-2026-00421 Suspicious IAM Console Login**: `admin-user` in Production AWS signs in to the console from `203.0.113.45` at 02:13 IST without MFA, after two failed attempts, then runs three read-only IAM calls.

| Time (IST) | What happens | Screen |
| --- | --- | --- |
| 02:16 | Alert created with risk 94 and routed to the on-call engineer, Priya Nair | 01 |
| 02:18 | Priya investigates; the AI assistant separates observation, interpretation and missing information | 02 |
| 02:41 | The owner, Arjun Mehta, confirms the login was not him | 03 |
| 02:44 | The Security Lead approves the disruptive steps (two-person rule) | 03 |
| 02:45 | Sessions revoked, then verified: the old session is rejected | 03b–03d |
| 02:47 | Credential reset fails with AccessDenied; nothing changed, the account stays contained | 03e |
| 03:05 | Retried and resolved as a true positive, 48 minutes after detection | 03f |

People, accounts and IDs are fictional; IP addresses come from documentation ranges (RFC 5737). Pink numbered markers on each screen match the notes under it.

## Screen 01 · Alerts Overview

![Screen 01, Alerts Overview, with annotation markers 1 to 9](wireframes/01-alerts-overview.png)

*Job: pick the next alert and see who owns it.*

1. **Global search** finds any alert by ID, resource, IP or identity.
2. **Navigation:** five sections; Alerts stays active on every screen, with breadcrumbs on drill-down.
3. **Data freshness:** each source’s delay is shown, so nobody mistakes minutes-old logs for real time.
4. **KPI cards:** four counts and no decorative charts; each card applies its filter.
5. **Filters** combine with AND and are kept in the URL for shift handoffs.
6. **Order and severity:** open Critical alerts are pinned to the top, then everything else is newest first; severity is a word plus colour.
7. **Detection time:** absolute IST time plus age.
8. **Ownership:** every row shows an owner or a visible “Unassigned”.
9. **Open the alert:** the whole row is clickable; “View details” is the keyboard path.

## Screen 02 · Alert Investigation

![Screen 02, Alert Investigation, with annotation markers 1 to 9](wireframes/02-alert-investigation.png)

*Job: understand why the alert fired, with facts, interpretation and unknowns kept apart.*

1. **Summary and actions:** severity, status, owner and source; one primary action, Initiate remediation.
2. **Affected resource:** account, IAM identity, source IP, login time and detection source.
3. **Explainable risk:** 94 is the sum of six rule-based factors, each shown with its points.
4. **Evidence:** facts from CloudTrail only; the IP is “unfamiliar”, not “malicious”.
5. **Timeline:** log events and analyst actions in one ordered list, each with its source.
6. **AI assistant:** read-only; every block is labelled Observation, Interpretation or Missing info, with a confidence level and its reason.
7. **Missing information** is stated, so a guess is never taken for a fact.
8. **Human in control:** suggestions never run anything.
9. **Initiate remediation** opens Screen 03 with this alert’s context.

## Screen 03 · Remediation and Resolution

![Screen 03, Remediation and Resolution, with annotation markers 1 to 4](wireframes/03-remediation-plan.png)

*Job: contain the threat safely, prove it worked and close with a record anyone can audit.*

1. **Context and closing actions:** Resolve stays disabled until every step is done; Escalate and Mark false positive stay available.
2. **Remediation plan:** six runbook steps in order, each with status, actor and time.
3. **Disruptive steps** are tagged with a word and an icon and need approval.
4. **Approval record:** requester, approver, scope and expiry under a two-person rule.

Notes 5–10 cover the states this screen moves through; each links to its frame.

5. **Confirmation** ([03b](appendix/wireframes/03b-confirm-revoke.png)): action, impact and authorization, then the engineer types the identity name.
6. **Execution feedback** ([03c](appendix/wireframes/03c-executing.png)): sub-steps report as they finish; the engineer can leave the page.
7. **Verification** ([03d](appendix/wireframes/03d-sessions-revoked.png)): success is shown only after a request with the old session is rejected.
8. **Failure handling** ([03e](appendix/wireframes/03e-reset-failed.png)): says nothing changed and the account is still contained, then offers retry, manual completion or copying the error.
9. **Resolution** ([03f](appendix/wireframes/03f-resolved.png)): outcome, time to resolve (48 min) and follow-ups.
10. **Audit trail** ([03f](appendix/wireframes/03f-resolved.png)): every action with actor and time, exportable.

## Optional: more frames

Eight state frames (Screen 01: loading, no results, error; Screen 03: confirm, executing, verified, failed, resolved), the design system and the prototype flow map are in [appendix/wireframes/](appendix/wireframes/). The reasoning behind the design is in [appendix/DESIGN-RATIONALE.md](appendix/DESIGN-RATIONALE.md).
