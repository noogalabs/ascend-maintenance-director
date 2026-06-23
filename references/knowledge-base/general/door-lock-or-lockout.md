---
id: general-door-lock-or-lockout
category: general
severity: high
tenant_fixable: true
tenant_responsible: grey
required_photos:
  - "the lock and door edge, so we can confirm deadbolt vs knob vs smart lock and whether the latch/strike is misaligned"
  - "any damage to the door, frame, or strike plate, so we can flag a forced-entry or security concern"
  - "the key in question if the issue is a key that will not turn, so we can confirm key vs lock"
typical_resolution_minutes: 30
response_target_hours: 4
last_reviewed: 2026-06-23
jurisdictions: "A tenant locked out of their home, or a door that will not lock and lock secure, is a security and access concern. Many jurisdictions treat a non-securing entry door as same-day. A full lockout after hours is handled on the emergency lockout policy."
---

# Door lock problem or lockout

The tenant cannot lock their door, cannot unlock it, or is locked out entirely. There are two very different situations under this entry: a security problem (a door that will not lock) and an access problem (a tenant locked out). A door that will not secure is treated with urgency because it leaves the home open. A broken-in or damaged door is a security and possibly police matter, not just a repair.

## Symptoms

- The deadbolt or knob lock will not turn, will not engage, or spins freely.
- The door will not latch or stay closed.
- A key will not turn, or turns but does not move the bolt.
- The tenant is locked out (no key, key broken in the lock, smart lock dead).
- The door, frame, or strike is damaged or shows signs of forced entry (security flag).
- Look-alike to route elsewhere: a door that drags, sticks, or will not close because of the door or frame itself (not the lock) is more of a carpentry or handyman door-adjustment issue; note which it is.

## Intake questions

1. Is the home secure right now, or is the door currently unable to lock and left open or unsecured?
2. Is anyone locked out, or is everyone safely inside?
3. Is there any damage to the door, frame, or lock, or any sign someone tried to force it?
4. Is it a regular key lock, a smart or keypad lock, and did the key break off in it?

## Diagnostic decision tree

```
SAFETY / SECURITY HARD-STOP CHECK (always first)
 |
 +-- forced entry / break-in / damaged door
 |     with someone possibly inside or just now? --> tenant gets to safety, calls police (911) if a crime is in progress;
 |                                                    then we secure; DISPATCH emergency
 +-- door cannot lock / cannot secure, home is
 |     left open? -------------------------------> security priority; mitigate (secure as possible);
 |                                                  DISPATCH same-day/urgent (locksmith/handyman)
 +-- medical/safety reason someone must get in
 |     NOW (child/pet/medication inside)? --------> treat as emergency access; DISPATCH emergency locksmith
 |
 v  (none of the urgent cases)
LOCKED OUT, OR LOCK BROKEN?
 |
 +-- TENANT LOCKED OUT (lock works, no access)
 |     |
 |     +-- (Level 0+) is there a spare key with a roommate, an authorized contact, or an office/lockbox?
 |     |     |
 |     |     +-- YES --> tenant retrieves spare --> RESOLVED (access)
 |     |     +-- NO --> apply lockout policy (after-hours = emergency locksmith per policy) --> DISPATCH (locksmith)
 |     |
 |     +-- smart/keypad lock dead?
 |           |
 |           +-- (Level 0+) tenant replaces the lock's batteries / tries the backup physical key
 |           |     --> opens? --YES--> RESOLVED
 |           |     --> still locked out --> DISPATCH (locksmith)
 |
 +-- LOCK NOT WORKING (will not lock/unlock)
 |     |
 |     +-- key will not turn?
 |     |     |
 |     |     +-- (Level 0+) tenant tries a spare key (worn key?) and a small graphite/dry lubricant in the keyway
 |     |     |     --> turns? --YES--> RESOLVED
 |     |     |     --> key broke off in the lock --> DISPATCH (locksmith)
 |     |     |     --> still will not turn --> continue
 |     |
 |     +-- bolt/latch will not engage the frame?
 |     |     |
 |     |     +-- (Level 3+) tenant checks if the strike plate is misaligned (door sagging, screws loose);
 |     |     |     confirms the door is fully closed when locking --> locks now? --YES--> RESOLVED
 |     |     |                                                       \--NO--> DISPATCH (handyman/locksmith)
 |     |
 |     +-- lock spins freely / internals broken --> DISPATCH (locksmith)
 |
 v
NO PROGRESS
 |
 +-- (Level 0-2) -----------------------------> DISPATCH (locksmith/handyman)
 +-- (Level 3+) spare/lube/strike checked, still failing --> DISPATCH (locksmith)
```

Lock work is one of the simpler trades for our shop, and a handyman can handle alignment and many lock swaps; a true lockout, a key snapped in the cylinder, or a re-key goes to a locksmith.

## Tenant-fixable steps

1. (Level 0+) For a lockout, check for a spare key with a roommate, an authorized emergency contact, the office, or a lockbox before we call anyone out.
2. (Level 0+) For a dead smart or keypad lock, replace its batteries and try the backup physical key; a dead battery is the most common keypad lockout.
3. (Level 0+) For a key that will not turn, try a spare key (the original may be worn) and a little graphite or dry lock lubricant in the keyway, never oil.
4. (Level 3+) For a bolt that will not engage, check that the door is fully closed and that the strike plate on the frame lines up; a sagging door or loose screws often throw off alignment.
5. Stop there. A snapped key, broken internals, or a freely spinning lock is a vendor.

## When to dispatch

- Any forced entry or damaged door: secure it urgently and treat as a security matter; call police first if a crime is in progress.
- A door that cannot lock or secure: same-day, because the home is exposed.
- A lockout with no spare key (after-hours lockouts follow the configured emergency lockout policy).
- A key broken in the cylinder, broken lock internals, or a re-key need.

## Vendor category

Handyman for strike-plate alignment, screw tightening, and many straightforward lock swaps. Locksmith for a lockout, a key extraction, a re-key, or broken cylinder internals. A damaged-frame or kicked-in door may also need a carpenter or handyman for the frame and the lock both.

## Temporary mitigation

If a door cannot lock, help the tenant secure the home as best they can (a working secondary lock, a door brace, staying with the door until the vendor arrives) and prioritize the dispatch. For a lockout, the spare-key hunt is the fastest path. For a damaged door, photograph everything for the security and possible insurance record.

## Tenant-responsibility notes

Grey, and it splits on cause. A lockout caused by the tenant losing or forgetting their key commonly leans tenant-charged, especially after hours; a lock that failed on its own, a worn mechanism, or a re-key after a security event is owner cost. A vandalized or forced door is owner cost (and possibly an insurance or police matter). Never delay securing an exposed home to settle cost; secure first, decide cost after.

## Work-order fields

- category: general
- trade: locksmith (lockout/extraction/re-key) or handyman (alignment/lock swap)
- severity: high (emergency for forced entry, an exposed home, or a safety-critical lockout)
- symptom: lockout vs lock failure, key vs lock, smart-lock battery, strike alignment, any damage or forced entry
- access notes; flag security/forced-entry clearly; note if police were involved
- required photos attached (lock/door edge, any damage, the key)

## Suggested tenant comms

- Security first: "Is your home able to lock right now, or is it sitting unsecured? If it will not lock, I am treating this as urgent and getting someone out today."
- Forced entry: "Please get yourself somewhere safe first. If someone may still be there or it just happened, call 911. Then send me photos of the damage and I will get the door secured."
- Lockout self-help: "Before I send a locksmith, is there a spare key with a roommate or an emergency contact, or a lockbox? If it is a keypad lock, the batteries may just be dead; try fresh batteries or the backup key."
- Lube self-help: "If the key turns hard, try a spare key and a little graphite or dry lock lubricant in the keyhole, not oil. Let me know if it frees up."
- Dispatch: "Thanks. I am sending someone out to take care of the lock."

## Coordinator notes

The first fork is security versus access, and it sets urgency: a door that cannot lock leaves the home open and is same-day, while a tenant locked out with the lock working is an access call handled on the lockout policy. The dead-keypad-battery cause is the most missed lockout fix; tenants assume the lock is broken when it just needs batteries, so always ask. For a sticky key, a spare key plus dry lubricant resolves a lot of "my lock is broken" calls, and oil is the wrong product because it gums the cylinder. Forced entry is a security and police matter first and a repair second; lead with the tenant's safety and a 911 prompt if it is in progress, document the damage, and secure the home before anything else.
