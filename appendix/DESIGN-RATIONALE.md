# CloudGuard — Alert Triage Workflow: design rationale

8 Dec 2026 · Rahul Katara

CloudGuard takes a cloud security engineer from a new alert to a verified, documented resolution in three screens. This is option 2 of the AccuKnox Product Management Trainee assignment. The one-page write-up is in [3-WRITEUP.md](../3-WRITEUP.md) and the development plan is in [4-BONUS-DEV-ACTION-ITEMS.md](../4-BONUS-DEV-ACTION-ITEMS.md).

## 1. Problem statement

Cloud security engineers spend most of the time on an alert gathering context, not deciding. Each alert arrives as a rule name and a resource. The engineer then opens the cloud console, CloudTrail, IAM and a ticketing tool to rebuild what happened.

Volume buries the alerts that matter. In Orca Security's 2022 survey of 800+ IT professionals, 59% received over 500 cloud security alerts a day, and 55% said their team had missed critical alerts ([Help Net Security](https://www.helpnetsecurity.com/2022/03/18/cloud-security-alert-fatigue/)).

The decision itself often rests on thin evidence. A login from an unfamiliar IP is suspicious but is not proof of compromise. Engineers either over-react with disruptive production changes or under-react and miss a real attack, and the reasoning is rarely recorded.

CloudGuard sets out to do three things:

- put each alert's evidence, owner and status in one place
- separate what was observed from what is inferred
- make remediation approved, confirmed, verified and auditable

**How might we** help a cloud security engineer decide quickly and correctly whether an alert is a real incident, and resolve it safely, without leaving CloudGuard?

## 2. User persona

**Priya Nair, Cloud Security Engineer / SOC Analyst (fictional)**

- **Profile:** 4 years in security at a fintech SaaS company running production on AWS, with Azure and GCP for some teams. She monitors cloud infrastructure, investigates alerts and takes a weekly on-call shift.
- **Knows:** cloud security concepts, authentication logs, IAM, incident response and threat detection. She does not own most workloads, so fixes often need another team.
- **Goals:** spot critical threats quickly; understand why an alert fired; investigate the affected resources; review the evidence; choose the right corrective action; resolve efficiently; keep an investigation and audit record.
- **Pain points:** alert overload; monitoring split across several cloud tools; too much manual investigation; little context on why an alert fired; unclear remediation steps; poor visibility of who owns an incident and where it stands.

### Jobs to be done

1. When a critical alert fires, I want to see why it fired and what evidence supports it, so I can decide in minutes whether it is real.
2. When the evidence is incomplete, I want to know exactly what is missing and who can confirm it, so I don't act on a guess.
3. When I act on production, I want to see the impact and get the right approval first, so I don't cause an outage.
4. When I close an alert, I want the record written as I work, so audits and handovers don't cost me an evening.

## 3. Assumptions, constraints, objectives and scope

**Assumptions**

- CloudGuard already ingests AWS CloudTrail, Azure Activity Log and Google Cloud Audit Logs, plus each provider's native findings.
- Identities map to a human owner through the identity provider or resource tags.
- Remediation runs through a CloudGuard role with narrowly scoped write permissions in each account.
- The team is small, with no 24×7 SOC, so one engineer usually owns an alert from start to finish.

**Constraints**

- Every production change needs approval from a security lead.
- Provider logs arrive minutes after the event, so the screens show how current their data is.
- AI output must cite its evidence and can never take an action by itself.
- Log data can contain personal data, so access is role-based and every view of raw logs is recorded.

**Product objectives**

- Shorten the time to acknowledge and investigate critical alerts.
- Raise triage accuracy, so fewer real incidents are closed as false positives and fewer false alarms reach production changes.
- Make every remediation approved, confirmed and verified, with no unapproved production changes.
- Close every alert with a complete audit trail.

**Scope (MVP)**

- Three screens: Alerts Overview, Alert Investigation, and Remediation and Resolution.
- Alerts from AWS, Azure and Google Cloud.
- A read-only AI investigation assistant.
- Approval, confirmation and execution feedback for remediation actions, and an audit trail.

**Non-goals**

- Remediation that runs without a human decision.
- Replacing a SIEM or building a log search engine.
- A SOAR playbook builder.
- Endpoint and email alerts, and mobile layouts (desktop first).

## 4. User journey

![User journey: six stages across three screens, with the owner check, the Security Lead approval and the retry loop](diagrams/user-journey.png)

The scenario runs top to bottom. Priya decides at the owner check, the Security Lead approves the disruptive steps, and a failed reset loops back for a retry before the alert closes 48 minutes after detection.

## 5. Information architecture

![Information architecture: app shell, five navigation sections, and the three screens under Alerts](diagrams/information-architecture.png)

Everything in the MVP sits under Alerts. The other four sections stay in the navigation so the product reads as a whole, and are designed later.

## 6. Wireframes and prototype

The wireframes are an editable Figma file built on a small design system: three screens, eight more state frames, numbered annotations beside every screen and a clickable prototype. All names, IDs and data in it are fictional.

- **Figma file:** [CloudGuard — Alert Triage Workflow](https://www.figma.com/design/cMkVV4W1PpPjQEPJuVQjHn/CloudGuard-%E2%80%94-Alert-Triage-Workflow?node-id=23-1031) (opens at “00 – Start here”)
- **Prototype:** [start at 01 · Alerts Overview](https://www.figma.com/proto/cMkVV4W1PpPjQEPJuVQjHn/CloudGuard-%E2%80%94-Alert-Triage-Workflow?node-id=2-39&starting-point-node-id=2%3A39&scaling=scale-down) (flow “CloudGuard triage flow”)

| Figma section | What it holds |
| --- | --- |
| 00 – Start here | The three submitted screens with links, how to click through, and what is optional |
| 01 – Design System | 41 colour variables, 11 text styles, 2 elevation styles, 25 icons and 14 components with their states |
| 02 – Alerts Overview | Screen 01, plus loading (01a), no-results (01b) and error (01c) frames |
| 03 – Alert Investigation | Screen 02 |
| 04 – Remediation and Resolution | Screen 03 in six states: plan, confirm, executing, verified, failed and resolved (03 to 03f) |
| 05 – Prototype and Annotations | Flow map, states index and a reading guide |

![Design system: colour tokens, type scale, spacing, contrast notes and components with their states](wireframes/00-design-system.png)

**Prototype path:** 01 → click CG-2026-00421 → 02 → Initiate remediation → 03 → Revoke sessions… → 03b → Revoke sessions → 03c → automatic → 03d → Reset credentials… → 03e → Retry → 03f → Back to alerts → 01. The sidebar and breadcrumbs also lead back.

![Prototype flow map from 01 through 03f and back to 01](wireframes/05-prototype-flow.png)

### Screen 01 · Security Alerts Overview

![Screen 01, Security Alerts Overview, with annotation markers 1 to 9](../wireframes/01-alerts-overview.png)

*Job: pick the next alert and see who owns it. Markers 1–9 match the notes.*

1. **Global search** finds any alert by ID, resource, IP or identity.
2. **Navigation:** five sections; Alerts stays active on every screen, with breadcrumbs on drill-down.
3. **Data freshness:** each source’s delay is shown, so nobody mistakes minutes-old logs for real time.
4. **KPI cards:** four counts and no decorative charts; each card applies its filter.
5. **Filters** combine with AND and are kept in the URL for shift handoffs.
6. **Order and severity:** open Critical alerts are pinned to the top, then everything else is newest first; severity is a word plus colour.
7. **Detection time:** absolute IST time plus age.
8. **Ownership:** every row shows an owner or a visible “Unassigned”.
9. **Open the alert:** the whole row is clickable; “View details” is the keyboard path.

*States: 01a loading, 01b no results for the filters, 01c alert service error with retry.*

![01a: table loading with skeleton rows](wireframes/01a-loading.png)

![01b: no alerts match the filters, with Clear filters](wireframes/01b-no-results.png)

![01c: alert service error with Retry and an error reference](wireframes/01c-error.png)

### Screen 02 · Alert Investigation

![Screen 02, Alert Investigation, with annotation markers 1 to 9](../wireframes/02-alert-investigation.png)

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

### Screen 03 · Remediation and Resolution

![Screen 03, remediation plan, with annotation markers 1 to 4](../wireframes/03-remediation-plan.png)

*Job: contain the threat safely, prove it worked and close with a record anyone can audit. Six frames show the states.*

1. **Context and closing actions:** Resolve stays disabled until every step is done; Escalate and Mark false positive stay available.
2. **Remediation plan:** six runbook steps in order, each with status, actor and time.
3. **Disruptive steps** are tagged with a word and an icon and need approval.
4. **Approval record:** requester, approver, scope and expiry under a two-person rule.
5. **Confirmation (03b):** action, impact and authorization, then the engineer types the identity name.
6. **Execution feedback (03c):** sub-steps report as they finish; the engineer can leave the page.
7. **Verification (03d):** success is shown only after a request with the old session is rejected.
8. **Failure handling (03e):** says nothing changed and the account is still contained, then offers retry, manual completion or copying the error.
9. **Resolution (03f):** outcome, time to resolve (48 min) and follow-ups.
10. **Audit trail:** every action with actor and time, exportable.

*State frames 03b to 03f, in prototype order.*

![03b: confirm revoke dialog with impact, authorization and typed confirmation](wireframes/03b-confirm-revoke.png)

![03c: revoking sessions, sub-steps reporting live](wireframes/03c-executing.png)

![03d: sessions revoked and verified](wireframes/03d-sessions-revoked.png)

![03e: credential reset failed, nothing changed, three ways forward](wireframes/03e-reset-failed.png)

![03f: resolved, with resolution, follow-ups and audit trail](wireframes/03f-resolved.png)

## 7. Quality and accessibility evaluation

All text meets WCAG 2.1 AA contrast and no state relies on colour alone. Keyboard, screen-reader and usability behaviour is specified but not yet tested with users.

| Area | How the design handles it | Where | Still open |
| --- | --- | --- | --- |
| Visual hierarchy | One primary button per screen; severity, owner and status sit where the eye lands first | 01, 02, 03 | Test whether eight table columns scan well at 500+ alerts a day |
| Contrast | Body text 14.1:1, secondary 7.6:1, muted 4.8:1. Badge labels use darker shades (4.8–5.9:1), because the raw high, medium and low colours reach only 3.2–3.6:1 on white | Design system | Dark theme not designed |
| Colour independence | Severity, status and step state always carry a word or an icon | All screens | None |
| Keyboard and focus | 3 px focus ring on every control; “View details” is the focusable row action; the dialog holds focus and Esc cancels | Components, 03b | Tab order still to be written per screen |
| Screen readers | Badges expose their text; toasts announce politely; decorative icons are hidden | Components | Needs a test with NVDA or VoiceOver |
| Error prevention | Approval before disruptive steps, typed confirmation, Resolve disabled until every step is done, approval expiry | 03, 03b | Approver availability at night |
| Error recovery | Each failure says what happened, what did not change and what to do next | 01c, 03e | None |
| Feedback | Skeleton loading, live sub-steps, toasts, and success only after verification | 01a, 03c, 03d | None |
| Data freshness | Per-source delay in the header; last successful update shown on error | 01, 01c | Agree delay thresholds with the SOC |
| AI trust | Read-only; Observation, Interpretation and Missing info labels; confidence with a reason; feedback buttons | 02 | Track how often analysts override it |
| Privacy | Role-based access to raw logs; every view of raw logs is recorded; screens show only the identity and IP needed | 02 | Retention period for evidence |
| Time | IST with relative age on screen; ISO timestamps in exports | 01, 03f | Teams across time zones |

The frames are desktop first at 1440 × 1024; smaller widths and mobile are out of scope.

## 8. Senior design review

Reviewed as a senior designer would: the flow holds up, three defects were fixed during the build, and four weaknesses remain for the next iteration.

**Fixed during the build**

| Defect found | Fix in the Figma file |
| --- | --- |
| High, medium and low badge text failed WCAG contrast (3.2–3.6:1 on white) | Darker label shades (4.8–5.9:1); the raw colours are kept for dots, borders and icons only |
| An early draft promised real-time alerts, but CloudTrail delivers events in about 5 min and Azure Activity Log in 3–20 min | Each source’s delay is shown in the header; the target is under 1 min of CloudGuard processing after the provider delivers an event |
| The AI panel overflowed the 1024 px screen and hid its disclaimer | Copy tightened so the whole panel, disclaimer included, fits |

**Trade-offs a reviewer would challenge**

- **Success only after verification** adds a few seconds before the engineer sees a result, but never reports a fix that did not work.
- **Typed confirmation** adds friction at 2 a.m., so it applies only to disruptive steps.
- **A rule-based risk score** is easy to explain and challenge, but it adapts more slowly than a learned model.
- **A read-only AI assistant** automates less, but it cannot change production by mistake.

**Weaknesses to fix next**

- The queue does not group duplicate alerts. At 500+ alerts a day it needs grouping and bulk actions.
- Approval depends on one Security Lead being reachable. Add an approver rota, or a break-glass path reviewed afterwards.
- Owner confirmation over Slack can be spoofed if Slack is compromised. For admin identities, confirm on a second channel.
- No usability test yet. Run five sessions with SOC analysts and time the decision on Screen 02.
