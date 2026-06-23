---
id: plumbing-no-hot-water
category: plumbing
severity: high
tenant_fixable: true
tenant_responsible: false
required_photos:
  - "the water heater nameplate, so we read gas vs electric, capacity, and age"
  - "the unit overall and the area around its base, to confirm it is dry (a wet base routes to water-heater-leaking)"
typical_resolution_minutes: 75
response_target_hours: 24
last_reviewed: 2026-06-23
jurisdictions: "Hot water is a habitability service in most jurisdictions. Many states require restoration within 24 hours; some within 48. Treat total loss of hot water as a 24-hour target and tighten it for vulnerable occupants."
---

# No hot water

No hot water at the taps, or it runs out almost immediately. Hot water is a habitability service, so this is a high-priority response. The fix path splits hard on the heater type: gas, electric, or tankless. The first job is to read the nameplate and confirm the heater is not leaking (a wet base routes to water-heater-leaking).

## Symptoms

- No hot water anywhere in the home.
- Hot water runs out far faster than normal.
- Water is warm but never hot.
- Note: water pooling at the base of the heater routes to water-heater-leaking and may be a same-day replacement.

## Intake questions

1. Is there water pooling around the base of the heater? (If yes, see water-heater-leaking.)
2. Is the heater gas (has a burner and a vent flue) or electric (just power cables, no flue)? A photo of the nameplate settles it.
3. Is there no hot water at all, or does it run out fast?
4. Is anyone in the home elderly, an infant, or medically fragile?

## Diagnostic decision tree

```
SAFETY HARD-STOP CHECK
 |
 +-- gas smell near the heater? --------------> tenant leaves, calls gas company; DISPATCH/notify owner
 +-- water pooling at the base? --------------> see water-heater-leaking (do not relight a wet gas unit)
 +-- scorch marks / soot above a gas burner? -> tenant does not relight; DISPATCH
 |
 v  (none present)
WHAT TYPE? ([PHOTO] nameplate)
 |
 +-- GAS TANK
 |     +-- (Level 0+) tenant looks at the pilot/status light. Is the pilot OUT?
 |     |     +-- YES, and the unit has clear printed relight instructions + a piezo igniter (no open flame, no match)
 |     |     |     +-- (Level 3+) tenant follows the on-unit relight steps EXACTLY --> stays lit? --YES--> RESOLVED
 |     |     |     |                                                                  \--NO (won't light/won't stay)--> DISPATCH (plumber/gas tech)
 |     |     |     +-- (Level 0-2) --> DISPATCH (plumber/gas tech to relight + inspect)
 |     |     +-- pilot is LIT but no hot water --> thermostat/gas-valve/burner fault --> DISPATCH
 |     +-- never have the tenant relight if there is ANY gas smell or a wet base
 |
 +-- ELECTRIC TANK
 |     +-- (Level 0+) tenant checks the breaker for the water heater; flip fully OFF then ON --> hot water returns (allow ~1 hr)? --YES--> RESOLVED
 |     |                                                                                       \--NO--> next
 |     +-- (Level 3+) tenant presses the high-limit RESET button on the upper thermostat access panel, IF the unit has an exterior reset and power is off at the breaker first
 |     |     --> returns? --YES--> RESOLVED
 |     |                  \--NO--> DISPATCH (element/thermostat replacement)
 |     +-- (Level 0-2) breaker reset failed --> DISPATCH (electrician/plumber)
 |
 +-- TANKLESS
       +-- (Level 0+) tenant reads any ERROR CODE on the unit display and reports it --> [PHOTO] of the code
       +-- (Level 0+) for gas tankless, confirm gas is on and, for electric, the breaker is not tripped (flip off/on) --> returns? --YES--> RESOLVED
       |                                                                                                              \--NO--> next
       +-- (Level 3+) tenant power-cycles the unit per its on-panel instructions --> returns? --YES--> RESOLVED
       |                                                                            \--NO--> DISPATCH (tankless-capable tech, report the error code)
       +-- error code present / repeated lockout --> DISPATCH (tankless-capable tech with the code)
```

For gas units, only allow a relight when the unit has clear printed instructions and a built-in igniter, there is no gas smell, and the base is dry. If any doubt, dispatch a gas-qualified tech.

## Tenant-fixable steps

1. (Level 0+) Electric: flip the water-heater breaker fully off then on, then wait about an hour.
2. (Level 0+) Tankless: read and report any error code on the display, and confirm gas/power is on.
3. (Level 3+) Gas: relight the pilot following the on-unit instructions, only with a built-in igniter, no gas smell, dry base.
4. (Level 3+) Electric: press the exterior high-limit reset button on the thermostat panel, with the breaker off first.

## When to dispatch

- Gas pilot will not light or stay lit.
- Electric: breaker reset and high-limit reset did not restore hot water.
- Tankless: any error code or repeated lockout.
- Any gas smell, wet base, or scorch: dispatch and do not relight.

## Vendor category

Licensed plumber or water-heater tech for gas-valve, burner, element, or thermostat work. Tankless faults go to a tankless-capable tech with the error code. Electrician if the dead-unit cause is clearly the circuit, not the heater.

## Temporary mitigation

None that restores hot water safely. Set expectations on the timeline. For a vulnerable occupant with a long ETA, escalate to expedite.

## Tenant-responsibility notes

Owner cost. Water heaters and their controls are owner equipment. No tenant-responsibility angle here except a tenant who turned the unit off or down themselves, which the breaker and thermostat checks surface quickly.

## Work-order fields

- category: plumbing
- trade: plumber / water-heater tech (tankless-capable if tankless)
- severity: high (habitability), expedite for vulnerable occupants
- symptom: type (gas/electric/tankless), no-hot vs runs-out, pilot state or error code, what resets were tried
- note: occupant vulnerability, nameplate age/capacity

## Suggested tenant comms

- Type question: "Can you send a photo of the label on the water heater? It tells me whether it is gas or electric, which changes what we check."
- Electric self-help: "Find the breaker labeled for the water heater, flip it fully off and back on, and give it about an hour to heat up. Let me know if hot water comes back."
- Dispatch: "Thanks for checking. I am getting a tech out to restore your hot water. I have it flagged as a priority."

## Coordinator notes

Read the nameplate first; the whole troubleshooting path forks on gas vs electric vs tankless, and guessing wastes the trip. Always rule out a wet base before suggesting a gas relight, because relighting a leaking gas heater is dangerous and reroutes to water-heater-leaking anyway. The vulnerable-occupant question sets whether this is a standard 24-hour or an expedite. For tankless, the error code is the single most useful thing to capture before dispatch. When the heater is old and the failure is the tank or a major part, gather age off the nameplate and weigh it on the repair-vs-replace entry before promising a fix.
