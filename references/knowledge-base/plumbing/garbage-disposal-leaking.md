---
id: plumbing-garbage-disposal-leaking
category: plumbing
severity: medium
tenant_fixable: false
tenant_responsible: false
required_photos:
  - "under the sink showing the disposal unit and where water is dripping (top flange, side, or bottom)"
  - "the cabinet floor, so we can see how much water has collected and whether the base is wet"
last_reviewed: 2026-06-23
jurisdictions: "Not a habitability issue. A leaking disposal can rot the cabinet base and warp the floor, so it should not sit for long."
typical_resolution_minutes: 60
response_target_hours: 48
---

# Garbage disposal leaking

The disposal is leaking water under the sink. The leak point tells us almost everything: a top leak is usually the sink flange, a side leak is a drain or dishwasher connection, and a bottom leak from the housing means the internal seal has failed and the unit needs replacing. This is vendor work, not a tenant repair.

## Symptoms

- Water dripping or pooling under the sink, traced to the disposal.
- A leak that appears only when the sink fills or the disposal runs.
- Rust or water staining on the bottom of the disposal canister (bottom-seal failure).

## Intake questions

1. Is water actively pooling in the cabinet right now, and is anything stored under there getting wet?
2. Where is the water coming from: the top where it meets the sink, the side connections, or the very bottom of the unit?
3. Does it leak all the time, only when running, or only when the sink is full?
4. Is the disposal also not working (humming, dead)? If so, also see garbage-disposal-not-working.

## Diagnostic decision tree

```
SAFETY HARD-STOP CHECK
 |
 +-- water reaching the outlet or wiring under the sink? --> tenant unplugs ONLY if dry to reach; else DISPATCH
 +-- standing water near the disposal's electrical cord? --> do not touch; DISPATCH
 |
 v  (none present)
WHERE IS THE LEAK? ([PHOTO] required)
 |
 +-- TOP (where disposal meets the sink basket) --> sink flange / mounting seal
 |     +-- DISPATCH (handyman/plumber, re-seal or re-mount)
 |
 +-- SIDE (drain pipe or dishwasher hose connection)
 |     +-- (Level 3+) is a hose clamp or slip nut visibly loose? --> tenant hand-tightens slip nut only --> stops? --YES--> RESOLVED
 |     |                                                                                                  \--NO--> DISPATCH
 |     +-- (Level 0-2) --> DISPATCH (handyman, tighten/replace connection)
 |
 +-- BOTTOM (water from the base of the canister)
       +-- internal seal failed; unit is not repairable --> DISPATCH (replace disposal). Tenant: stop using it.
```

A bottom leak means replacement, not repair. Do not schedule a re-seal trip for a bottom leak; it will fail again. Flag the work order for a replacement unit.

## Tenant-fixable steps

There is no safe tenant repair for a leaking disposal beyond one optional check at higher aggressiveness:

1. (Level 3+) If the leak is clearly at a side drain connection and a plastic slip nut is obviously loose, the tenant may hand-tighten that nut. No tools on the unit body, no opening the housing.

Otherwise this is vendor work. Stop using the disposal and the sink until it is fixed.

## When to dispatch

- Any top-flange or bottom-housing leak: dispatch immediately, no tenant fix.
- A side-connection leak that hand-tightening did not stop.
- Bottom leak: dispatch for replacement, not repair.

## Vendor category

Handyman for a flange re-seal or a loose connection. Licensed plumber if the drain plumbing is involved. A bottom-housing leak is a disposal replacement, which a handyman can do.

## Temporary mitigation

Place a bucket under the leak, move stored items out of the cabinet, and stop running the disposal and that sink. Lay a towel to protect the cabinet base.

## Tenant-responsibility notes

Owner cost. A leaking or failed disposal is normal equipment wear. The exception is a leak caused by the tenant putting a foreign object through it that cracked the housing, which is grey and decided from what the vendor finds.

## Work-order fields

- category: plumbing
- trade: handyman (or plumber if drain plumbing)
- severity: medium
- symptom: leak location (top / side / bottom), running-only vs constant, replacement-vs-repair flag for bottom leaks
- note: whether the disposal also fails to run

## Suggested tenant comms

- Photo ask: "Can you send a photo under the sink showing where the water is dripping from on the disposal, the top, the side, or the very bottom?"
- Bottom leak: "That is coming from inside the unit, which means it needs to be replaced. Please stop using the disposal and that sink, and I will get someone out to swap it."
- Mitigation: "Put a bucket under it and move anything stored under there so it stays dry until the tech arrives."

## Coordinator notes

The leak-point photo decides repair vs replace before anyone rolls a truck. Bottom-of-canister water is the unmistakable replacement signal: the internal seal cannot be fixed, so do not waste a re-seal trip. A side leak that started right after a dishwasher install is often a loose dishwasher drain connection, an easy handyman fix.
