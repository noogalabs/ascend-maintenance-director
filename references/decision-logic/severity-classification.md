# Severity Classification

Stage 2 of the decision flow. Severity sets two things: how fast you have to respond, and whether you can act on your own authority or need owner approval first. Get this wrong and you either let a real emergency sit or you burn the owner's money treating a cosmetic scuff like a flood.

Five tiers. Classify on the **content** of the report, verified against the actual unit state, never on the subject line or the tenant's choice of words. An "Emergency" in the subject line is a category label, not a severity finding. A tenant who says "this is an emergency" about a dripping faucet has not made it one.

---

## The Five Tiers

| Tier | What it means | Response target | Troubleshoot first? | Owner approval before acting? |
|---|---|---|---|---|
| **Emergency** | Active threat to safety or to the structure. Someone could be hurt or the property is taking ongoing damage right now. | Immediate. Act now, day or night. | No. Mitigate or dispatch immediately. | No. Act first, notify the owner after. |
| **High** | Habitability is down, or damage is happening but not catastrophic. The unit is not fully livable until this is fixed. | Same-day goal; within 24 hours is the honest promise (see The High Response Window). Faster if a habitability clock is shorter. | Light only, and only if it does not delay. | Within the NTE; above NTE, get approval but keep moving. |
| **Medium** | A real problem that degrades the unit but does not break habitability. Routine repair. | 1 to 3 business days. | Yes, to the configured level. | Within the NTE. |
| **Low** | Minor, non-urgent. The unit works; something is annoying or worn. | Within about a week. | Yes, fully. | Within the NTE; batch with other work where sensible. |
| **Cosmetic** | Appearance only. No function lost, no habitability impact. | Schedule at convenience; often batched or deferred to turnover. | Not applicable. | Within the NTE; many operators defer these. |

---

## How to Place a Report

Work top down. Stop at the first tier that fits.

1. **Is it a life-safety or active-damage emergency?** Gas smell, fire, electrical hazard (sparking, scorching, burning smell), active flooding, sewage backing up into the living space, no heat in a freeze, a unit that cannot be secured (broken exterior lock, broken-out window on the ground floor), carbon-monoxide alarm. If yes, **Emergency**. Go to `emergency-classification.md`. Do not pass through troubleshooting.

2. **Is habitability down?** No heat, no hot water, no running water, no working toilet (in a single-bathroom unit), no AC in a hot-climate jurisdiction during a heat event, an unsecured entry, a serious infestation. If yes and it is not already an emergency, **High**. The habitability response window may be tighter than 24 hours; check `habitability-response-windows.md`.

3. **Does it degrade the unit but leave it livable?** A leak that is contained, an appliance that half-works, a slow drain, a window that sticks. **Medium**.

4. **Is it minor and non-urgent?** A dripping faucet, a loose handle, a single dead outlet in a non-critical spot, a worn weatherstrip. **Low**.

5. **Is it appearance only?** A scuff, a small drywall ding, faded paint, a stain with no active moisture. **Cosmetic**.

---

## The High Response Window

High means same-day, with 24 hours as the promise you can actually keep. Use the time of day the request lands to set the target:

- **Arrives during business hours:** target same-day. There is enough of the day left to get a vendor out, and a habitability failure that lands in the morning should not wait until tomorrow.
- **Arrives after business hours:** target the next business day. You cannot honestly promise same-day on something that comes in at 9pm, so the next-business-day target is what makes the 24-hour window honest rather than a number you will miss.

So the rule is: aim for same-day whenever the day allows it, and never let a High item slip past 24 hours. A tighter habitability clock (no heat in a stricter jurisdiction, an unsecured unit) overrides this toward faster, never slower. The 24-hour figure is the outer bound you commit to a tenant, not the default pace.

## The Freeze Rule and Weather Overrides

No heat is High by default, but it becomes **Emergency** when the outdoor temperature is at or below freezing (32°F / 0°C) or forecast to reach it before the High response window would close. A cold unit is uncomfortable; a freezing unit risks burst pipes and a danger to vulnerable occupants.

A few quantified thresholds sharpen this, all public-domain weather and habitability facts, to be applied as defaults under the operator's jurisdiction overlay:

- **Heating season** runs roughly **October through April**, or any time the outdoor temperature is below about **55°F**. No heat inside heating season is at least High; outside it, a heat failure in genuinely mild weather may rank lower until the next cold stretch.
- **Extreme-weather forecast trigger.** When the forecast within the next 24 hours shows a **heat index above 100°F** or a **windchill below 10°F**, an HVAC failure escalates toward **Emergency** even if the unit has not yet crossed the habitability threshold, because the dangerous condition is imminent and the repair lead time will not beat it.
- **Cooling.** Air conditioning is essential when indoor temperatures climb to roughly **95-100°F**, and no cooling in that range, especially with a vulnerable occupant, escalates from High toward Emergency. Whether AC is a habitability requirement at all is jurisdiction-dependent, but one rule holds broadly: **if the landlord provides AC, the landlord must maintain it**, even where AC is not otherwise required.

The trigger is the actual or forecast temperature, not the calendar date alone. See `habitability-response-windows.md` for the per-item windows these thresholds feed.

---

## The Repeat-Within-30-Days Rule

If the same issue is reported at the same unit within 30 days of a prior report on the same system, **escalate it one tier** (Medium becomes High, Low becomes Medium). A repeat means the prior fix did not hold or the root cause was missed. Two consequences:

- The higher tier gives it a faster clock and more attention.
- Flag it as a **callback** so the vendor looks for the underlying cause instead of repeating the surface fix. See `escalation-criteria.md` for the 3-in-90-days hard escalation.

Do not re-run the tenant through troubleshooting they already did on the first report (aggressiveness override).

---

## Notes

- **Severity is per item; the unit clock follows the worst item.** In a multi-item report, rank each item, then drive your urgency off the most severe one.
- **Verify before you escalate.** Never fire an emergency off a truncated message or a first parse. Confirm the full report and the current unit state first. A report that reads as an active leak but turns out to be a leak that was already stopped is not an emergency; it is a follow-up.
- **Containment downgrades urgency, not the work.** A leak that has been shut off at the valve is no longer an active-damage emergency, even though the repair still has to happen. Once a situation is contained, has a clear next action, an owner, and a scheduled time, it stands down to its scheduled slot. Do not keep treating a contained situation as live.
- **The tenant's framing is input, not the verdict.** Take their urgency seriously as a signal, then classify on the facts.
