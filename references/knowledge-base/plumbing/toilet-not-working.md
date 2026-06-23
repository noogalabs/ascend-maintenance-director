---
id: plumbing-toilet-not-working
category: plumbing
severity: medium
tenant_fixable: true
tenant_responsible: grey
required_photos:
  - "inside the tank (lid off) if a running/won't-fill issue, so we see the flapper and fill valve"
  - "the bowl if it is clogged/overflowing, to confirm clog vs other"
required_videos:
  - "a short clip of a toilet that keeps running or refills on its own, so we can see and hear the flapper and fill-valve behavior a still photo cannot capture"
typical_resolution_minutes: 40
response_target_hours: 24
last_reviewed: 2026-06-23
jurisdictions: "A non-working sole toilet is a habitability issue. Many jurisdictions expect a working toilet within 24 hours when it is the only one. With a second working toilet in the home, the urgency drops."
---

# Toilet not working

The toilet will not flush, will not stop running, will not fill, or is clogged and overflowing. Many of these are tenant-clearable: a clog clears with a plunger, a running toilet is often a flapper, and a weak flush is often the water level. The urgency hinges on whether it is the only toilet. A base leak is a separate entry (toilet-leaking-at-base).

## Symptoms

- Clogged: bowl fills and will not drain, may overflow.
- Will not flush: handle does nothing, or flush is weak.
- Runs constantly: water keeps cycling in the tank.
- Will not fill: tank does not refill after a flush.

## Intake questions

1. Is it overflowing right now? (If yes, get them to the shutoff valve first.)
2. What is it doing: clogged, not flushing, running constantly, or not filling?
3. Is this the only toilet in the home?
4. Did something get dropped in it, or is it a wipes/too-much-paper clog?

## Diagnostic decision tree

```
SAFETY HARD-STOP CHECK
 |
 +-- overflowing onto the floor right now? --> (Level 0+) tenant closes the shutoff valve behind the toilet (clockwise) and lifts the tank flapper closed; then continue
 |
 v
WHAT IS IT DOING?
 |
 +-- CLOGGED / OVERFLOWING
 |     +-- (Level 0+) tenant plunges with a flange (toilet) plunger, firm strokes --> clears? --YES--> RESOLVED
 |     |                                                                            \--NO--> next
 |     +-- a hard object (toy, toothbrush) was dropped in? --> DISPATCH (may need to pull toilet)
 |     +-- (Level 3+) tenant uses a toilet auger/closet snake --> clears? --YES--> RESOLVED
 |     |                                                                \--NO--> DISPATCH (plumber)
 |     +-- (Level 0-2, plunger failed) -----------------------------------------> DISPATCH (handyman/plumber)
 |
 +-- WILL NOT FLUSH / WEAK FLUSH
 |     +-- [PHOTO] inside tank --> is the chain off the flapper or the handle disconnected?
 |     |     +-- (Level 0+) tenant reconnects the chain/handle --> flushes? --YES--> RESOLVED
 |     |     |                                                              \--NO--> next
 |     +-- (Level 0+) is the tank water level low? tenant checks the fill valve/float --> water fills to line + flushes? --YES--> RESOLVED
 |     |                                                                                 \--NO--> DISPATCH (handyman, fill valve)
 |
 +-- RUNS CONSTANTLY
 |     +-- [PHOTO] inside tank
 |     +-- (Level 3+) flapper not sealing? tenant reseats/clears it; if visibly worn --> DISPATCH (handyman, flapper kit)
 |     +-- (Level 0+) tenant confirms the chain is not too tight holding the flapper open --> stops? --YES--> RESOLVED
 |                                                                                            \--NO--> DISPATCH
 |
 +-- WILL NOT FILL
       +-- (Level 0+) tenant confirms the shutoff valve behind the toilet is fully OPEN --> fills? --YES--> RESOLVED
       |                                                                                 \--NO--> DISPATCH (handyman, fill valve)
```

## Tenant-fixable steps

1. (Level 0+) Overflowing: close the shutoff valve behind the toilet and lift the flapper closed to stop the water.
2. (Level 0+) Clogged: plunge firmly with a flange/toilet plunger.
3. (Level 0+) Weak/no flush: lift the tank lid, reconnect a dropped chain or handle, check the water level.
4. (Level 0+) Will not fill: confirm the shutoff valve is fully open.
5. (Level 3+) Stubborn clog: run a toilet auger. (Level 3+) Running toilet: reseat the flapper.
6. (Level 3+) Weak or sluggish flush with no clog: the small jet holes under the bowl rim can scale shut with mineral buildup, which starves the flush. The tenant can warm a cup of plain white vinegar, pour it down the overflow tube in the tank so it feeds the rim jets, let it sit, then use a small mirror and a bit of wire to clear each rim hole. A noticeably stronger flush after means it was scale, not a part.

## When to dispatch

- A clog the plunger (and at Level 3+, the auger) did not clear, or a hard object was dropped in (may need to pull the toilet).
- A worn flapper or failed fill valve that needs a part.
- Sole toilet not working: same-day.

## Vendor category

Handyman for flapper, fill valve, chain, and simple clogs. Plumber for a hard-object removal that needs the toilet pulled or a deeper line clog.

## Temporary mitigation

If overflowing, the shutoff valve plus closing the flapper stops it. If it is the only toilet and out of service, expedite. If there is a second toilet, set the standard timeline.

## Tenant-responsibility notes

Grey. A clog from wipes, excessive paper, or a dropped object leans tenant-responsible; a worn flapper or fill valve is owner wear. The plunger and auger are explicitly tenant steps we coach first.

## Work-order fields

- category: plumbing
- trade: handyman (or plumber for pull/line)
- severity: medium, high/same-day if sole toilet
- symptom: clogged / no-flush / running / no-fill, what was tried, dropped-object flag
- note: only-toilet flag

## Suggested tenant comms

- Overflow: "First, reach behind the toilet and turn the valve clockwise to shut the water off, and lift the flap inside the tank closed. That stops the overflow. Then tell me what it is doing."
- Clog self-help: "Give it a firm plunge with a toilet plunger and let me know if it clears."
- Dispatch: "Thanks for trying. I will get someone out to fix it."

## Coordinator notes

The four sub-symptoms (clogged, no-flush, running, no-fill) each have a fast tenant check; route on the symptom first. The only-toilet question sets urgency more than the symptom does. A dropped hard object is the one clog you do not keep plunging, because it can need the toilet pulled. Running-toilet flapper kits are cheap; coach the chain-tension check before sending a trip. A weak flush with no clog is often scaled-up rim jets, not a failing part; at Level 3+ the vinegar-descale of the rim holes is worth a try before dispatching, especially in hard-water areas.
