---
id: electrical-partial-power-loss-breaker-tripping
category: electrical
severity: high
tenant_fixable: true
tenant_responsible: false
required_photos:
  - "the breaker panel with the door open and all labels visible, so we can read which breaker is tripped and how it is labeled"
  - "any breaker that is scorched, discolored, or warm, so we can flag a hazard before the vendor trip"
  - "the appliance or area that lost power, so we can guess the load that is tripping the circuit"
typical_resolution_minutes: 30
response_target_hours: 24
last_reviewed: 2026-06-23
jurisdictions: "Partial power loss that takes out heat, refrigeration, or the only working outlets in a habitable area can become a habitability issue. If it kills heat in cold weather, treat it on the no-heat window, not the outlet window."
---

# Partial power loss / breaker keeps tripping

Part of the home has no power, or a breaker trips again every time it is reset. A breaker that trips is doing its job: it sensed too much current or a fault and shut the circuit off to prevent a fire. The tenant gets exactly one reset attempt. If it trips again, the fault is real and a licensed electrician handles it. Repeated forced resets are dangerous and never something we ask a tenant to do.

## Symptoms

- A whole room, several rooms, or half the home lost power at once.
- A breaker is in the off or middle position and will not stay on when reset.
- Power drops every time a specific appliance turns on (microwave, space heater, hair dryer, window AC).
- The panel hums, buzzes, smells hot, or a breaker is warm or discolored.
- Look-alike to route elsewhere: a single dead outlet with no tripping belongs in the outlet-not-working entry. A total blackout of the whole home is likely a utility outage, not a breaker; have the tenant check whether neighbors have power.

## Intake questions

1. Is there any burning smell, buzzing, or is the panel or any breaker warm or discolored?
2. How much of the home is out, one room, several rooms, or about half?
3. Does the power drop right when you turn on a specific appliance, and which one?
4. Do your neighbors still have power, or is the street out too?

## Diagnostic decision tree

```
SAFETY HARD-STOP CHECK (always first)
 |
 +-- burning smell from the panel / smoke? --> tenant stays clear, does NOT touch; DISPATCH emergency (electrician)
 +-- panel buzzing / humming / sparking? ----> tenant stays clear; DISPATCH emergency (electrician)
 +-- a breaker WARM / scorched / discolored
 |     / melted? ----------------------------> [PHOTO] from safe distance; tenant does NOT touch; DISPATCH emergency
 +-- water near the panel? ------------------> tenant stays clear; DISPATCH emergency
 |
 v  (none present)
IS THE WHOLE STREET OUT?
 |
 +-- (Level 0+) neighbors also dark / utility outage reported --> not our repair; tenant reports to power company; RESOLVED (utility)
 |
 v  (just this home)
 [PHOTO] of the open panel
 |
 v
FIND THE TRIPPED BREAKER
 |
 +-- (Level 0+) tenant identifies the breaker that is off or in the middle
 |     |
 |     +-- found it --> ONE reset attempt: flip fully OFF, then fully ON
 |     |     |
 |     |     +-- holds and power restored --> watch for recurrence
 |     |     |       |
 |     |     |       +-- (Level 3+) does it trip again when a specific appliance runs?
 |     |     |       |     |
 |     |     |       |     +-- YES --> unplug that appliance; circuit holds without it?
 |     |     |       |     |       |
 |     |     |       |     |       +-- YES --> overloaded circuit or bad appliance; RESOLVED
 |     |     |       |     |       |             (advise spreading load; replace appliance if it is the cause)
 |     |     |       |     |       +-- NO --> DISPATCH (electrician)
 |     |     |       |     +-- NO recurrence --> RESOLVED (likely a one-time overload)
 |     |     |       +-- (Level 0-2) holds on first reset --> RESOLVED; tell tenant to call back if it trips again
 |     |     |
 |     |     +-- trips again immediately on reset --> STOP. Real fault. DISPATCH (electrician). No more resets.
 |     |
 |     +-- no breaker looks tripped but power is out --> DISPATCH (electrician); possible main or panel fault
 |
 v
NO PROGRESS
 |
 +-- (any level) ----------------------------> DISPATCH (electrician)
```

A breaker that trips twice is a hard stop. Do not coach a tenant through a third reset; that is asking them to override a safety device.

## Tenant-fixable steps

1. (Level 0+) Check whether neighbors also lost power. If the street is out, it is a utility outage; report it to the power company and there is nothing to repair on our side.
2. (Level 0+) Open the panel door and find the breaker that is off or sitting in the middle. Flip it fully off, then fully on. One attempt only.
3. (Level 3+) If power comes back but drops again when one appliance runs, unplug that appliance and see if the circuit then holds. If it holds, that circuit is overloaded or that appliance is faulty.
4. Stop after one reset. If the breaker trips again, leave it off and let us send an electrician.

## When to dispatch

- A breaker that trips again after a single reset.
- Any burning smell, buzz, hum, warmth, scorch, or discoloration at the panel: immediate electrician, tenant stays clear.
- Power out with no breaker obviously tripped (possible main breaker, feeder, or panel fault).
- A circuit that only holds when a specific appliance is unplugged, when the appliance is not the obvious culprit.

## Vendor category

Licensed electrician. This entry is not handyman work. Repeated tripping, panel noise, or any heat at the panel is a fault-finding job that requires a licensed electrician and often a meter.

## Temporary mitigation

If the tripping circuit is not the one feeding the fridge or heat, the tenant can keep using the rest of the home normally. If it is feeding the fridge, run an extension cord from a healthy circuit. If the panel smells hot or hums, treat the whole panel as off-limits and prioritize the dispatch; do not have the tenant keep resetting to "get by."

## Tenant-responsibility notes

Owner cost. Panels, breakers, and house wiring are the owner's. The only tenant-side angle is an overloaded circuit from too many high-draw devices on one outlet, or a faulty tenant appliance, which the appliance-isolation step usually surfaces. Even then, dispatch first on any repeat-trip; cost discussion comes after the electrician identifies the cause.

## Work-order fields

- category: electrical
- trade: electrician
- severity: high (emergency if any heat/smell/buzz at the panel, or if it kills heat in cold weather)
- symptom: how much of the home is out, which breaker, reset result (held vs re-tripped), any appliance correlation, any panel noise or heat
- access notes; flag panel heat/smell loudly as a hazard call
- required photos attached (panel, any scorched breaker, affected appliance)

## Suggested tenant comms

- Safety stop: "Please step away from the breaker panel and do not reset it again. If it is tripping back off or making noise, that is it protecting the home from a real problem. I am getting a licensed electrician out."
- Utility check: "Quick question first, do your neighbors still have power, or is the whole street out? That tells me whether this is your panel or the power company."
- Self-help: "Open your breaker panel and find the switch that is off or stuck in the middle. Flip it fully off, then fully on, one time. If it pops back off, leave it and let me know, because that means we need an electrician."
- Dispatch: "Thanks. Since the breaker will not hold, I am sending a licensed electrician to track down the cause safely."

## Coordinator notes

The neighbors-have-power question saves a wasted truck roll more often than any other in this entry; half of "my power is out" calls are utility outages. The appliance-correlation step is the quiet win at Level 3 and up: a circuit that only trips when the microwave and the toaster run together is a behavior fix, not a wiring fault. The trap is letting a tenant talk you into "it holds if I keep resetting it" as if that is a fix; a breaker that needs repeated resets has a fault behind it, and every reset is a risk. Panel heat, hum, or smell is always an immediate dispatch with the tenant kept clear.
