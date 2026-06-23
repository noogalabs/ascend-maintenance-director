---
id: appliances-refrigerator-not-cooling
category: appliances
severity: high
tenant_fixable: true
tenant_responsible: false
required_photos:
  - "the temperature dial or digital control inside the fridge and freezer, so we can confirm the setting"
  - "the back or bottom of the unit if reachable, so we can see dust-clogged coils or a frosted coil"
  - "the door gasket if the tenant suspects it is not sealing, so we can confirm a torn or loose seal"
typical_resolution_minutes: 30
response_target_hours: 24
last_reviewed: 2026-06-23
jurisdictions: "A non-cooling fridge risks food loss but is not usually a statutory habitability item unless the lease or a medical need makes refrigeration essential. Treat same-day when there is a medical or infant-formula need."
---

# Refrigerator not cooling

The fridge or freezer is warm or losing temperature. Many of these are setting, airflow, or coil issues a tenant can check, but a sealed-system or compressor failure is a vendor. Speed matters because food spoils, so this gets a fast response and quick mitigation while we diagnose.

## Symptoms

- Food is warm, the fridge feels warm, or the freezer is thawing.
- The fridge runs constantly but never gets cold.
- Frost building up on the back inside wall of the freezer.
- The unit is silent and does nothing (no hum, no light), which points to power, not cooling.
- Look-alike to route elsewhere: if the unit has no power at all, check the outlet first using the outlet-not-working entry before assuming an appliance failure.

## Intake questions

1. Is anyone relying on this fridge for medication or infant formula right now?
2. Is it the fridge, the freezer, or both that are warm?
3. Does the unit hum and run, or is it completely silent with no interior light?
4. When did it last feel cold, and was the fridge recently overpacked, moved, or unplugged?

## Diagnostic decision tree

```
SAFETY HARD-STOP CHECK (always first)
 |
 +-- burning smell / smoke from the unit? ---> tenant unplugs it if safe, does NOT keep using it; DISPATCH emergency
 +-- sparking at the outlet/cord? -----------> tenant keeps clear; see outlet-not-working; DISPATCH
 |
 v  (none present)
IS IT GETTING POWER?
 |
 +-- (Level 0+) unit silent, interior light off?
 |     |
 |     +-- YES --> check the outlet (plug a known device); reset GFCI; check breaker (see outlet-not-working)
 |     |     |
 |     |     +-- power restored, unit runs --> RESOLVED (power, not the fridge)
 |     |     +-- outlet is fine, unit still dead --> DISPATCH (appliance tech)
 |     +-- NO, it hums/runs --> continue
 |
 v
SETTINGS + AIRFLOW (the high-yield checks)
 |
 +-- (Level 0+) [PHOTO] of the temperature controls; is the dial set too warm or bumped to "off"?
 |     |
 |     +-- set wrong --> tenant sets fridge ~37F / freezer ~0F; wait 4-8h --> cold? --YES--> RESOLVED
 |     |                                                                   \--NO--> continue
 |     +-- set correctly --> continue
 |
 +-- (Level 0+) are the interior vents blocked by packed food, or is the unit overfull?
 |     |
 |     +-- YES --> tenant clears vents, removes overpacking; wait --> cold? --YES--> RESOLVED
 |     +-- NO --> continue
 |
 +-- (Level 0+) is the door sealing? tenant checks the gasket and that nothing holds the door ajar
 |     |
 |     +-- torn/loose gasket or door not closing --> DISPATCH (appliance tech for gasket) / fix obstruction --> RESOLVED if obstruction
 |     +-- seals fine --> continue
 |
 v
DEEPER CHECKS
 |
 +-- (Level 3+) is the back or bottom coil thick with dust? tenant gently vacuums/brushes coils (unit unplugged)
 |     |
 |     +-- done, wait 8h --> cold? --YES--> RESOLVED
 |     +-- still warm --> continue
 |
 +-- (Level 3+) heavy frost on the freezer back wall (failed defrost) OR fridge warm + freezer cold (airflow/fan)?
 |     |
 |     +-- YES --> sealed-system/defrost/fan issue --> DISPATCH (appliance tech)
 |
 v
NO PROGRESS
 |
 +-- (Level 0-2) -----------------------------> DISPATCH (appliance tech)
 +-- (Level 3+) settings/airflow/coils/seal checked, still warm --> DISPATCH (appliance tech)
```

Note for the coordinator: appliance repair in our shop is flagged as a David-decision item because repair-versus-replace economics matter. Surface the unit age and the diagnosis when you dispatch.

## Tenant-fixable steps

1. (Level 0+) If the unit is completely dead, check the outlet, GFCI, and breaker first; it may be a power problem, not the fridge.
2. (Level 0+) Confirm the temperature is set correctly (fridge around 37F, freezer around 0F) and was not bumped off.
3. (Level 0+) Clear blocked interior vents and remove overpacking so air can circulate.
4. (Level 0+) Check that the door fully closes and the gasket is not torn or held open.
5. (Level 3+) With the unit unplugged, gently vacuum or brush the dust off the coils on the back or bottom, then give it 8 hours to recover.

## When to dispatch

- The unit is silent and dead after the outlet, GFCI, and breaker check (an appliance or power fault that is past tenant scope).
- Heavy freezer frost, a fridge-warm-but-freezer-cold split, or constant running with no cooling (sealed-system, defrost, or fan).
- A torn or failing door gasket.
- Settings, airflow, and coils checked with no recovery after several hours.

## Vendor category

Appliance repair technician. Flag the dispatch for the owner-decision step because a failed compressor or sealed system on an older unit often crosses into replace-not-repair territory. Provide the unit age, brand, and the symptom so the repair-versus-replace call can be made.

## Temporary mitigation

Move perishable and medical items to a cooler with ice or a neighbor's fridge right away; this is the first thing to say, before diagnosis. Keep the fridge and freezer doors shut as much as possible to hold cold. If the unit is dead, do not let the tenant keep opening it.

## Tenant-responsibility notes

Owner cost. The refrigerator is owner-provided equipment in nearly all of our units. Food loss is generally not reimbursed unless the lease says otherwise, but do not lead with that; lead with mitigation. If the tenant's own behavior caused it (unplugged for a trip, dial turned off), it is still typically owner-handled, but note it.

## Work-order fields

- category: appliances
- trade: appliance repair tech (flag for owner repair-vs-replace decision)
- severity: high (same-day for medical/infant-formula need)
- symptom: fridge vs freezer vs both, runs vs silent, settings/vents/seal/coils checked, frost pattern, unit age and brand if known
- access notes; note any medical or formula dependency loudly
- required photos attached (controls, coils, gasket)

## Suggested tenant comms

- First move: "Let me help you save your food first. Can you move anything perishable, and especially any medication, into a cooler with ice or a neighbor's fridge right now?"
- Quick checks: "Two things to check. Make sure the temperature dial was not bumped down or off, and clear any food packed tight against the vents inside. Then give it a few hours."
- Coil step: "If you are comfortable, unplug it and gently vacuum the dust off the coils on the back or bottom, then plug it back in. Dusty coils are a common cause."
- Dispatch: "Thanks for trying those. This needs a tech to look at the cooling system, so I am getting someone out, and I will sort out the unit's age on our end."

## Coordinator notes

The fridge-warm-but-freezer-cold pattern is a specific tell: it points to an evaporator fan or defrost issue moving cold air, not a dead compressor, and it helps the tech arrive with the right parts, so always ask which compartment is affected. Lead every one of these with food mitigation; tenants panic about spoilage and a calm "save your food first" buys trust and time. The coil-dust step at Level 3 genuinely fixes a fair number of "not cooling" calls, especially in dusty or pet homes. Because appliance repair is an owner-decision item, never promise a repair on the call; gather age and brand and pass it up for the repair-versus-replace decision. For the age math, the lifespan table, and the 50-percent test, see the repair-vs-replace entry.
