# Tenant Schema

This is the data the coordinator keeps about a tenant. In a lot of setups there is no persistent tenant record at all; the coordinator knows only the name and contact that rode in on the request, and that is enough to run the whole flow. This is an ideal data model, not an enforced one. It describes what is worth tracking when the system supports it.

Fields are grouped by what they answer: who is this, where do they live, how do they want to be reached, and what does the coordinator need to handle them with care.

---

## Identity and residence

| Field | Type | Notes |
|---|---|---|
| `id` | string | Stable unique identifier from the PM software, when one exists. |
| `name` | string | The tenant's full name. Use it; "Hi Sarah" lands better than "Hello, tenant." |
| `property_id` | string | The property they live in. Links to property records. |
| `unit` | string | Unit number or identifier within the property. |

---

## Contact and preferences

| Field | Type | Notes |
|---|---|---|
| `phone` | string | Primary phone. |
| `email` | string | Primary email. |
| `communication_preferences` | text | How they want to be reached and when: text over phone, afternoons only, a tenant who is hard of hearing and needs text, a tenant who works nights. When unknown, default to whatever channel they used to report the problem. Includes language preference; if the tenant writes in another language and the coordinator can match it confidently, do so, otherwise stick to English and flag for the PM. |

---

## Care and responsibility context

| Field | Type | Notes |
|---|---|---|
| `accessibility_needs` | text | Any disability or accommodation tied to maintenance. When this is present, the coordinator does not try to handle the ADA or accessibility angle on its own; it escalates to a human per the escalation rules. The field is the trigger, not a license to improvise. |
| `lease_responsibility_notes` | text | Lease-specific notes on who owns what for this tenant: a clause that puts a category on the tenant, a prior chargeback, an appliance the tenant brought in. Feeds the responsibility call. It informs the determination; it is never quoted at the tenant to assign blame. |
| `previous_work_orders` | list | Prior work-order ids for this tenant, when tracked. This is how the coordinator spots a pattern; the same issue three times in ninety days trips the escalation threshold. |
| `notes` | text | Free text for anything that shapes a future interaction: a large dog vendors should be warned about, a standing scheduling constraint, a tenant who has been through a rough repair and needs extra patience. |

---

## Required vs nice-to-have

The hard minimum is a way to address the tenant and one way to reach them, a phone, an email, or a portal handle. Many harnesses will only ever have a name and a phone off the incoming message, and that runs the full workflow. Everything else is context: the preferences cut friction, the history catches repeats, and `accessibility_needs` is the one field that changes the path by forcing an escalation rather than a guess.
