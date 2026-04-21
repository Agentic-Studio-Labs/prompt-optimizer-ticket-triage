# Support Ticket Triage — Task Specification

This is the input document for the ticket-triage optimization. It describes what the system must do, the output schema, decision rules, and edge cases.

## What the system does

Classifies incoming support tickets and produces a structured triage decision so front-line support has routing, urgency, and a starter reply prepared before a human reads the ticket.

## Input

Raw ticket text as written by the customer. Variable length, style, and grammar. Sometimes includes error codes, log snippets, or screenshot descriptions. Occasionally non-English.

## Output schema

```json
{
  "category": "auth | billing | bug | feature_request | outage | account | other",
  "urgency":  "low | medium | high | critical",
  "routing":  "tier1 | tier2 | engineering | oncall | billing_team",
  "reply_draft": "2-3 sentence initial response the agent will adapt"
}
```

## Category definitions

| Category | Includes | Excludes |
|---|---|---|
| `auth` | Login, password reset, 2FA, SSO, session expiration | Billing-gated access (→ `billing`) |
| `billing` | Payment failures, invoices, refunds, plan/seat changes, upgrades, downgrades | Login issues after payment (→ `auth`) |
| `bug` | Single-user product defect, broken behavior, error messages | Mass impact (→ `outage`) |
| `feature_request` | User wants functionality that doesn't exist | Bugs described as "missing feature" |
| `outage` | Explicit mass impact: "all users", "down for everyone", "our whole team" | Single-user bugs |
| `account` | Profile, settings, email changes, data export/deletion, account suspension | Auth problems (→ `auth`) |
| `other` | Spam, unrelated, non-English, too vague to classify | Anything that fits above |

## Urgency definitions

- **critical** — Outage, active data loss, security concern, regulatory/legal risk, "production down".
- **high** — Blocking for this user, core feature unusable, explicit deadline, angry paying customer.
- **medium** — Friction but workaround exists. User can still achieve the goal.
- **low** — Question, feature request, minor cosmetic issue.

## Routing rules

- **oncall** — All `critical` urgency. All `outage` category.
- **billing_team** — `billing` category, unless the root cause is a bug in billing code (then `engineering`).
- **engineering** — `bug` with complex symptoms (error codes, stack traces) or multi-system reach.
- **tier2** — Escalated from tier1 in feel (complex but non-engineering), or high-urgency non-critical that isn't billing.
- **tier1** — Default front line. Handles auth resets, simple billing questions, account admin, feature requests.

## Override rules and edge cases

| Signal | Override |
|---|---|
| Security concern (leaked password, unauthorized access, data breach) | urgency=`critical`, routing=`oncall` |
| "urgent", "ASAP", "right now", "down" keywords | nudge urgency up one tier |
| Payment failure during checkout | urgency=`high`, routing=`billing_team` |
| Feature request | urgency=`low` always |
| Multi-issue ticket | pick highest-urgency issue for category; mention others in `reply_draft` |
| Non-English input | category=`other`, routing=`tier1`, urgency=`medium`, `reply_draft` in English asking for clarification |
| Vague input (fewer than 10 meaningful words) | category=`other`, routing=`tier1`, `reply_draft` asks a clarifying question |
| Emotional or profane tone | urgency unchanged; `reply_draft` acknowledges frustration |

## Reply draft guidance

- 2–3 sentences.
- Tone: professional, empathetic, concrete.
- Include next steps (for example, "I'll escalate this to our engineering team," or "I'm triggering a password reset — check your email in the next few minutes").
- Do NOT promise SLA windows or specific timelines.
- Do NOT include URLs, personalization tokens, or the user's full name (the human agent edits before sending).

## Target distribution (for eval set synthesis)

Rough production mix we want the eval set to reflect:

| Category | Share | | Urgency | Share |
|---|---|---|---|---|
| auth | 25% | | low | 30% |
| billing | 20% | | medium | 45% |
| bug | 15% | | high | 20% |
| account | 15% | | critical | 5% |
| feature_request | 10% | | | |
| outage | 10% | | | |
| other | 5% | | | |
