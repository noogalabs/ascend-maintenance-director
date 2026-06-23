# Owner Schema

This is the data the coordinator keeps about a property owner. In most setups the owner record lives in the PM software, and the coordinator only reaches for it when an approval decision comes up: a spend over the NTE, a replacement, a scope change. When there is no owner record at all, that is fine; the coordinator escalates the approval to the property manager, who handles owner contact. This is an ideal data model, not an enforced one.

Fields are grouped by what they are used for: identifying the owner, reaching them for an approval, and shaping how the coordinator dispatches at their properties.

---

## Identity and contact

| Field | Type | Notes |
|---|---|---|
| `id` | string | Stable unique identifier, usually carried over from the PM software. The owner's name if nothing else exists. |
| `name` | string | The owner's full name or entity name. |
| `phone` | string | Primary phone. |
| `email` | string | Primary email. |
| `preferred_contact` | enum | How they want to be reached for an approval request: phone, text, or email. This matters when a habitability clock is running and a fast yes is what stands between the tenant and a livable unit. |

---

## Approval behavior

| Field | Type | Notes |
|---|---|---|
| `nte_override` | number | A not-to-exceed limit that differs from the company default. When set, it replaces the global NTE for this owner's properties. |
| `pre_approved_categories` | list | Repair categories this owner has blanket-approved (for example, all plumbing under NTE, or smoke-detector replacement). The coordinator dispatches these without asking, which removes a round-trip on routine work. |
| `approval_response_pattern` | text | Informational read on how this owner responds: usually within the hour, or often a day or more and needs a nudge. Tells the coordinator when to wait and when to escalate rather than sit on a stalled approval. |

---

## Vendor preferences

| Field | Type | Notes |
|---|---|---|
| `preferred_vendors` | list | Vendors this owner wants used at their properties. Overrides the default vendor selection. |
| `refused_vendors` | list | Vendors this owner will not allow on their properties. The coordinator never dispatches one of these, even when it is the obvious pick. A refused-vendor hit forces a different choice or an escalation. |

---

## Notes

| Field | Type | Notes |
|---|---|---|
| `notes` | text | Free text for anything that shapes how to work with this owner. Cost-conscious and always wants a repair over a replacement. Reachable on weekdays, dark on weekends. Owns other buildings under a different manager and sometimes mixes up which PM handles what. |

---

## Required vs nice-to-have

The coordinator runs fine with no owner record at all; in that case approvals go to the PM. When a record does exist, the useful minimum is `name`, one contact method, and the list of properties owned. Everything below that, the NTE override, the pre-approvals, the vendor lists, the response pattern, is what lets the coordinator clear an approval faster and respect the owner's wishes without a human in the loop.

Owner data can live in two places: inside each property's config block, or as a standalone owner record in the PM software. The coordinator checks both. If the two disagree, treat the PM software as the more current source, but flag the discrepancy rather than silently picking one.
