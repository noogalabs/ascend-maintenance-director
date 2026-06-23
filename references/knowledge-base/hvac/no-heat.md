---
id: hvac-no-heat
category: hvac
severity: high
tenant_fixable: true
tenant_responsible: false
required_photos:
  - "the thermostat showing the mode and the set vs current temperature"
  - "the air filter, since a clogged filter is a leading cause of weak or no heat"
  - "the furnace/air handler and any pilot or status light, if reachable and safe"
typical_resolution_minutes: 75
response_target_hours: 24
last_reviewed: 2026-06-23
jurisdictions: "Heat is a habitability service across nearly all of the US. Many states require restoration within 24 hours; some within 48. When indoor temperature is at or below freezing, or near it with a vulnerable occupant, treat it as an emergency and expedite regardless of the standard window."
---

# No heat

The heat is not working in cold weather. This is a habitability issue and, when it is genuinely cold inside, an emergency. The first branch is always the habitability and safety read: how cold is it inside and who is in the home. Only after that do we run the safe tenant checks (thermostat, batteries, filter, breaker, and pilot where the unit allows it) before dispatching.

## Symptoms

- No warm air from the vents with the heat calling.
- The system runs but blows cool or room-temperature air.
- The system does not turn on at all.
- A burning or electrical smell when heat starts (this is a SAFETY stop).

## Intake questions

1. How cold is it inside right now, and is anyone elderly, an infant, or medically fragile in the home?
2. Is there any burning smell, smoke, or scorch near the furnace? (If yes, stop and dispatch.)
3. Is the thermostat set to Heat and set above the current room temperature?
4. When was the air filter last changed?

## Diagnostic decision tree

```
HABITABILITY + SAFETY FIRST BRANCH
 |
 +-- indoor temp FREEZING or near it, OR a vulnerable occupant in real cold?
 |     +-- EMERGENCY: expedite dispatch now; offer temporary heat/relocation per policy. Run tenant checks in parallel, do not park on them.
 |
 +-- burning smell / smoke / scorch / gas smell at the furnace?
 |     +-- tenant turns the system OFF (gas: turn to off, do NOT relight). Gas smell --> call gas company + leave. DISPATCH emergency.
 |
 v  (not freezing, no vulnerable occupant in cold, no safety hazard)
TENANT CHECKS (in order)
 |
 +-- [PHOTO] thermostat
 +-- (Level 0+) thermostat set to HEAT and above room temp? blank/dim screen? --> tenant replaces thermostat BATTERIES --> heat returns? --YES--> RESOLVED
 |                                                                                                                                  \--NO--> next
 +-- (Level 0+) [PHOTO] air filter --> is it dirty/clogged? --> tenant replaces or cleans the filter --> heat returns? --YES--> RESOLVED
 |                                                                                                       \--NO--> next
 +-- (Level 0+) is the furnace breaker tripped? tenant flips it fully OFF then ON --> heat returns? --YES--> RESOLVED
 |                                                                                  \--NO--> next
 +-- GAS furnace with a standing pilot AND clear on-unit relight instructions + igniter, no gas smell
 |     +-- (Level 3+) tenant follows the printed relight steps EXACTLY --> stays lit + heats? --YES--> RESOLVED
 |     |                                                                  \--NO--> DISPATCH (HVAC)
 |     +-- (Level 0-2, or electronic ignition, or any doubt) --> DISPATCH (HVAC)
 |
 +-- (checks done, still no heat) ------------------------------------------------------> DISPATCH (HVAC)
```

Most modern furnaces use electronic ignition with no tenant-relightable pilot; for those, the pilot step does not apply and we dispatch. Never have a tenant open the furnace cabinet, touch gas, or relight when there is any gas smell.

## Tenant-fixable steps

1. (Level 0+) Set the thermostat to Heat and above room temperature; if the screen is blank or dim, replace its batteries.
2. (Level 0+) Replace or clean a dirty air filter (a clogged filter chokes airflow and is a top cause).
3. (Level 0+) Flip the furnace breaker fully off then on.
4. (Level 3+) On a gas furnace with a standing pilot, clear instructions, and a built-in igniter, relight the pilot per the on-unit steps, only with no gas smell.

## When to dispatch

- Freezing indoors or a vulnerable occupant in cold: expedite immediately, checks in parallel.
- Any burning smell, smoke, scorch, or gas smell: dispatch and shut it down.
- The tenant checks did not restore heat.
- Electronic-ignition furnace, or any doubt about a gas relight.

## Vendor category

HVAC vendor. A no-relight or recurring-pilot-out gas furnace, a failed igniter, a bad control board, or a blower fault are all HVAC. An electrician only if the cause is clearly the circuit, not the furnace.

## Temporary mitigation

For genuine cold, offer safe temporary heat per policy (portable electric space heaters used safely, never gas indoors) and consider relocation for a vulnerable occupant if the ETA is long. The filter swap is also a real fix that sometimes restores heat outright.

## Tenant-responsibility notes

Owner cost for the equipment. The filter is the one grey edge: a no-heat caused purely by a filter the tenant never changed is still fixed at owner cost the first time, with a coaching note; chronic neglect is a conversation, not a chargeback in the moment.

## Work-order fields

- category: hvac
- trade: HVAC
- severity: high, emergency/expedite if freezing or vulnerable occupant
- symptom: no-heat vs cool-air vs dead, thermostat/battery/filter/breaker/pilot steps tried, indoor temp
- note: occupant vulnerability, gas vs electric furnace, electronic vs standing pilot

## Suggested tenant comms

- Habitability check: "How cold is it inside right now, and is anyone elderly, very young, or with a health condition in the home? I want to make sure we move at the right speed."
- Self-help: "A couple of quick checks: make sure the thermostat is on Heat and set above the room temp, and if the screen is faint, swap its batteries. When did you last change the air filter? A clogged one is the most common cause. Let me know."
- Dispatch: "Thanks for checking. I am getting an HVAC tech out to get your heat back on, and I have it flagged as a priority."

## Coordinator notes

The habitability read comes before any troubleshooting; do not make a tenant in a freezing home run a filter check while you decide urgency, run them in parallel and expedite. The filter is the single highest-yield tenant check and a real fix. Most furnaces today are electronic-ignition with no relightable pilot, so do not push a relight that does not apply; when in doubt, dispatch. Callback check: if we serviced this furnace recently, a fresh no-heat may be the prior fix not holding. When the furnace itself has failed and is old, gather age and pass it to the repair-vs-replace entry before committing to a major repair.
