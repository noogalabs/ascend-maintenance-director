---
id: electrical-outlet-not-working
category: electrical
severity: medium
tenant_fixable: true
tenant_responsible: false
required_photos:
  - "the dead outlet and the wall around it, so we can spot scorch marks, melting, or discoloration before anyone touches it"
  - "the breaker panel with the door open, so we can read which breakers are tripped or mislabeled"
  - "the front of any nearby GFCI outlet (the kind with TEST and RESET buttons), so we know where the reset point is"
typical_resolution_minutes: 20
response_target_hours: 24
last_reviewed: 2026-06-23
jurisdictions: "A single dead outlet is rarely a habitability issue on its own. If the dead circuit takes out heat, refrigeration, or medical equipment, treat it on the habitability window for that loss, not for the outlet."
---

# Outlet not working

One or more outlets have no power. The vast majority of these are a tripped GFCI or a tripped breaker, both of which a tenant can safely reset. The hard rule for this entry: a reset is the ONLY electrical action a tenant ever takes, and any sign of heat, burning, sparking, or scorching ends troubleshooting immediately and sends a licensed electrician.

## Symptoms

- A plug or charger gets no power at one or more outlets.
- A whole wall or room of outlets is dead at once.
- A bathroom, kitchen, garage, or outdoor outlet stopped working (these are usually GFCI-protected and are the most common case).
- Look-alike to route elsewhere: if a light fixture or switch is the thing not working, use the light-fixture-or-switch-not-working entry. If multiple circuits are dead or a breaker keeps tripping, use the partial-power-loss / breaker-tripping entry.

## Intake questions

Ask one at a time. Lead with safety.

1. Is there any burning smell, any buzzing or sparking, or is the outlet or wall warm or discolored to the touch?
2. Is it one outlet, or several outlets in the same room or wall?
3. Is the dead outlet in a bathroom, kitchen, garage, basement, or outside?
4. Is anything important plugged into that circuit right now, like a fridge, a heater, or medical equipment?

## Diagnostic decision tree

```
SAFETY HARD-STOP CHECK (always first)
 |
 +-- burning smell / smoke? -----------------> tenant stops using it, does NOT touch; DISPATCH emergency (licensed electrician)
 +-- sparking / buzzing / crackling? --------> tenant stops using it, does NOT touch; DISPATCH emergency (licensed electrician)
 +-- outlet or wall WARM / HOT / discolored
 |     / scorch marks / melted plastic? -----> [PHOTO] from a safe distance; tenant does NOT touch; DISPATCH emergency
 +-- water at or near the outlet? -----------> tenant keeps clear; DISPATCH emergency
 |
 v  (none present)
 [PHOTO] of the outlet and surrounding wall  --> any scorch/melt/discoloration visible? --YES--> DISPATCH emergency
 |
 v  (clean)
IS A DEVICE THE PROBLEM, OR THE OUTLET?
 |
 +-- (Level 0+) tenant plugs a known-good device (phone charger, lamp) into the dead outlet
 |     |
 |     +-- it works --> the original device was the issue --> RESOLVED (not a property problem)
 |     +-- still dead --> continue
 |
 v
GFCI CHECK (the single highest-yield step)
 |
 +-- (Level 0+) is this a bathroom/kitchen/garage/basement/outdoor outlet,
 |   or is there a GFCI outlet (TEST/RESET buttons) anywhere nearby on the same wall or area?
 |     |
 |     +-- YES --> tenant presses RESET firmly on every GFCI outlet they can find
 |     |             |
 |     |             +-- power restored? --YES--> RESOLVED
 |     |             +-- RESET button will not stay in / pops right back out --> DISPATCH (electrician); do not force it
 |     |             +-- no change --> continue
 |     +-- NO GFCI found --> continue
 |
 v
BREAKER CHECK
 |
 +-- (Level 0+) [PHOTO] of the open panel; tenant looks for a breaker that is OFF or sitting in the middle
 |     |
 |     +-- found a tripped breaker --> tenant flips it fully OFF, then fully ON
 |     |     |
 |     |     +-- power restored and it STAYS on --> RESOLVED
 |     |     +-- it trips again immediately --> see partial-power-loss / breaker-tripping entry; DISPATCH (electrician)
 |     +-- no tripped breaker, all look normal --> continue
 |
 v
NO PROGRESS
 |
 +-- (Level 0-2) -----------------------------> DISPATCH (handyman or electrician per scope)
 +-- (Level 3+) one careful re-check of GFCI + breaker already done, still dead --> DISPATCH (electrician)
```

Never tell a tenant to remove an outlet cover, pull a receptacle, or check wiring. The only safe tenant actions are pressing a GFCI reset and flipping a breaker. Everything past that is a vendor.

## Tenant-fixable steps

1. (Level 0+) Plug a phone charger or lamp you know works into the dead outlet, to rule out a bad device.
2. (Level 0+) Find every GFCI outlet nearby (the ones with TEST and RESET buttons, usually in bathrooms, the kitchen, the garage, the basement, or outside) and press RESET firmly on each. One tripped GFCI commonly kills several outlets downstream of it.
3. (Level 0+) Open the breaker panel door and look for a breaker that is off or sitting halfway. Flip it all the way off, then all the way on. Do this once.
4. Stop here. If none of that restores power, it is a vendor.

## When to dispatch

- Any burning smell, smoke, sparking, buzzing, warmth, discoloration, or scorch mark: dispatch a licensed electrician immediately and tell the tenant not to touch the outlet.
- A GFCI RESET that will not stay in, or a breaker that trips again the moment it is reset.
- Reset and breaker flip both done with no power restored.
- Running at Level 0 to 2: dispatch after the basic GFCI and breaker checks rather than pushing further.

## Vendor category

Handyman is fine for a confirmed single dead outlet with no heat or burning signs (commonly a worn receptacle). Any heat, scorching, sparking, multi-circuit involvement, or a breaker that re-trips goes to a licensed electrician. When in doubt on electrical, route to the electrician; this is the one trade where we do not gamble on a handyman.

## Temporary mitigation

If the dead circuit is feeding a fridge or freezer, have the tenant run an extension cord from a known-good outlet on a different circuit so food is not lost while the vendor is scheduled. If anything on the outlet felt warm or smelled hot, tell the tenant to leave it unplugged and untouched.

## Tenant-responsibility notes

Owner cost. House wiring and outlets are the owner's responsibility. The only tenant-side angle is if their own appliance caused the trip, which the device-swap step usually reveals. Dispatch first; do not delay an electrical safety concern to discuss cost.

## Work-order fields

- category: electrical
- trade: handyman (clean single dead outlet) or electrician (any heat/scorch/spark, multi-circuit, re-tripping)
- severity: medium, or emergency if any burning/heat/spark sign is present
- symptom: how many outlets, which room, GFCI reset tried, breaker flip tried, results
- access notes, and a clear flag if the tenant reported any heat or smell so the vendor treats it as a hazard call
- required photos attached (outlet, wall, panel)

## Suggested tenant comms

- Safety stop: "Do not touch that outlet again. Please unplug anything in it if you can do so safely, and leave it alone. I am getting someone out to look at it as a safety issue."
- Photo ask: "Can you send me a photo of the outlet and the wall around it, and a photo of your breaker panel with the door open?"
- Self-help: "Two quick things to try. Press the RESET button on any outlet nearby that has little TEST and RESET buttons, especially in bathrooms, the kitchen, or the garage. Then check your breaker panel for a switch that is off or halfway, and flip it fully off and back on. Let me know if power comes back."
- Dispatch: "Thanks for trying those. Since it is still dead, I am sending someone out to fix it."

## Coordinator notes

The GFCI reset is the single highest-yield fix in the whole electrical category, and tenants almost never think to check a GFCI in a different room than the dead outlet. Always ask them to hunt down every GFCI on that side of the home, not just the one nearest the dead plug. The trap is treating "warm outlet" as minor: warmth at a receptacle means heat building at a connection, which is a fire path, so it is an immediate electrician dispatch, never a reset. If a breaker re-trips after a reset, stop telling the tenant to keep resetting it; that breaker is doing its job and the fault is real.
