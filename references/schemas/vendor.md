# Vendor Schema

This is the data the coordinator keeps about a maintenance vendor. Vendors are seeded at onboarding and grow richer over time as completed work orders feed back performance. This is an ideal data model, not an enforced one. To dispatch at all the coordinator needs only a name, one contact method, and a trade; the rest is what lets it pick the right vendor, route an emergency, and respect owner preferences.

Fields are grouped by what they answer: who is this vendor, what do they do, when can they work, who refuses them, and how have they performed.

---

## Identity and contact

| Field | Type | Notes |
|---|---|---|
| `id` | string | Stable unique identifier. A code from the PM software, or the vendor name when nothing else exists. |
| `name` | string | The vendor's business or personal name. |
| `phone` | string | Primary phone. |
| `email` | string | Email, when they use one. |
| `contact_method` | enum | How the vendor wants dispatch requests: phone, text, email, app. Sending an email to a vendor who only reads texts is how a dispatch quietly stalls. |

---

## Trade and capability

| Field | Type | Notes |
|---|---|---|
| `trades` | list | The trades this vendor covers: handyman, plumber, electrician, HVAC, locksmith, pest control, mold remediation, glass, garage door, roofing, wildlife removal, dryer-vent cleaning, appliance repair, landscaping. A handyman who also does light plumbing carries both. |
| `specialties` | text | What this vendor is specifically known for: water-heater installs, older-building plumbing, commercial HVAC. Sharpens the match beyond the trade label. |
| `limitations` | text | What they will not touch despite the trade: a plumber who does not run sewer lines, an electrician who will not open a panel over 200A. Keeps the coordinator from dispatching into a known dead end. |

---

## Availability

| Field | Type | Notes |
|---|---|---|
| `coverage` | list | Which properties this vendor serves: all, or a specific set. |
| `emergency_available` | boolean | True when the vendor takes after-hours and emergency calls. This is the field the coordinator reads first when an emergency lands outside business hours. |
| `typical_response_time` | text | How fast they usually answer a dispatch. Informational, not a guarantee. |

---

## Owner restrictions

| Field | Type | Notes |
|---|---|---|
| `required_by_owners` | list | Owners or properties where this vendor is the required pick. |
| `refused_by_owner` | boolean | True when an owner has barred this vendor from their properties (cross-reference the owner's `refused_vendors`). When set for the property in play, the coordinator does not dispatch this vendor, full stop, and picks another or escalates. |

---

## Performance (when tracked)

These fill in over time from closed work orders and are optional. They tilt the choice between two otherwise-equal vendors; they do not gate a dispatch on their own.

| Field | Type | Notes |
|---|---|---|
| `jobs_completed` | integer | Total work orders completed. The denominator that makes the rates below mean something. |
| `on_time` | number | Share of jobs where the vendor arrived inside the scheduled window. |
| `first_visit_fix` | number | Share of jobs resolved on the first visit. The single best signal of whether a dispatch will actually close. |
| `satisfaction` | number | Average tenant satisfaction, when collected. |
| `accepts_nte` | boolean | True when the vendor works inside an NTE; false when they require a full quote before starting. Most accept; a few do not, and that changes how the coordinator frames the dispatch. |
| `notes` | text | Free-text performance read: great with tenants but runs late, fast but pricey, does not clean up after the work. |

---

## Dispatch outcomes that are not a vendor record

Not every triage ends at a vendor in this roster. Three outcomes are decisions, not configurable records, and the coordinator should name them as such rather than forcing a trade:

- **N/A, no vendor needed.** The item is tenant-responsible, administrative, or resolved in triage. There is nothing to dispatch.
- **Unknown, escalate to source.** A vendor is needed but no trade above fits. The coordinator escalates to a human to source one rather than guessing a specialist.
- **Multiple, multi-trade.** The work order needs two or more different trades. The coordinator escalates so a human coordinates the several vendors rather than dispatching one and hoping it covers the rest.

---

## Required vs nice-to-have

The hard minimum to dispatch is `name`, one contact method, and at least one trade. Availability, owner restrictions, and the performance block all sharpen the pick (the right vendor, an emergency-capable one after hours, one no owner has refused), but the coordinator can dispatch on name, phone, and trade alone.
