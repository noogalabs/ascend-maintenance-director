---
id: plumbing-faucet-leaking
category: plumbing
severity: low
tenant_fixable: false
tenant_responsible: false
required_photos:
  - "the faucet, so we can tell handle/spout type and single vs double handle"
  - "where the leak is coming from (spout drip, handle base, or under the deck), so we pick the right cartridge or washer"
typical_resolution_minutes: 40
response_target_hours: 72
last_reviewed: 2026-06-23
jurisdictions: "Not a habitability issue on its own. A steady leak still wastes water and can stain or rot a countertop, so do not let it sit indefinitely."
---

# Leaking faucet

A faucet drips or seeps. This is almost always a worn cartridge, washer, or O-ring. It is not an emergency, but a steady drip wastes water and can damage the cabinet or counter over time. Distinguish a faucet leak (at the fixture) from a supply-line leak (under the sink) which is the leak-under-sink entry.

## Symptoms

- Spout drips after the handle is fully off.
- Water seeps from around the base of the handle when running.
- Water collects under the faucet deck or at the base where it meets the counter.
- Note: water pooling inside the cabinet is a supply-line or drain issue, see leak-under-sink.

## Intake questions

1. Is the drip from the spout, from around the handle, or from where the faucet meets the counter?
2. Is it a slow drip or a steady stream?
3. Single handle or two separate hot/cold handles?
4. Is there any water inside the cabinet below? (If yes, route to leak-under-sink.)

## Diagnostic decision tree

```
SAFETY HARD-STOP CHECK
 |
 +-- water reaching an outlet, light, or anything electrical? --> tenant kills the spot, avoids contact; DISPATCH
 |
 v  (none present)
WHERE IS THE LEAK?
 |
 +-- inside the cabinet / under the sink --> route to leak-under-sink entry
 |
 +-- AT THE FAUCET
       |
       +-- [PHOTO] of the faucet + the leak point
       |
       +-- (Level 0+) confirm the handle is fully OFF and not stuck part-open --> stops? --YES--> RESOLVED
       |                                                                         \--NO--> next
       |
       +-- drip is slow, no cabinet water?
       |     |
       |     +-- YES --> schedule routine; DISPATCH (handyman, cartridge/washer)
       |     +-- NO  --> next
       |
       +-- steady stream OR worsening?
             |
             +-- (Level 0+) tenant closes the supply shutoff valve under the sink to stop waste --> DISPATCH (handyman/plumber)
```

We do not have the tenant disassemble the faucet. Cartridge and washer work needs the right replacement part matched to the faucet, which is a vendor task.

## Tenant-fixable steps

1. (Level 0+) Confirm the handle is pushed fully to off; a handle left slightly open mimics a leak.
2. (Level 0+) If it is a steady stream, close the shutoff valve under the sink to stop the waste until the vendor comes. This is a damage-control step, not a repair.

There is no deeper tenant repair here. Matching and swapping a cartridge or washer is vendor work.

## When to dispatch

- Any confirmed drip or seep that is not just a handle left part-open: schedule a handyman.
- A steady stream that will not stop: have the tenant close the supply valve, then dispatch.
- Water entering the cabinet: reroute to leak-under-sink (different fix).

## Vendor category

Handyman for a standard cartridge, washer, or O-ring swap. Licensed plumber only if the leak is at the supply connection, the valve body, or inside the wall.

## Temporary mitigation

Close the under-sink shutoff valve to stop a steady leak. For a slow spout drip, a bowl in the sink and the routine timeline is fine.

## Tenant-responsibility notes

Owner cost. Normal wear of a cartridge or washer is the owner's. The exception is visible tenant damage (a cracked handle from force), which is grey. Photos at intake settle this.

## Work-order fields

- category: plumbing
- trade: handyman
- severity: low (or medium if steady stream / water damage risk)
- symptom: leak location (spout / handle / base), single vs double handle, drip vs stream
- bring: assorted cartridges/washers for the faucet type shown in the photo

## Suggested tenant comms

- Photo ask: "Can you send a photo of the faucet and point out where the water is coming from, the spout or the handle?"
- Steady leak: "Go ahead and turn the small valve under the sink clockwise to shut the water off to that faucet for now. I will get someone out to fix it."
- Routine: "Got it, that is a worn part inside the faucet. It is not urgent, I will schedule someone to swap it."

## Coordinator notes

The leak-location photo is what lets the vendor arrive with the right cartridge instead of guessing. A double-handle faucet leaking from one side narrows it to that side's stem. Watch for the tenant who calls a worn part a "broken faucet" and a different tenant who calls real cabinet flooding a "drip." The cabinet-water question reroutes the second one to a more urgent entry.
