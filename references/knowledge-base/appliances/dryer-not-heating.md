---
id: appliances-dryer-not-heating
category: appliances
severity: medium
tenant_fixable: true
tenant_responsible: grey
required_photos:
  - "the lint trap pulled out, so we can see how clogged it is and confirm the tenant cleans it"
  - "the dryer control panel and any error code, plus whether it is a gas or electric dryer"
  - "the vent/exhaust behind the dryer and the outside vent flap if reachable, so we can spot a blocked vent (a fire risk)"
typical_resolution_minutes: 30
response_target_hours: 48
last_reviewed: 2026-06-23
jurisdictions: "A dryer is rarely a habitability item. The safety weight here is fire risk from lint and blocked venting, which is treated seriously regardless of jurisdiction."
---

# Dryer not heating

The dryer runs but clothes come out wet, or it takes far too long to dry. The first split is gas versus electric, since a gas dryer carries a gas-smell hard stop. The second, and the one that matters for safety, is lint and vent blockage: a clogged lint trap or blocked exhaust both kill drying performance and are a genuine fire hazard. Lint cleaning is the right first step and a real safety improvement, not just a fix.

## Symptoms

- The dryer tumbles but does not get hot; clothes stay damp.
- Drying takes two or three cycles to finish.
- The dryer gets very hot on the outside, or the laundry room gets hot and humid.
- A burning or hot-lint smell during the cycle (safety flag).
- Look-alike to route elsewhere: a dryer that is completely dead with no tumble is closer to the washer-not-working power checks; check the outlet and breaker using outlet-not-working first. Electric dryers use a 240V double breaker where half can trip and kill heat while the drum still turns.

## Intake questions

1. Do you smell gas (gas dryer) or a hot, burning lint smell during the cycle?
2. Is it a gas dryer or an electric dryer, and does the drum still tumble?
3. When did you last clean the lint trap, and is the outside vent flap moving when it runs?
4. Did drying suddenly stop working, or has it been getting slower over weeks?

## Diagnostic decision tree

```
SAFETY HARD-STOP CHECK (always first)
 |
 +-- GAS SMELL (gas dryer)? -----------------> tenant calls their gas company and LEAVES.
 |                                              Do NOT troubleshoot. Tell tenant: "Please call your gas company."
 +-- burning / hot-lint smell / smoke /
 |     scorch smell during the cycle? -------> tenant STOPS the dryer, unplugs/breaker off if safe, does NOT run it again;
 |                                              clogged vent fire risk; DISPATCH (and have vent cleaned)
 +-- dryer cabinet extremely hot to touch? --> tenant stops the cycle; DISPATCH
 |
 v  (none present)
LINT + VENT (do this first; it is the high-yield AND safety step)
 |
 +-- (Level 0+) [PHOTO] of the lint trap; is it clogged?
 |     |
 |     +-- tenant cleans the lint trap fully, runs a cycle --> dries normally? --YES--> RESOLVED
 |     |                                                       \--NO--> continue
 |
 +-- (Level 0+) is the outside vent flap opening when the dryer runs, with good airflow?
 |     |
 |     +-- NO airflow / flap not moving --> blocked exhaust vent --> DISPATCH (vent cleaning; also a fire-safety item)
 |     +-- airflow ok --> continue
 |
 v
GAS OR ELECTRIC?
 |
 +-- ELECTRIC: drum tumbles but no heat
 |     |
 |     +-- (Level 0+) check the breaker; electric dryers use a DOUBLE breaker and HALF can trip,
 |     |     killing heat while the drum still turns --> flip both fully off then on once --> heat back? --YES--> RESOLVED
 |     |                                                                                      \--NO--> DISPATCH (appliance tech;
 |     |                                                                                                element/thermostat)
 |
 +-- GAS: drum tumbles but no heat, no gas smell
 |     |
 |     +-- igniter / gas valve / coil --> not tenant-fixable --> DISPATCH (gas-certified appliance tech)
 |
 v
NO PROGRESS
 |
 +-- (Level 0-2) -----------------------------> DISPATCH (appliance tech; vent cleaning if not yet done)
 +-- (Level 3+) lint/vent/breaker checked, still no heat --> DISPATCH (appliance tech)
```

Always make sure the lint and vent get addressed on any dryer-heat call, even when the final fix is a part. A neglected vent is a fire path, and a no-heat dryer is the symptom that surfaces it.

## Tenant-fixable steps

1. (Level 0+) Gas-smell first: if there is any gas odor on a gas dryer, do not troubleshoot; call the gas company and leave.
2. (Level 0+) If there is a burning or hot-lint smell, stop the dryer and do not run it again until the vent is checked; that smell is the warning sign of a clogged-vent fire risk.
3. (Level 0+) Clean the lint trap completely, then run a cycle. A packed lint trap is the most common cause of poor drying.
4. (Level 0+) Watch the outside vent flap while it runs; if it is not opening or there is no airflow, the exhaust is blocked and needs cleaning.
5. (Level 0+) For an electric dryer with no heat but a tumbling drum, check the breaker. Electric dryers use a double-width breaker, and one half can trip, leaving the drum turning with no heat. Flip both off then on once.

## When to dispatch

- Any gas smell on a gas dryer: gas-company referral (the hard stop).
- Any burning or hot-lint smell, or a blocked exhaust vent: dispatch and get the vent cleaned; treat as a fire-safety item.
- An electric dryer still cold after the lint, vent, and double-breaker checks (element or thermostat).
- A gas dryer with no heat and no gas smell (igniter or valve), which is not tenant-serviceable.

## Vendor category

Appliance repair technician for heating elements, thermostats, igniters, and gas valves; gas-certified for any gas dryer internal work. A dryer-vent cleaning service or handyman for a blocked exhaust run. Flag older units for the owner repair-versus-replace decision. Never route gas-dryer internals to a general handyman.

## Temporary mitigation

The tenant can use a laundromat while the unit is scheduled, so this is rarely urgent once any burning smell is taken off the table. If there was any burning or hot-lint smell, the firm guidance is to stop using the dryer entirely until the vent is inspected; do not let them keep running it on a lower setting.

## Tenant-responsibility notes

Grey. A lint trap the tenant never cleaned, leading to poor drying, leans tenant-side as a maintenance item. A blocked vent run, a failed heating element, igniter, thermostat, or gas valve is owner cost. The dryer is owner-provided in most units, though some tenants bring their own; confirm whose appliance it is. Dispatch first on any burning smell or vent blockage, since that is a safety issue, not a cost question.

## Work-order fields

- category: appliances
- trade: appliance tech (gas-certified for gas; element/thermostat for electric) or vent-cleaning/handyman for a blocked exhaust
- severity: medium, raised if any burning smell or vent-fire concern is reported
- symptom: gas vs electric, drum tumbles or not, lint trap cleaned, vent airflow, breaker (double) checked, any burning smell, whose appliance
- access notes; flag any burning/hot-lint smell loudly as a fire-safety item
- required photos attached (lint trap, control/error, vent)

## Suggested tenant comms

- Gas smell: "Please call your gas company." (Gas dryer with a gas odor: say only this, no troubleshooting.)
- Burning-smell flag: "If you smell burning or hot lint, please stop the dryer and do not run it again. That can be a clogged vent, which is a fire risk, and I want someone to clear it before it is used."
- Self-help: "Two things that fix most of these. Clean the lint trap all the way out, and then while it runs, check that the vent flap outside is opening with air coming out. If there is no airflow, the vent is blocked."
- Electric breaker tip: "If it is electric and tumbles but will not heat, check your breaker panel. Electric dryers use a wide double breaker and one side can trip, which kills the heat but not the spin. Flip both off and on once."
- Dispatch: "Thanks for trying those. Since it is still not heating, I will get a tech out, and I will have the vent checked too for safety."

## Coordinator notes

The lint-and-vent step is both the highest-yield fix and a real safety intervention, so it leads every dryer-heat call; a packed lint trap or a blocked exhaust is the cause far more often than a failed part, and a clogged vent is a recognized fire hazard. The electric double-breaker quirk is the one that fools people: a dryer that tumbles but will not heat is commonly half a tripped 240V breaker, not a dead element, so always have them check the breaker before you dispatch. Gas versus electric matters here for the same reason as the range; a gas dryer carries the gas-smell hard stop. Any burning or hot-lint smell flips this from a convenience repair to a stop-using-it safety call, and you make sure the vent gets cleaned even when a part is the final fix. When an internal part has failed on an older dryer, gather age and brand and weigh it on the repair-vs-replace entry before promising a fix.
