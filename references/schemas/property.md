# Property Schema

This is the data the coordinator keeps about a managed property. Properties are seeded at onboarding and added on the fly when a work order arrives for a unit the system has not seen. This is an ideal data model, not an enforced one. The coordinator can run on an address and a state alone; everything else cuts back-and-forth with tenants and vendors and helps a vendor get in the door without a phone call.

Fields are grouped by what they answer: which property is this, what law governs it, how does a vendor get in, who owns it, and what should everyone know going in.

---

## Identity

| Field | Type | Notes |
|---|---|---|
| `id` | string | Stable unique identifier. A code from the PM software, or the street address when nothing else exists. |
| `address` | text | Full street address. |
| `unit_count` | integer | Number of units. One for a single-family home. Tells the coordinator whether an issue (a roof, a sewer main, a shared wall) might reach more than one tenant. |
| `property_type` | enum | Single-family, duplex, triplex, fourplex, apartment, condo, townhouse. Some issues behave differently in a multi-unit building. |
| `units` | list | The unit identifiers at this property, when it is multi-unit. Links tenants to the right unit and helps spot a building-wide pattern (three units reporting the same leak is one problem, not three). |

---

## Jurisdiction

| Field | Type | Notes |
|---|---|---|
| `jurisdiction_state` | string | Two-letter state code. This is what drives the habitability-law lookup, so it is the one piece of location data the coordinator genuinely needs. |
| `jurisdiction_city` | string | Set only when the city carries ordinances stricter than the state. Filled at onboarding or when the coordinator discovers a local override. |
| `local_ordinance_notes` | text | Free text for anything jurisdiction-specific here: a stricter cooling requirement, a local mold-disclosure rule, a shorter habitability window. Reference, not legal advice. |

---

## Access

| Field | Type | Notes |
|---|---|---|
| `access_codes` | text | Lockbox, gate, or building codes a vendor needs to get in. Treat as sensitive; share with a dispatched vendor only, never in a tenant-facing message. |
| `access_instructions` | text | How to actually get in and to the unit: a security desk to check in with, a side entrance, call-the-tenant-first, where a spare key sits. Saves the vendor a wasted trip. |
| `parking_notes` | text | Where a vendor should park, which matters most where parking is restricted, permitted, or scarce. |

---

## Owner

| Field | Type | Notes |
|---|---|---|
| `owner_id` | string | Links to the owner record (see `owner.md`) for approvals, NTE overrides, and the owner's preferred and refused vendors. Property-level owner data and the standalone owner record should agree; when they do not, prefer the PM software and flag it. |

---

## Notes

| Field | Type | Notes |
|---|---|---|
| `notes` | text | Anything else worth knowing. A known issue (old galvanized pipes in unit 3, expect plumbing calls). A recurring problem (the east side of Building B has a history of roof leaks). A quirk (the tenant in 2A works nights, nothing scheduled before noon). |

---

## Required vs nice-to-have

The hard minimum is a way to name the property (an address or id) and the `jurisdiction_state` that drives the habitability lookup. Everything else is helpful but optional. If access details are not on file, the coordinator asks the tenant at dispatch time. If owner data is missing, approvals route to the PM. The point of the rest is to dispatch a vendor who can get in and do the work without three follow-up calls.
