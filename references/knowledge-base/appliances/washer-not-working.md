---
id: appliances-washer-not-working
category: appliances
severity: low
tenant_fixable: true
tenant_responsible: grey
required_photos:
  - "the washer control panel, so we can read any error code and confirm the unit type (top vs front load)"
  - "behind or under the washer at the drain hose and standpipe if reachable, so we can spot a drain clog or kink"
  - "any water on the floor around the unit, so we can size a leak and water-damage risk"
required_videos:
  - "a short clip of the washer flooding or overflowing mid-cycle, so we can see where the water comes from and when it happens, which a still photo cannot capture"
typical_resolution_minutes: 35
response_target_hours: 72
last_reviewed: 2026-06-23
jurisdictions: "A washer is rarely a habitability item. A washer overflow or a hose leak is treated on the water-damage angle, not habitability."
---

# Washer not working / not draining

The washing machine will not start, will not drain, or leaves clothes soaking in water. Many of these are load-balance, lid-switch, drain-hose, or shared-clog issues a tenant can check. A motor, pump, or control-board failure is a vendor. The leak version of this is the one to watch, because an overflowing washer or a burst hose causes fast water damage.

## Symptoms

- The washer will not start or is dead.
- The cycle runs but the drum stays full of water at the end.
- The washer stops mid-cycle, often on the spin step.
- Water on the floor around or behind the unit (water-damage flag).
- A loud banging on spin (often an unbalanced load).
- Look-alike to route elsewhere: a dryer that will not heat is the dryer-not-heating entry. If the laundry outlet is dead, check the outlet-not-working entry first.

## Intake questions

1. Is there water on the floor around or behind the washer right now?
2. Is the washer completely dead, or does it run but not drain or not spin?
3. Is it a top-load or a front-load machine, and is there an error code on the display?
4. Does the drum stop full of water, and is the laundry sink or nearby drain backing up too?

## Diagnostic decision tree

```
SAFETY HARD-STOP CHECK (always first)
 |
 +-- water on the floor / overflowing /
 |     hose burst? -------------------------> tenant turns OFF the water supply valves behind the washer,
 |                                              stops the cycle, mops up; treat as water-damage, raise urgency
 +-- burning smell from the motor / smoke? -> tenant stops it, unplugs/breaker off if safe; DISPATCH
 +-- sparking at the outlet/cord? -----------> tenant keeps clear; see outlet-not-working; DISPATCH
 |
 v  (none present)
COMPLETELY DEAD?
 |
 +-- (Level 0+) no lights, nothing?
 |     |
 |     +-- YES --> check outlet (known-good device), reset GFCI, check breaker (see outlet-not-working);
 |     |             also confirm the lid/door is fully latched (units will not start unlatched)
 |     |     |
 |     |     +-- starts now --> RESOLVED
 |     |     +-- power is fine, lid latched, still dead --> DISPATCH (appliance tech; lid switch/control)
 |     +-- NO, it runs --> continue
 |
 v
RUNS BUT WILL NOT DRAIN / SPIN
 |
 +-- (Level 0+) unbalanced load? tenant redistributes a wet, bunched load and restarts the spin --> drains/spins? --YES--> RESOLVED
 |                                                                                                   \--NO--> continue
 |
 +-- (Level 0+) is the laundry sink / nearby drain also backing up?
 |     |
 |     +-- YES --> shared drain clog --> see clogged-drain; clear the drain side --> RESOLVED if that was it
 |     +-- NO --> continue
 |
 +-- (Level 3+) [PHOTO] behind the unit: drain hose kinked, or pushed too far down the standpipe?
 |     tenant straightens a visible kink (no moving the heavy unit) --> drains? --YES--> RESOLVED
 |                                                                     \--NO--> continue
 |
 +-- (Level 3+) front-load: tenant checks the small drain-pump filter/trap door at the front bottom for
 |     a coin/sock/debris (place a towel; water will spill) --> cleared --> drains? --YES--> RESOLVED
 |                                                                            \--NO--> DISPATCH
 |
 v
NO PROGRESS
 |
 +-- (Level 0-2) -----------------------------> DISPATCH (appliance tech)
 +-- (Level 3+) load/drain/hose/filter checked, still failing --> DISPATCH (appliance tech; pump/motor/control)
```

Do not have the tenant pull the unit out from the wall, tip it, or open the cabinet. The front-load pump filter (a designed access door) and a visible hose kink are the deepest tenant steps.

## Tenant-fixable steps

1. (Level 0+) If water is on the floor, shut off the two water supply valves behind the washer, stop the cycle, and mop up; that stops the damage.
2. (Level 0+) If the unit is dead, check the outlet, GFCI, and breaker, and confirm the lid or door is fully latched; most washers will not run unlatched.
3. (Level 0+) For a load that will not spin or drain, redistribute a bunched wet load (especially a single heavy item like a comforter) and restart the spin.
4. (Level 0+) Check whether the laundry sink or a nearby drain is also backing up, which would mean a shared drain clog rather than a washer fault.
5. (Level 3+) Look behind the unit for a kinked drain hose and straighten it without moving the heavy machine.
6. (Level 3+) On a front-loader, open the small drain-pump filter door at the lower front (lay a towel, water will spill) and clear coins, socks, or debris.

## When to dispatch

- Water leaking or overflowing that does not stop after shutting the supply valves.
- A dead unit with good power and a latched lid (lid switch or control board).
- Load, drain, hose, and front-load filter all checked with no drain or spin (pump or motor).
- Any motor burning smell or sparking.

## Vendor category

Appliance repair technician for pump, motor, lid-switch, or control-board work. Handyman is fine for a shared drain clog or a standpipe drainage issue that is really a plumbing or drain problem rather than the machine. Flag older units for the owner repair-versus-replace decision.

## Temporary mitigation

If water is escaping, the supply-valve shutoff is the first and most important move; say it before anything else. Have the tenant bail or scoop standing water from the drum if they need to retrieve clothes. They can use a laundromat while the unit is scheduled, since this is rarely urgent once any leak is stopped.

## Tenant-responsibility notes

Grey. An unbalanced load, a coin or sock jamming the pump, or a shared drain clog from misuse can lean tenant-side. A pump, motor, lid switch, or control failure is owner cost. A washer is owner-provided equipment in most of our units; some tenants own their own washer, so confirm whose appliance it is. Dispatch first on any leak.

## Work-order fields

- category: appliances
- trade: appliance tech (pump/motor/control) or handyman/plumber (shared drain/standpipe)
- severity: low, raised to higher if water is escaping
- symptom: dead vs runs, drains/spins or not, top vs front load, error code, leak yes/no, load/hose/filter checked, shared drain yes/no, whose appliance
- access notes; flag any floor water damage
- required photos attached (control/error, drain hose area, floor water)

## Suggested tenant comms

- Leak flag: "Is there water on the floor? If so, reach behind the washer and turn off the two water valves, then stop the cycle and mop up. That stops any damage while we sort it."
- Dead-unit self-help: "Check that the lid or door is fully closed and latched, since washers will not run otherwise, and check the outlet and breaker."
- Drain self-help: "If the drum stays full of water, first redistribute the wet load so it is not bunched on one side and run the spin again. Also tell me if your laundry sink is backing up, which would point to the drain, not the washer."
- Dispatch: "Thanks. Since it is still not draining, I will get an appliance tech out to check the pump."

## Coordinator notes

The supply-valve shutoff is the single most damage-preventing instruction in this entry; a leaking or overflowing washer can ruin a floor and a downstairs ceiling fast, so lead with it on any leak report. The unbalanced-load redistribution genuinely fixes a large share of "will not spin or drain" calls, especially with comforters and towels, so always try it before a dispatch. The lid-switch latch is the quiet cause of "completely dead" top-loaders. The shared-drain question prevents misdiagnosis: if the laundry sink backs up too, you have a drain clog, not a broken washer. Confirm whose appliance it is, because a tenant-owned washer changes who pays and who repairs. For an owner-supplied washer with a major failure, gather age and brand and weigh it on the repair-vs-replace entry before promising a fix.
