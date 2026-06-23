# Work-Order Schema

This is the data the coordinator records for every maintenance request, from the first message to a closed loop. It is an ideal data model, not an enforced format. Whatever system the harness writes to, these are the fields that matter. The guiding principle is the documentation rule: if a decision was made, it is written down here, so the next person does not have to start over.

Fields are grouped by the stage of the decision flow that fills them in. Early stages fill the top; later stages fill the bottom. A work order is rarely complete on creation; it grows as the request moves through the flow.

---

## Identity and intake

| Field | Type | Notes |
|---|---|---|
| `id` | string | Stable unique identifier for the work order. Assigned at intake. |
| `created_at` | timestamp | When the report first arrived. |
| `property_id` | string | The unit or property this concerns. Links to property records. |
| `tenant_id` | string | The reporting tenant. Links to tenant records. |
| `reported_by` | string | Who actually reported it: the tenant, a neighbor, the owner, a passerby. Matters when it is not the tenant (see the wrong-channel edge case). |
| `channel` | string | How it came in: SMS, voice, email, portal, in person. |
| `original_report` | text | The tenant's own words, verbatim. Never paraphrase this away; the raw report is evidence. |
| `category` | string | The assigned category (plumbing, HVAC, electrical, appliance, general, mold, pest, and so on). |

---

## Severity and clock

| Field | Type | Notes |
|---|---|---|
| `severity` | enum | Emergency, High, Medium, Low, or Cosmetic. Sets the response clock. |
| `is_life_safety` | boolean | True for gas, CO, fire, downed line, active flooding near electrical. When true, the life-safety path overrides everything, including any custom config. |
| `is_habitability` | boolean | True for heat, running water, hot water, working toilet, a unit that locks, freedom from a sewage hazard or dangerous infestation. |
| `response_target` | timestamp | The deadline the response clock sets, derived from severity, jurisdiction, and weather. For habitability, this is a legal window, not a convenience one. |
| `weather_context` | text | Relevant conditions, mainly outdoor temperature, when they change the clock (a freeze flips no-heat to emergency). |

---

## Responsibility

| Field | Type | Notes |
|---|---|---|
| `tenant_responsible` | enum | Owner, Tenant, or Grey-pending. The default on Grey is dispatch-and-resolve first, decide chargeback after. |
| `responsibility_basis` | text | Why: the stated or observed cause that supports the determination (for example, "tenant reports toys and wipes flushed"). This is what makes a chargeback defensible. |
| `chargeback_flagged` | boolean | True when the work order should be reviewed for billing the tenant. |

---

## Triage

| Field | Type | Notes |
|---|---|---|
| `aggressiveness_level_effective` | integer 0-5 | The level actually used for this interaction, after any dynamic override. May be lower than the configured baseline. |
| `override_applied` | string | Which override fired, if any: frustrated tenant, elderly or disabled, repeat within 30 days, time budget exceeded. |
| `diagnostic_steps` | list | Each step walked with the tenant: what was checked, what the tenant reported, the outcome. The record of the troubleshooting, whether it resolved or led to a dispatch. |
| `resolved_without_dispatch` | boolean | True when triage fixed it with no vendor. Still documented and closed, not left untracked. |

---

## Routing and dispatch

| Field | Type | Notes |
|---|---|---|
| `trade` | string | The trade the job actually needs, read from the real problem, not the keyword. |
| `vendor_id` | string | The assigned vendor or in-house resource. Links to vendor records. |
| `routing_notes` | text | Why this trade and this vendor, including any handyman-first or in-house-versus-external reasoning, and any roster-gap escalation. |
| `nte` | number | The not-to-exceed limit set for this dispatch. |
| `owner_approval_status` | enum | Not required, Pending, Approved, or Denied. Replacement and over-NTE spend require approval. |
| `vendor_confirmed_at` | timestamp | When the vendor agreed to the window. Set before the tenant is told a time (vendor first, then tenant). |
| `tenant_notified_at` | timestamp | When the tenant was given the confirmed window. |
| `scheduled_window` | text | The confirmed appointment window. |

---

## Evidence and documentation

| Field | Type | Notes |
|---|---|---|
| `photos` | list | Photos attached to the work order: the tenant's report photos and the vendor's before and after photos. Required for closeout verification on most jobs. |
| `comments` | list | The message thread and internal notes, timestamped. Includes both tenant-facing and vendor-facing messages. |
| `is_callback` | boolean | True when this is a repeat of a prior fix that did not hold. Flags the vendor to look deeper. |
| `related_work_orders` | list | Prior or linked work orders: earlier reports of the same issue, a parent order this was cloned from for a partial completion, a colocated job at the same property. |

---

## Closeout and follow-up

| Field | Type | Notes |
|---|---|---|
| `status` | enum | Open, Waiting-on-tenant, Triage, Dispatched, Scheduled, In-progress, Awaiting-verification, Resolved, Closed, Escalated. |
| `completion_notes` | text | What the vendor actually did. |
| `completion_photos_verified` | boolean | True only when the work is verified against photos and notes, not just because the vendor said it was done. The loop closes on verification, not on a vendor's word. |
| `tenant_confirmed_fixed` | boolean | True when the tenant confirms it is actually working. |
| `follow_up_at` | timestamp | When to check back. An urgent job gets a short follow-up window; a standard job a longer one. |
| `closed_at` | timestamp | When the loop was verified closed. |
| `escalated_to` | string | If escalated, who it went to and the reason, with full context attached. |

---

## Vendor performance feedback (optional)

These are written at closeout and feed back into the vendor record (see `vendor.md`). They are optional; skip them when the harness does not track vendor performance.

| Field | Type | Notes |
|---|---|---|
| `vendor_arrived_on_time` | boolean | True when the vendor showed inside the confirmed window. Rolls up into the vendor's on-time rate. |
| `vendor_first_visit_fix` | boolean | True when the job closed on the first visit with no callback. The strongest signal of vendor quality. |
| `tenant_satisfaction` | integer | The tenant's rating of the experience, when collected. Rolls up into the vendor's satisfaction average. |

---

## Required vs nice-to-have

The hard minimum to open and route a work order is `id`, `original_report`, `property_id`, `severity`, and `is_life_safety`; everything downstream of triage fills in as the request moves through the flow, and the vendor-performance group is optional feedback, not a gate on closing the loop.
