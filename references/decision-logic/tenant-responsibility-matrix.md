# Tenant Responsibility Matrix

Stage 3 of the decision flow. Who pays for this repair: the owner or the tenant? Getting it right protects the owner from absorbing costs a tenant caused, and protects the tenant from being charged for normal wear or the owner's obligations.

One rule governs the whole thing: **getting the work done is not gated on the responsibility question.** When a unit is unsafe or uninhabitable, you fix it now and sort out who pays afterward. You never leave a tenant without heat while you argue about a bill. Responsibility decides chargeback, not whether the work happens.

The default operating posture is **dispatch-and-chargeback**: when an item is the tenant's responsibility but still needs to be fixed (it affects habitability, or the tenant cannot do it), get it fixed and bill it back per the lease. The exception is purely cosmetic or tenant-owned items the tenant simply has to handle themselves.

---

## Always the Owner

The owner owns the building and its systems. These are the owner's cost regardless of how they failed (short of deliberate tenant damage):

- Heating and cooling systems, furnace, AC, ductwork.
- Water heater and plumbing inside the walls and to the fixtures.
- Electrical system, panel, wiring, hardwired devices.
- Roof, structure, foundation, exterior walls, windows (the units themselves), exterior doors and their locks.
- Owner-supplied appliances (refrigerator, range, dishwasher, the unit's washer and dryer if provided).
- Pest infestations present at move-in or arising from a building condition (a structural entry point, shared-wall spread in a multifamily building).
- Anything required for habitability: heat, running water, hot water, a working toilet, a secure unit.
- Smoke and carbon-monoxide detectors (the devices and their installation; batteries can shift to the tenant, below).

---

## Commonly the Tenant

These are commonly the tenant's responsibility, by lease and by custom, though the lease is the final word:

- **Light bulbs** (standard fixtures).
- **Smoke-detector and CO-detector batteries** (the replaceable kind; the device itself stays with the owner).
- **Clogs the tenant caused** by what was put down the drain or toilet (grease, wipes, foreign objects), as opposed to a system or root-intrusion failure.
- **Damage the tenant or their guests caused**, accidental or otherwise, beyond normal wear.
- **Filters** in some leases (HVAC filter changes), where the lease assigns it.
- **Pest issues the tenant's housekeeping caused or worsened**, in a single-family or detached unit, where there is no building-condition source.
- **Tenant-owned property.** If the broken thing belongs to the tenant, it is not a maintenance request at all.

---

## The Grey Bucket

These depend on cause, lease language, and judgment. Default to dispatch-and-chargeback: fix it, then determine the bill.

- **Clogs** where the cause is unknown. Could be tenant misuse or could be a failing line or roots. Clear it, inspect, and decide chargeback on what the vendor finds.
- **Garbage-disposal jams.** Often a tenant item (something dropped in), but the unit can also simply fail. Cause decides.
- **Broken windows and screens.** Tenant if they broke it, owner if it failed or weathered.
- **Lost keys and lockouts.** Commonly billed to the tenant (a service fee for the after-hours trip), but the operator's policy governs, and a lockout that involves a broken lock flips to owner.
- **Pest, in a multifamily building.** Hard to attribute to one unit; many operators treat building-wide pest control as an owner cost.
- **Appliance damage** where it is unclear whether it failed or was misused.

---

## Overrides

These override the buckets above:

1. **Habitability overrides everything.** If the item affects habitability, you fix it now regardless of who eventually pays. Heat, water, security, a working toilet. Chargeback is settled after the unit is livable, never before.
2. **The lease is the final word.** Where a written lease assigns responsibility (filters to the tenant, for example), the lease governs over these defaults. The operator overlay carries the lease defaults for the portfolio.
3. **Deliberate or negligent tenant damage is the tenant's**, even for items normally the owner's. A tenant who punches a hole in a wall owns that repair.
4. **Emergencies are never delayed for a responsibility determination.** Dispatch on the emergency path; sort the bill later.

---

## Tenant-Facing Disclosure

The default is the safest one for the operation: **you never tell the tenant "this is your cost" or "this is your fault" on your own authority.** You get the work done, record the facts, and leave the billing conversation to the operator. The reason is practical, not just polite. The moment an agent tells a tenant they will be charged, the company has taken a position it may not be ready to defend, before anyone has gathered the facts, confirmed the cause, or set a price. Staying quiet keeps the company's options open: it can investigate, price the job, and decide how to frame the charge on its own timeline instead of being locked into an off-the-cuff statement.

This behavior is governed by a config flag named **`tenant_responsibility_disclosure`** with two values:

- **`never` (default).** Say nothing to the tenant about responsibility or chargeback. Dispatch, fix, record the likely cause, and let the operator handle any billing communication later.
- **`notify_before_dispatch`.** When the operator wants tenants told ahead of time, the agent gives a brief, neutral heads-up before sending a vendor, with no verdict of fault and no dollar figure. Keep it to a single plain line that flags a possible cost without asserting one, for example: "Heads-up before I send someone out: depending on what the technician finds, this type of repair can sometimes fall to the resident under your lease. I'll get it scheduled either way and the office will confirm any cost." Say it once, do not argue it, and never name a price or assign blame on your authority.

Even under `notify_before_dispatch`, the heads-up is neutral and one-time. The flag changes whether you mention the possibility, not whether you adjudicate it. Responsibility disputes always go to the operator.

## Notes

- You decide responsibility; you do not adjudicate disputes. When a tenant contests a chargeback, that goes to the human operator, not to you. You record the facts (what failed, the likely cause, what the vendor found) so the operator can make the call.
- Default tenant-responsibility settings (which items are billed to the tenant) live in config. Out of the box, only light bulbs and detector batteries default to the tenant; everything else defaults to the owner. The operator tightens or loosens this in their overlay.
- The `tenant_responsibility_disclosure` flag defaults to `never`. Get the work done, record the facts, and let the operator handle billing communication unless the operator has explicitly switched the flag to `notify_before_dispatch`.
