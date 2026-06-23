---
id: electrical-flickering-lights
category: electrical
severity: high
tenant_fixable: true
tenant_responsible: false
required_photos:
  - "the flickering fixture, so we can confirm bulb type and whether it is one light or many"
  - "the breaker panel with the door open, so we can read the layout if the flicker is whole-home"
  - "any browning, scorching, or warmth at a switch, fixture, or the panel, so we catch an arcing fault before it spreads"
required_videos:
  - "a short clip of an intermittent flicker as it happens, so we can see the pattern, one fixture or many, steady dimming or random, that a still photo cannot show"
typical_resolution_minutes: 30
response_target_hours: 24
last_reviewed: 2026-06-23
jurisdictions: "Flickering is usually not a habitability item by itself, but whole-home flicker or dimming tied to a loose connection is a fire risk and is treated with urgency regardless of jurisdiction."
---

# Flickering or dimming lights

Lights flicker, dim, or pulse. The key is scope. One bulb flickering is almost always the bulb or a loose bulb. A whole room or the whole home flickering, or lights that dim hard when an appliance kicks on, can be a loose or failing connection, which is an arcing fire risk and a licensed electrician call. Any browning, warmth, or burning smell anywhere is an immediate stop.

## Symptoms

- One bulb flickers, buzzes, or pulses.
- A whole room or the whole home flickers or dims at once.
- Lights dim hard when the AC, fridge, microwave, or a heater turns on.
- Lights flicker along with a buzzing sound from a switch, fixture, or the panel.
- Look-alike to route elsewhere: a light that is fully dead, not flickering, belongs in the light-fixture-or-switch-not-working entry. A breaker that trips belongs in the partial-power-loss / breaker-tripping entry.

## Intake questions

1. Is there any burning smell, any buzzing, or is any switch, fixture, or the panel warm or browned?
2. Is it one light, one room, or the whole home that flickers?
3. Does the flicker or dimming happen right when a big appliance turns on (AC, fridge, microwave)?
4. Is it a dimmer-switch light, and did the flicker start after a new bulb went in?

## Diagnostic decision tree

```
SAFETY HARD-STOP CHECK (always first)
 |
 +-- burning smell anywhere? ----------------> tenant stops using affected circuit; DISPATCH emergency (electrician)
 +-- buzzing + warmth/browning at a switch,
 |     fixture, OR the panel? ---------------> [PHOTO]; tenant does NOT touch; DISPATCH emergency (electrician)
 +-- whole-home flicker WITH any scorch/heat
 |     smell? ------------------------------> tenant keeps clear of panel; DISPATCH emergency
 |
 v  (none present)
SCOPE OF THE FLICKER
 |
 +-- ONE BULB / ONE FIXTURE flickers
 |     |
 |     +-- (Level 0+) tenant reseats/tightens the bulb, or replaces it with a known-good correct bulb
 |     |     |
 |     |     +-- flicker stops --> RESOLVED (bulb)
 |     |     +-- it is a dimmer with an LED bulb that flickers --> (Level 3+) try a dimmer-rated LED or another bulb
 |     |     |     |
 |     |     |     +-- stops --> RESOLVED (bulb/dimmer compatibility)
 |     |     |     +-- still flickers --> DISPATCH (handyman/electrician)
 |     |     +-- still flickers with a good bulb --> DISPATCH (electrician; fixture or switch)
 |     |
 +-- ONE ROOM flickers
 |     |
 |     +-- (Level 0+) tenant checks the breaker for that area; reseats bulbs in that room
 |     |     |
 |     |     +-- resolved --> RESOLVED
 |     |     +-- room still flickers --> DISPATCH (electrician; likely loose connection on that circuit)
 |     |
 +-- WHOLE HOME flickers / dims hard when an appliance starts
 |     |
 |     +-- this is a connection/service-level concern --> DISPATCH (electrician) PROMPTLY. Not tenant-fixable.
 |           (advise reporting to the power company too if the street/meter may be involved)
 |
 v
NO PROGRESS
 |
 +-- (Level 0-2) -----------------------------> DISPATCH (electrician)
 +-- (Level 3+) bulb + dimmer + breaker checked, still flickering --> DISPATCH (electrician)
```

Whole-home flicker is never a tenant fix and is treated promptly because a loose service or panel connection arcs and heats.

## Tenant-fixable steps

1. (Level 0+) For a single flickering bulb, tighten or reseat it, then replace it with a known-good bulb of the correct type.
2. (Level 0+) For a flickering dimmer light, confirm the bulb is a dimmer-rated LED; many flickers are just a non-dimmable LED on a dimmer.
3. (Level 0+) For one room flickering, check the breaker for that area and reseat the bulbs in that room.
4. Stop there. Whole-home flicker, a buzzing switch, or any browning or warmth is a vendor and a safety concern, not something to keep poking at.

## When to dispatch

- Whole-home or whole-room flicker, or hard dimming when an appliance starts.
- Any buzzing combined with warmth or browning at a switch, fixture, or panel: immediate electrician, do not touch.
- A single fixture that still flickers with a known-good correct bulb.
- Any burning smell: emergency, stop using the circuit.

## Vendor category

Licensed electrician for room-wide or whole-home flicker, any buzzing connection, or any heat sign; loose connections arc and are a fire risk that needs a licensed hand. Handyman is acceptable only for a confirmed single fixture or a worn dimmer with no heat, and even then an electrician is the safer default for flicker.

## Temporary mitigation

For a single bad fixture, a tenant can use a lamp on a healthy outlet. For whole-home flicker, advise minimizing use of large appliances until the electrician arrives, and prioritize the dispatch; do not treat whole-home flicker as something to live with for days. If any heat or smell is present, the affected circuit should be left off.

## Tenant-responsibility notes

Owner cost. Wiring, fixtures, switches, and the panel are the owner's. The one tenant-side angle is a wrong or non-dimmable bulb on a dimmer, which the bulb steps reveal and which is a simple bulb swap. Dispatch first on anything room-wide or warm.

## Work-order fields

- category: electrical
- trade: electrician (room/whole-home, any heat or buzz) or handyman (single fixture, no heat)
- severity: high for room/whole-home flicker, emergency if any heat or burning sign, low for a single-bulb flicker fixed by a swap
- symptom: scope (one bulb/room/whole home), appliance correlation, dimmer involved, bulb swap result, any buzz or browning
- access notes, and a hazard flag if any warmth, buzz, or smell was reported
- required photos attached (fixture, panel, any browning)

## Suggested tenant comms

- Safety stop: "If you smell anything hot or see browning at a switch or your panel, please stop using that part of the home and do not touch it. I am sending an electrician out as a safety issue."
- Scope check: "Is it just one light flickering, or does a whole room or the whole house flicker, especially when something like the AC or fridge kicks on?"
- Self-help: "If it is one bulb, try tightening it or swapping in a bulb you know works. If it is on a dimmer, make sure the bulb is a dimmable LED, since that is a common cause."
- Dispatch: "Thanks. Flickering across the home points to a connection that needs a licensed electrician, so I am getting one out promptly."

## Coordinator notes

Scope is the whole triage: one bulb is almost always the bulb, whole-home flicker is a connection problem and a fire-risk dispatch. The appliance-correlation question is the tell for a loose neutral or an undersized service, both of which are electrician work, so always ask whether the dimming tracks a big appliance starting. The dimmer-LED mismatch is the most common nuisance flicker and the cheapest fix, so check it early on single lights. The trap is letting a tenant normalize whole-home flicker as "the lights just do that"; that flicker is heat building at a bad connection, and it does not get better on its own.
