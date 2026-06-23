---
id: general-smoke-or-co-detector
category: general
severity: high
tenant_fixable: true
tenant_responsible: grey
required_photos:
  - "the detector and its location, so we can confirm smoke vs CO vs combo and battery vs hardwired"
  - "the back of the detector or its date stamp if reachable, so we can check the 10-year expiration"
  - "any sign of soot, heat, or a real source if a real alarm is suspected, so we can flag a fire/CO event"
typical_resolution_minutes: 20
response_target_hours: 24
last_reviewed: 2026-06-23
jurisdictions: "Working smoke and carbon monoxide detectors are a legal habitability requirement in essentially all jurisdictions. A non-working required detector is treated same-day to next-day. A genuine CO alarm is a life-safety emergency everywhere. Reference, not legal advice."
---

# Smoke or CO detector chirping or not working

A detector is chirping, beeping, or not working. The single most important judgment is whether this is a real alarm (a genuine fire or carbon monoxide event, which is a life-safety emergency) or a maintenance chirp (a low battery or an end-of-life detector, which a tenant can usually handle). A steady, loud alarm is treated as real until proven otherwise; the tenant gets out first and asks questions later. A working detector is a legal requirement, so a dead one is never left dead.

## Symptoms

- A single chirp every 30 to 60 seconds (classic low-battery or end-of-life signal).
- A loud, continuous alarm (treat as a real fire or CO event first).
- The detector does nothing when tested, or has no light.
- A detector that keeps alarming for no obvious reason (nuisance or failing unit).
- Look-alike to note: a CO alarm and a smoke alarm sound different and mean very different things; confirm which detector and which sound. A CO alarm with anyone feeling sick is a medical emergency.

## Intake questions

1. Is it a loud, continuous alarm right now, or an occasional single chirp every minute or so?
2. Is anyone feeling dizzy, nauseous, or has a headache (possible carbon monoxide)?
3. Is it a smoke detector, a carbon monoxide detector, or a combination unit?
4. Is it battery-powered, or wired into the home (often with a green or red light)?

## Diagnostic decision tree

```
SAFETY HARD-STOP CHECK (always first)
 |
 +-- LOUD CONTINUOUS ALARM + any sign of
 |     fire (smoke, heat, smell)? -----------> tenant GETS EVERYONE OUT, calls 911 from outside.
 |                                              Do NOT troubleshoot. DISPATCH/notify after life-safety.
 +-- CO ALARM sounding, OR anyone dizzy /
 |     nauseous / headache / drowsy? --------> tenant GETS EVERYONE OUT to fresh air, calls 911,
 |                                              does NOT re-enter. This is a CO emergency. Do NOT troubleshoot.
 +-- continuous alarm, NO clear cause but
 |     occupants fine and outside? ----------> tenant stays out, calls 911 / fire dept to verify before trusting it
 |
 v  (no real-alarm case: it is a CHIRP / dead unit)
CHIRP OR DEAD?
 |
 +-- single CHIRP every ~30-60 seconds
 |     |
 |     +-- (Level 0+) tenant replaces the battery (even hardwired units have a backup battery)
 |     |     --> chirp stops? --YES--> RESOLVED
 |     |                       \--NO--> continue
 |     |
 |     +-- (Level 0+) [PHOTO] the date on the back; is the unit older than ~10 years (end of life)?
 |     |     |
 |     |     +-- YES --> expired detector chirps even with a fresh battery --> DISPATCH (handyman to replace)
 |     |     +-- NO / unknown --> continue
 |     |
 |     +-- (Level 3+) hardwired/interconnected set chirping? tenant confirms it is one unit (the others may be
 |           interconnected and need the bad one identified) --> isolated and battery-swapped, still chirps --> DISPATCH
 |
 +-- DETECTOR DEAD (no test response, no light)
 |     |
 |     +-- (Level 0+) tenant replaces the battery and presses TEST
 |     |     --> it tests/sounds --> RESOLVED
 |     |     --> still dead --> DISPATCH (replace required detector SAME priority, it is mandatory)
 |
 v
NO PROGRESS
 |
 +-- (Level 0-2) -----------------------------> DISPATCH (handyman to replace detector)
 +-- (Level 3+) battery + age + isolation checked, still failing --> DISPATCH (handyman/electrician for hardwired)
```

A real alarm is never troubleshot. The tenant gets out and calls 911. We only enter the maintenance branches once it is clearly a chirp or a confirmed-dead unit with no fire or CO present.

## Tenant-fixable steps

1. (Level 0+) For a loud continuous alarm or any CO alarm, do not troubleshoot. Get everyone out, call 911, and do not re-enter until told it is safe. This is the rule, not the exception.
2. (Level 0+) For a single chirp every minute or so with no alarm, replace the battery; even hardwired detectors have a backup battery that chirps when low.
3. (Level 0+) Check the date stamped on the back. A detector older than about 10 years is at end of life and will keep chirping even with a fresh battery; it needs replacing.
4. (Level 0+) After a battery change, press the TEST button to confirm it sounds.
5. (Level 3+) For an interconnected set where one chirps, help identify the single bad unit so the right one is replaced.

## When to dispatch

- Any real alarm or CO event is a 911 call first; we follow up to inspect and reset after the fire department clears it.
- A chirp that continues after a fresh battery (likely an end-of-life detector).
- A detector that will not respond to TEST after a battery change.
- Any required detector that is dead or missing: replace at high priority, because it is a legal requirement.

## Vendor category

Handyman for replacing a battery-powered or standard detector. Licensed electrician for a hardwired or interconnected detector that needs wiring work. A confirmed fire or CO event is the fire department's call first; our vendor follows to inspect, find a CO source if any, and restore working detectors. A CO source often pulls in an HVAC or gas-appliance technician.

## Temporary mitigation

For a maintenance chirp, a fresh battery silences it immediately while a replacement is scheduled if needed. Never advise removing the battery and leaving the detector dead as a way to stop a chirp; a disabled required detector is both unsafe and a liability, so if a tenant has pulled one, getting a working unit back up is the priority. For a real CO concern, the only mitigation is fresh air and evacuation; there is no in-home workaround.

## Tenant-responsibility notes

Grey, and it leans on the requirement. Routine battery replacement is commonly a tenant task, like a light bulb. The detector itself, end-of-life replacement, and any hardwired or interconnected work is owner cost and owner obligation, because a working detector is the owner's legal duty to provide. Never let a cost question leave a required detector non-working; replace it and sort cost after.

## Work-order fields

- category: general
- trade: handyman (standard detector) or electrician (hardwired/interconnected); fire dept first on a real event
- severity: high (emergency for a real fire/CO alarm; same-day to replace any non-working required detector)
- symptom: chirp vs continuous alarm vs dead, smoke vs CO vs combo, battery vs hardwired, age/date, battery swap result, any occupant symptoms
- access notes; flag any real alarm or CO concern as life-safety; note if 911/fire dept responded
- required photos attached (detector/location, date stamp, any real-event signs)

## Suggested tenant comms

- Real alarm / CO: "Please get everyone outside to fresh air right now and call 911. Do not go back in or try to figure it out. Once the fire department says it is safe, I will get the detectors checked and replaced."
- Chirp triage: "Is it a loud, steady alarm, or a single chirp every minute or so? And is anyone feeling dizzy, nauseous, or has a headache?"
- Chirp self-help: "That single chirp usually means a low battery. Even the hardwired ones have a backup battery. Swap in a fresh battery and press the TEST button. If it still chirps, check the date on the back; if it is older than about 10 years, it has reached the end of its life and we will replace it."
- Dispatch: "Thanks. Since it is still not working, I am getting someone out to replace it today, since a working detector is required."

## Coordinator notes

The first and only question that matters up front is real alarm versus chirp; a loud continuous alarm or any CO alarm is life-safety, and the tenant evacuates and calls 911, never troubleshoots, so resist the reflex to walk them through a battery on a sounding alarm. Carbon monoxide is invisible and the occupant-symptom question (dizzy, nauseous, headache) is your CO tell when the tenant cannot tell the alarms apart; treat it as an emergency. The 10-year end-of-life cause is the most missed maintenance fix; tenants replace the battery, the chirp continues, and they think it is broken when the unit is simply expired, so always have them read the date. Never let a detector stay dead; it is the owner's legal obligation, and a tenant who pulled the battery to stop a chirp has an unsafe, non-compliant unit that we restore at high priority.
