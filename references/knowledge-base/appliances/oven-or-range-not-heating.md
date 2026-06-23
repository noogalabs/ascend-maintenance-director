---
id: appliances-oven-or-range-not-heating
category: appliances
severity: medium
tenant_fixable: true
tenant_responsible: false
required_photos:
  - "the oven/range control panel, so we can confirm the unit type and any error code shown"
  - "the burner or heating element that is not working, so we can confirm gas vs electric and the element type"
  - "the cord and outlet area or the gas connection area, so we can spot a power or supply problem (no touching)"
typical_resolution_minutes: 30
response_target_hours: 48
last_reviewed: 2026-06-23
jurisdictions: "A non-working oven is usually not a habitability emergency if a working cooktop or other cooking means remains. A complete loss of all cooking ability can rise toward habitability under some leases; treat a total cooking loss with more urgency."
---

# Oven or range not heating

A burner or the oven will not heat. The first and most important split is gas versus electric, because a gas range introduces a gas-smell hard stop that overrides everything else. If the tenant smells gas, the only response is to refer them to their gas company and have them leave; we do not troubleshoot a gas smell.

## Symptoms

- A cooktop burner will not light or will not heat.
- The oven will not reach temperature, or will not turn on at all.
- A gas burner clicks but will not light, or lights unevenly.
- An error code on the display.
- Look-alike to route elsewhere: if the whole kitchen lost power, check the outlet and breaker first using the outlet-not-working or partial-power-loss entries.

## Intake questions

1. Do you smell gas right now, even faintly?
2. Is this a gas range or an electric range, and is it a burner, the oven, or both that will not heat?
3. For a gas burner, does it click when you turn it on, and does anything light?
4. Did the whole kitchen lose power, or is it just this appliance?

## Diagnostic decision tree

```
SAFETY HARD-STOP CHECK (always first)
 |
 +-- GAS SMELL (any, even faint)? -----------> tenant calls their gas company and LEAVES the home.
 |                                              Do NOT troubleshoot. Do NOT have them relight anything.
 |                                              This is a utility referral. Tell tenant: "Please call your gas company."
 +-- burning smell (not gas) / smoke /
 |     sparking from the unit? --------------> tenant stops using it, unplugs if safe; DISPATCH emergency
 +-- a gas burner that will not stop hissing
 |     gas without lighting? ----------------> tenant turns the knob fully OFF, ventilates; if gas odor persists, gas-company referral
 |
 v  (none present)
GAS OR ELECTRIC?
 |
 +-- GAS RANGE
 |     |
 |     +-- cooktop burner clicks but will not light?
 |     |     |
 |     |     +-- (Level 0+) only this burner? tenant checks the burner cap is seated and the ports are not clogged/wet;
 |     |     |     dries and reseats the cap --> lights? --YES--> RESOLVED
 |     |     |                                            \--NO--> DISPATCH (appliance tech)
 |     |     +-- (Level 0+) ALL burners dead + oven dead --> is the range plugged in / breaker on?
 |     |           (gas ranges still need electric for igniters) --> restored? --YES--> RESOLVED
 |     |                                                                    \--NO--> DISPATCH (appliance tech)
 |     |
 |     +-- GAS OVEN will not heat (burners fine) --> igniter/safety valve; not tenant-fixable --> DISPATCH (appliance tech)
 |
 +-- ELECTRIC RANGE
 |     |
 |     +-- one surface element dead?
 |     |     |
 |     |     +-- (Level 0+) coil type: tenant reseats/swaps the coil into a known-good socket --> heats? --YES--> RESOLVED
 |     |     |                                                                                    \--NO--> DISPATCH
 |     |     +-- smooth-top: no tenant fix beyond confirming the right knob --> still dead --> DISPATCH (appliance tech)
 |     |
 |     +-- whole range dead?
 |     |     |
 |     |     +-- (Level 0+) check the breaker (ranges are often a double breaker); flip off then on once
 |     |     |     --> power restored --> RESOLVED
 |     |     |     --> still dead --> DISPATCH (appliance tech; possible feed or control)
 |     |
 |     +-- OVEN will not heat (cooktop fine)?
 |           |
 |           +-- (Level 0+) confirm not in a delay-start/lock/sabbath mode; check the displayed error
 |           |     --> mode cleared, heats --> RESOLVED
 |           +-- (Level 3+) bake element visibly broken/blistered? [PHOTO] --> element failure --> DISPATCH (appliance tech)
 |           +-- no obvious cause --> DISPATCH (appliance tech)
 |
 v
NO PROGRESS
 |
 +-- (Level 0-2) -----------------------------> DISPATCH (appliance tech)
 +-- (Level 3+) safe checks done, still no heat --> DISPATCH (appliance tech)
```

The gas-smell branch is absolute. There is no troubleshooting around a gas smell, no "try relighting it," no property-side mitigation. Refer to the gas company and have the tenant leave.

## Tenant-fixable steps

1. (Level 0+) Gas-smell first: if there is any gas odor, do not troubleshoot. Call the gas company and leave the home.
2. (Level 0+) For a gas burner that clicks but will not light, confirm the burner cap is seated and dry and the ports are not clogged; food spills and a wet cap are common culprits.
3. (Level 0+) For a whole dead range, check the breaker (often a double-width breaker) and flip it off then on once. Gas ranges still need power for their igniters.
4. (Level 0+) For an electric coil element, reseat it or swap it into a socket you know works to tell whether the element or the socket is bad.
5. (Level 0+) For an oven that will not heat, confirm it is not set to delay-start, locked, or a special mode, and read any error code to us.
6. (Level 3+) Note whether an electric bake element is visibly broken or blistered; a clean break is a clear part to order.

## When to dispatch

- Any gas smell: gas-company referral, not a dispatch decision (this is the hard stop).
- A gas oven that will not heat (igniter or safety valve), which is not tenant-serviceable.
- A burner or element that stays dead after the safe checks.
- A whole range still dead after the breaker check.
- Any sparking, non-gas burning smell, or smoke: emergency.

## Vendor category

Appliance repair technician, gas-certified for any gas range igniter, valve, or supply work. Flag for the owner repair-versus-replace decision on older ranges. Never route gas-appliance internal work to a general handyman.

## Temporary mitigation

If only the oven is out but the cooktop works (or vice versa), the tenant has a partial cooking means while the tech is scheduled, so urgency is lower. If all cooking is lost, raise the urgency. For a clicking gas burner, having the tenant simply not use that burner is safe interim guidance. Never suggest a workaround that involves relighting or bypassing a gas safety feature.

## Tenant-responsibility notes

Owner cost. The range is owner-provided equipment. The only tenant-side angle is a fouled burner cap from spills, which is a cleaning step, not a repair. Dispatch first on any heating failure; never delay over cost.

## Work-order fields

- category: appliances
- trade: appliance repair tech (gas-certified for gas units; flag for owner repair-vs-replace)
- severity: medium, higher if all cooking is lost
- symptom: gas vs electric, burner vs oven vs whole unit, clicks/lights, breaker checked, error code, element condition
- access notes; clearly flag if it is a gas unit
- required photos attached (controls/error, element/burner, supply area)

## Suggested tenant comms

- Gas smell: "Please call your gas company." (Say only this for a gas odor. Do not add troubleshooting or extra steps.)
- Type check: "Is this a gas or electric range, and is it a burner, the oven, or the whole thing not heating?"
- Gas burner self-help: "If a gas burner clicks but will not light and there is no gas smell, the cap on the burner is often just shifted or wet. Lift it, dry it, and seat it flat, then try again."
- Electric self-help: "Check your breaker panel; the range is usually on a wide double breaker. Flip it fully off and on once. For a coil element, try moving it to a burner you know works."
- Dispatch: "Thanks. This needs an appliance tech, so I am getting someone out."

## Coordinator notes

Gas versus electric is the first question and it changes everything, because a gas range carries a gas-smell hard stop that overrides all troubleshooting; train yourself to ask it before anything else. The verbatim gas-smell response is "Please call your gas company," with nothing added; resist the urge to layer on extra emergency steps, because the gas utility is the responder. The burner-cap reseat is the cheapest real fix for a clicking gas burner, and tenants rarely think to lift and dry the cap. Remember gas ranges still need electricity for igniters, so a "dead gas range" can be a tripped breaker. Appliance repair is an owner-decision item, so gather age and brand and never promise the repair on the call.
