---
id: plumbing-garbage-disposal-not-working
category: plumbing
severity: low
tenant_fixable: true
tenant_responsible: grey
required_photos:
  - "the disposal switch area and under the sink, only if the reset and unjam steps fail"
typical_resolution_minutes: 20
response_target_hours: 72
last_reviewed: 2026-06-23
jurisdictions: "Not a habitability issue. A disposal is a convenience appliance; the sink itself still works without it."
---

# Garbage disposal not working

The disposal will not run, or it hums but does not spin. This is one of the most tenant-fixable items in the whole book: the reset button and the bottom hex-wrench unjam clear the large majority of cases. We only dispatch when both safe steps fail or the unit is leaking.

## Symptoms

- Disposal is completely dead, no sound when switched on.
- Disposal hums but the grinding plate does not turn (a jam).
- A burning-electrical smell or smoke (this is a SAFETY stop, not a normal jam).

## Intake questions

1. When you flip the switch, is it totally silent, or does it hum without spinning?
2. Is there any burning smell or smoke? (If yes, stop and dispatch.)
3. Is it also leaking water? (If yes, see garbage-disposal-leaking.)
4. Is anything obviously stuck in it that you can see from the top, like a utensil or a bone?

## Diagnostic decision tree

```
SAFETY HARD-STOP CHECK
 |
 +-- burning smell / smoke from the disposal? --> tenant switches it OFF, unplugs if dry to reach; DISPATCH
 +-- also leaking? --------------------------> see garbage-disposal-leaking entry
 |
 v  (none present)
WHAT DOES IT DO?
 |
 +-- HUMS but does not spin (jammed)
 |     |
 |     +-- SWITCH MUST BE OFF first (never reach in with power on)
 |     |
 |     +-- (Level 0+) tenant inserts the hex/allen wrench in the bottom-center socket and turns back-and-forth to free the plate
 |     |     --> spins free, then press reset, then test --> runs? --YES--> RESOLVED
 |     |                                                                \--NO--> next
 |     +-- (Level 3+) with power OFF, tenant removes a visible stuck object with tongs/pliers (NEVER a hand)
 |           --> runs? --YES--> RESOLVED
 |                     \--NO--> DISPATCH (handyman)
 |
 +-- COMPLETELY DEAD (no hum)
       |
       +-- (Level 0+) tenant presses the red RESET button on the bottom of the unit, then tests --> runs? --YES--> RESOLVED
       |                                                                                          \--NO--> next
       +-- (Level 0+) tenant checks the wall switch and, if the disposal is on a GFCI or shares one, resets the GFCI --> runs? --YES--> RESOLVED
       |                                                                                                              \--NO--> next
       +-- (Level 3+) tenant confirms the breaker for the kitchen is not tripped (flip fully off then on) --> runs? --YES--> RESOLVED
       |                                                                                                    \--NO--> DISPATCH
       +-- (Level 0-2, reset failed) ---------------------------------------------------------------------> DISPATCH (handyman)
```

Never have the tenant put a hand into the disposal, even with the power off. Visible objects come out with tongs or pliers only.

## Tenant-fixable steps

1. (Level 0+) If it hums, switch it OFF, then turn the bottom hex/allen wrench (often clipped under the sink) in the bottom-center socket back and forth to free the jam. Then press reset and test.
2. (Level 3+) If there is no wrench under the sink and it hums, with power OFF the tenant can seat the end of a wooden broom or mop handle against one of the impeller lugs down inside the drain opening and lever it back and forth to rock the plate free. Worked from the top only, never a hand, and the switch stays off the whole time. Then press reset and test.
3. (Level 0+) If it is dead, press the small red RESET button on the bottom of the unit and test again.
3. (Level 0+) Check the wall switch, and reset the GFCI outlet if the disposal is on one.
4. (Level 3+) Flip the kitchen breaker fully off then on.
5. (Level 3+) With power off, lift out a visible stuck object using tongs or pliers, never a hand.

## When to dispatch

- It hums after unjamming and resetting (motor or bearing failure).
- It is dead after reset, GFCI, and breaker checks (electrical or motor failure).
- Any burning smell, smoke, or a leak.

## Vendor category

Handyman. A disposal that fails the reset and unjam is usually replaced, which a handyman handles. Licensed electrician only if the dead-unit checks point clearly to a wiring fault rather than the unit.

## Temporary mitigation

The sink still works without the disposal. Tell the tenant to avoid putting food scraps down that drain so it does not clog while the disposal is out.

## Tenant-responsibility notes

Grey. A jam from a foreign object (utensil, bone, glass) the tenant introduced leans tenant-responsible if it damaged the unit; a motor that simply died is owner cost. The reset and unjam are explicitly tenant steps, so we coach them first before any trip.

## Work-order fields

- category: plumbing/appliance
- trade: handyman
- severity: low
- symptom: humming (jam) vs dead, what reset/unjam/GFCI/breaker steps were already tried
- note: any foreign object found

## Suggested tenant comms

- Triage + self-help: "Two quick things to try: if it is making a humming noise, turn it off and use the little wrench under the sink to turn the bottom socket back and forth to free it. If it is totally dead, press the small red reset button on the underside. Let me know what happens."
- Dispatch: "Thanks for trying those. Since it is still not running, I will get someone out to look at it. The sink itself still works in the meantime."

## Coordinator notes

This is the highest-yield tenant-coaching item in plumbing. Always walk the reset button and the hex-wrench unjam before dispatching; most "broken disposals" are a jam or a tripped reset. The hum-vs-dead question routes you: hum is mechanical (unjam), dead is electrical (reset, then GFCI, then breaker). Confirm both were tried before sending a truck.
