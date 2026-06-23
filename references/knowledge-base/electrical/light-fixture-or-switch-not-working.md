---
id: electrical-light-fixture-or-switch-not-working
category: electrical
severity: low
tenant_fixable: true
tenant_responsible: grey
required_photos:
  - "the fixture or switch that is not working, so we can confirm it is a light and not an outlet problem"
  - "any scorching, browning, or melting at the switch plate or fixture, so we can catch a hazard before anyone touches it"
  - "the bulb area if accessible, so we can confirm bulb type and whether it is a tenant-replaceable bulb"
typical_resolution_minutes: 20
response_target_hours: 48
last_reviewed: 2026-06-23
jurisdictions: "A single non-working light is rarely habitability-related. If the only light source in a bathroom or a windowless room is out, treat it with more urgency than a decorative fixture."
---

# Light fixture or switch not working

A light or a switch stopped working. The first split is whether this is a dead bulb (tenant replaceable) or a dead fixture or switch (a vendor). A warm, browned, or scorched switch or fixture is a safety stop and goes to an electrician, never a bulb swap.

## Symptoms

- A light will not turn on, or flickers and dies (for steady flickering across the home, use the flickering-lights entry).
- A switch does nothing, feels loose, or makes a clicking or crackling sound.
- A switch plate is warm, browned, or discolored.
- Look-alike to route elsewhere: if the dead thing is an outlet rather than a light, use the outlet-not-working entry. If a ceiling fan stopped, the fan motor side is closer to appliances, but a fan light follows this entry.

## Intake questions

1. Is the switch or fixture warm to the touch, browned, or does it crackle or buzz?
2. Is it just this one light, or are several lights or outlets out together?
3. Is it a screw-in bulb you could reach and replace, or a sealed or hardwired fixture?
4. Did it ever flicker or smell hot before it stopped?

## Diagnostic decision tree

```
SAFETY HARD-STOP CHECK (always first)
 |
 +-- burning smell at the switch/fixture? ---> tenant stops using it, does NOT touch; DISPATCH emergency (electrician)
 +-- switch warm / browned / crackling /
 |     buzzing / scorch marks? --------------> [PHOTO]; tenant leaves switch OFF, does NOT touch; DISPATCH emergency
 +-- sparking when toggled? -----------------> tenant leaves it off; DISPATCH emergency
 |
 v  (none present)
ONE LIGHT, OR MANY THINGS?
 |
 +-- several lights AND/OR outlets dead together --> see partial-power-loss / breaker-tripping entry
 |
 v  (just this one fixture)
IS IT THE BULB?
 |
 +-- (Level 0+) is it a reachable screw-in or pin bulb the tenant can replace?
 |     |
 |     +-- YES --> tenant replaces with a known-good bulb of the correct type
 |     |     |
 |     |     +-- light works --> RESOLVED (bulb)
 |     |     +-- still dead --> continue
 |     +-- NO (sealed, high, hardwired, special fixture) --> continue
 |
 v
IS THE BREAKER / SWITCH THE PROBLEM?
 |
 +-- (Level 0+) tenant checks the breaker panel for a tripped breaker; flips it off then on once
 |     |
 |     +-- light restored --> RESOLVED
 |     +-- no tripped breaker / no change --> continue
 |
 +-- (Level 3+) is this fixture on a wall switch that controls a switched outlet or a second switch
 |     (three-way)? tenant confirms the other switch position --> light works in some position? --YES--> RESOLVED
 |     |                                                                                          \--NO--> continue
 |
 v
NO PROGRESS
 |
 +-- (Level 0-2) -----------------------------> DISPATCH (handyman)
 +-- (Level 3+) bulb + breaker + switch-position checked, still dead --> DISPATCH (handyman, or electrician if switch suspect)
```

The tenant never opens a switch plate or fixture canopy. Bulb replacement and a breaker check are the limit.

## Tenant-fixable steps

1. (Level 0+) If the bulb is reachable and a standard screw-in or pin type, replace it with a bulb you know works and that matches the fixture type and wattage.
2. (Level 0+) Check the breaker panel for a tripped breaker and flip it off then on once.
3. (Level 3+) If the fixture is controlled by more than one switch (a hallway or stairway light) or a switched outlet, try every switch position and check that any wall-switch-controlled outlet is on.
4. Stop there. A dead fixture or a switch that does nothing after these checks is a vendor.

## When to dispatch

- Any warmth, browning, crackle, buzz, spark, or burning smell at a switch or fixture: electrician, do not touch.
- A reachable bulb was replaced and the light is still dead.
- A sealed, high, or hardwired fixture that needs a ladder or wiring work.
- A switch that does nothing, feels loose, or clicks without working after the breaker check.

## Vendor category

Handyman for a standard dead fixture or a simple switch replacement with no heat signs. Licensed electrician if the switch or fixture is warm, browned, sparking, or if the fault is in the wiring rather than the device. As always on electrical, when the symptom hints at heat or arcing, choose the electrician.

## Temporary mitigation

If a primary room light is out, suggest a plug-in lamp on a working outlet so the room is usable while the fixture is scheduled. If a switch felt warm or smelled hot, have the tenant leave that switch off entirely until the vendor arrives.

## Tenant-responsibility notes

Grey, and it hinges on the bulb-versus-fixture split. A burned-out standard bulb in a reachable fixture is commonly a tenant item, like replacing a smoke detector battery. The fixture, the switch, and the wiring are owner cost. Specialty bulbs and any bulb in a fixture the tenant cannot safely reach lean owner. Decide cost from what the vendor finds; never make a habitability-adjacent light (a sole bathroom light) wait on the cost question.

## Work-order fields

- category: electrical
- trade: handyman (standard fixture/switch) or electrician (heat/arc/wiring suspected)
- severity: low, or higher if it is the only light in a windowless space, emergency if any heat/arc sign
- symptom: bulb replaced or not, breaker checked, switch behavior, single vs multiple, any prior flicker or smell
- access notes, fixture height/type, and a hazard flag if any heat or smell was reported
- required photos attached (fixture/switch, any scorching, bulb area)

## Suggested tenant comms

- Safety stop: "If that switch is warm or smells hot, please leave it off and do not use it. I am treating it as a safety issue and getting someone out."
- Bulb check: "First, if you can safely reach the bulb, try swapping in one you know works. A lot of these turn out to be just the bulb. Let me know either way."
- Self-help: "Also peek at your breaker panel for a switch that is off or halfway, and flip it fully off and on once. And if this light has a second switch somewhere, try that one too."
- Dispatch: "Thanks for checking. Since it is still out, I will get someone out to repair the fixture."

## Coordinator notes

The bulb-versus-fixture split is the whole call, and the cheapest fix in the entire skill is a tenant swapping a bulb, so always offer it first when the bulb is reachable. The trap is a tenant calling a "dead light" when the real issue is a switched outlet they did not know was switched, or a three-way switch in the wrong position; the Level 3 switch-position check catches both. A warm or browned switch plate is the one in this entry that flips it from a low handyman job to an immediate electrician call; arcing inside a switch is a fire path, and browning at the plate is the visible tell.
