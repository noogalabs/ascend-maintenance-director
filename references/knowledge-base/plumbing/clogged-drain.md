---
id: plumbing-clogged-drain
category: plumbing
severity: medium
tenant_fixable: true
tenant_responsible: grey
required_photos:
  - "the fixture that is draining slow or backed up, so we can confirm sink vs tub vs shower vs floor drain"
  - "any standing water or overflow, so we can size urgency and damage risk"
typical_resolution_minutes: 45
response_target_hours: 48
last_reviewed: 2026-06-23
jurisdictions: "A sole bathroom drain backing up with sewage can become a habitability issue. Treat sewage backup in the only bathroom as same-day."
---

# Clogged or slow drain

A fixture is draining slow or not at all. Most single-fixture clogs are tenant-clearable with a plunger or a hand snake. A clog that hits more than one fixture, or that brings sewage up, is a main-line problem and goes to a vendor.

## Symptoms

- Water pools and drains slowly, or stands and will not drain.
- Gurgling from a nearby drain when another fixture is used.
- A bad smell from the drain.
- More than one fixture backing up at once (this is the main-line tell, not a single-fixture clog).

## Intake questions

1. Is water actively overflowing onto the floor right now?
2. Which fixture is it, and is it the only one affected or are others backing up too?
3. Is it draining slow, or fully stopped?
4. For a toilet specifically, is it the only toilet in the home?

## Diagnostic decision tree

```
SAFETY HARD-STOP CHECK
 |
 +-- sewage backing up into the ONLY bathroom? --> habitability; DISPATCH same-day (plumber)
 +-- active overflow flooding the floor? -------> tenant stops using ALL fixtures; mitigate; DISPATCH
 |
 v  (none present)
HOW MANY FIXTURES?
 |
 +-- MULTIPLE fixtures backing up ----------------> main line / sewer; DISPATCH (plumber). Not tenant-fixable.
 |
 +-- SINGLE fixture
       |
       +-- is it a TOILET? --YES--> see toilet-not-working entry
       |
       +-- SINK / TUB / SHOWER
             |
             +-- [PHOTO] of the fixture
             |
             +-- visible hair / debris at the drain opening?
             |     |
             |     +-- YES (Level 0+) --> tenant removes visible debris by hand/gloves --> drains? --YES--> RESOLVED
             |     |                                                                      \--NO--> next step
             |     +-- NO --> next step
             |
             +-- (Level 0+) tenant plunges the fixture (cover overflow hole) --> clears? --YES--> RESOLVED
             |                                                                  \--NO--> next step
             |
             +-- (Level 3+) tenant runs a hand snake / drain auger a few feet --> clears? --YES--> RESOLVED
             |                                                                   \--NO--> DISPATCH (plumber/handyman)
             |
             +-- (Level 0-2, no progress) -------------------------------------> DISPATCH (plumber/handyman)
```

Do not have the tenant pour chemical drain cleaner. It rarely clears a real clog, it damages older pipes, and it makes the vendor's job hazardous. If the tenant already poured it, tell the vendor before they arrive.

## Tenant-fixable steps

1. (Level 0+) Remove any visible hair or debris from the drain opening by hand with a glove or a bent wire.
2. (Level 0+) Plunge the fixture. For a sink, cover the overflow hole with a wet rag first so the plunger gets suction.
3. (Level 3+) Run a hand-crank drain snake a few feet into the drain to break or pull the clog. Only the small handheld type, never a powered auger.

## When to dispatch

- More than one fixture is affected (main-line clog).
- Sewage is coming up, especially in a sole bathroom (same-day).
- The plunger and, at Level 3+, the hand snake did not clear it.
- Running at Level 0 to 2 with no quick clear: dispatch rather than push deeper troubleshooting.

## Vendor category

Handyman for a simple single-fixture clog. Licensed plumber for a main-line or sewer backup, multi-fixture involvement, or anything that needs to go past the trap.

## Temporary mitigation

Tell the tenant to stop using the affected fixture, and to stop using all fixtures if there is any backup, so they do not push more water into a blocked line. Lay towels to contain standing water.

## Tenant-responsibility notes

Grey. A clog from tenant misuse (grease, wipes, foreign objects, hair buildup) commonly leans tenant-responsible; a main-line or root-intrusion clog is owner cost. Dispatch first, decide cost after, from what the vendor finds. Never delay clearing a sewage backup to argue cost.

## Work-order fields

- category: plumbing
- trade: handyman (single fixture) or plumber (main line)
- severity: medium, or high/same-day for sole-bathroom sewage backup
- symptom: which fixture, single vs multiple, slow vs stopped, sewage present
- access notes and whether chemical cleaner was already used

## Suggested tenant comms

- Photo ask: "Can you send a photo of the drain that is backing up, and let me know if any other sinks or tubs are doing it too?"
- Self-help: "Try plunging it first, and pull out any hair you can see at the opening. Let me know if that clears it."
- Dispatch: "Thanks, that sounds like it is past what a plunger will reach. I am getting someone out to clear it."

## Coordinator notes

The multi-fixture question is the whole diagnosis. One slow sink is a trap clog; two backing up at once is the main line, and you skip straight to a plumber. Always ask whether other fixtures are affected before you send a handyman, or you will pay for a wasted trip. Callback check: if we snaked this same drain recently, it may be a deeper line issue, not a fresh surface clog.
