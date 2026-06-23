---
id: appliances-repair-vs-replace
category: appliances
severity: low
tenant_fixable: false
tenant_responsible: grey
required_photos:
  - "the model and serial plate, so we can decode the unit's age and apply the lifespan and 50-percent test"
  - "the failed appliance in place, so we can confirm the hookup type (plug-in, gas, water-line, hardwired) for the install path if it gets replaced"
required_videos: []
typical_resolution_minutes: 15
response_target_hours: 72
last_reviewed: 2026-06-23
jurisdictions: "No habitability window of its own, but the underlying failure may carry one (no hot water, no heat in heating season, a dead fridge). Let the failing appliance's own entry set urgency. Reference, not legal advice."
---

# Appliance repair vs replace

> **SAFETY HARD-STOP, read first. This is a money decision, not a hazard path, and it only runs once any safety condition is already cleared.** A gas appliance with a gas smell is not a repair-versus-replace question, it is a life-safety dispatch: tenant calls the gas company and leaves, and the unit gets shut off. Smoke, a burning smell, sparking, or a hot housing are stop-using-it conditions, dispatched on safety, not on cost math. Only after the appliance is safe do you weigh repair against replacement.

A meta entry, not a diagnostic tree. When an owner-supplied appliance has genuinely failed (not a reset, not a swap, not user error), this is the framework for deciding whether to repair it or replace it before anything gets dispatched. Replacement is a big-ticket item, so the coordinator frames the decision and the owner approves it. Pouring a major repair into an appliance near the end of its life usually buys a short reprieve before the next part fails.

## Symptoms

- A vendor or the diagnostics say the failure is a major component, not a cheap part.
- The unit is old, or has needed repeated repairs.
- The repair quote is a meaningful fraction of just buying a new one.
- Look-alikes that are NOT this decision: a routine swap ("replace the stove"), a tenant-responsibility item (filters, batteries, a reset), or a tenant-owned appliance. Those route on their own entries.

## Intake questions

Aimed at the owner-facing decision, not a tenant self-fix.

1. Is the appliance safe right now (no gas smell, smoke, burning, sparking, hot housing)? If not, that is the dispatch, and this decision waits.
2. What is the model and serial number? A clear photo of the rating plate lets us date the unit.
3. What failed, and is the quoted fix a major component or a minor part?
4. Is the unit under any manufacturer or home warranty?
5. Has this same unit been worked on before?

## Typical appliance lifespans

Typical service-life ranges re-derived from common industry guidance. They are priors, not verdicts: usage, maintenance, water hardness, and brand all move the number.

| Appliance | Typical service life |
|---|---|
| Refrigerator or freezer | about 10 to 15 years |
| Electric range or oven | about 13 to 15 years |
| Gas range or oven | about 15 years |
| Cooktop | about 13 to 15 years |
| Dishwasher | about 9 to 12 years |
| Washing machine | about 10 to 13 years |
| Clothes dryer | about 10 to 13 years |
| Built-in or over-range microwave | about 9 to 10 years |
| Garbage disposal | about 10 to 12 years |
| Tank water heater | about 8 to 12 years |
| Tankless water heater | about 18 to 20 years |
| Furnace | about 15 to 20 years |
| Central AC or heat pump | about 12 to 15 years |
| Window AC unit | about 8 to 10 years |

## The repair-vs-replace decision

The 50-percent rule, weighted by age:

- Lean replace when the repair quote is at or above half the cost of a comparable new unit, OR the unit is at or past its typical service life, OR a major component failed (compressor, sealed system, control board, main motor, heat exchanger).
- Lean replace when the same unit has needed repeated repairs. Appliances age as whole systems, so one worn part usually means others are close behind, and a repair never raises the unit's value.
- Lean repair when the unit is well within its life (rough rule of thumb: under about half its typical years) AND the fix is a cheap, minor part (igniter, thermostat, valve, hinge, gasket, belt).
- In warranty: pursue the warranty repair regardless of the math above.

The combined test: an appliance that is both past about half its expected life AND facing a repair at or above half the replacement cost should be replaced.

## Determining the appliance's age

You need the age to apply the rule, and it comes off the rating or serial plate, not the model number.

1. Ask the tenant for a clear photo of the model and serial plate. Common locations: refrigerator, inside the fresh-food compartment on a side wall or behind the kick plate; range or oven, on the door frame or behind the storage drawer; dishwasher, on the inner door edge or tub side; washer or dryer, inside the door or lid opening or on the back panel; water heater, furnace, or AC, on the main rating label on the body.
2. Decode the manufacture date from the serial number, not the model number. The encoding varies by manufacturer, so use that brand's scheme or an appliance-age lookup. Most schemes encode the year and either the month or the week of manufacture in a fixed position of the serial.
3. If the date will not decode, ask the tenant how long the appliance has been in the unit, or have the dispatched tech read the age on site before quoting. Do not block the work order on a missing date.

Record the model, serial, and derived age on the work order so the owner can see the basis for the recommendation.

## How it routes

- Repair worth it: dispatch appliance repair for the internal fix.
- Replace: this is a big-ticket item, so get owner approval and set the NTE. The install itself is usually a handyman swap for a simple plug-in unit, or a specialist when there is a gas, water-line, or hardwired hookup.
- Cannot determine age and it matters: capture what you can, flag it, and let the owner or the on-site tech make the call.

## Temporary mitigation

Driven by the failing appliance's own entry, not this one. If a dead fridge means spoiling food, lead with food mitigation; if a dead water heater means no hot water, that entry sets the urgency. This decision never delays a habitability-driven dispatch; you can replace-versus-repair after the immediate need is covered.

## Tenant-responsibility notes

Applies only to owner-supplied appliances. A tenant's own appliance is the tenant's responsibility to repair or replace. Filters, batteries, and resets are not repair-versus-replace calls. The owner owns the spend decision; the coordinator frames it and never promises a repair or a replacement on the call.

## Work-order fields

- category: appliances
- decision: repair vs replace, with the basis (age, quoted cost, component, warranty status)
- model, serial, derived age
- owner-approval flag and NTE set whenever replacement is in play
- the failing appliance's own work-order detail carried alongside, so urgency is set by the actual failure

## Suggested tenant comms

- Photo ask: "Can you send a photo of the model and serial sticker on the unit? That lets me sort the age out on our end."
- Holding: "Thanks. I am pulling the details together so the owner can make the call on repair versus replacing it."
- Never promise: do not tell the tenant we are repairing it or replacing it before the owner has approved.

## Coordinator notes

This is the entry the others point to. The fridge, HVAC, water-heater, washer, and dryer entries all end the same way: gather age and brand, do not promise a repair, and hand the spend decision up. The serial plate photo is the whole thing; without an age you are guessing, and the 50-percent test has two halves, cost and age, so capture both before you frame the recommendation. The trap is over-applying it: a tripped reset, a clogged filter, a loose hinge, or a plain "swap the stove" are not repair-versus-replace calls, they are routine work. And the safety override sits above all of it, a gas-smell or burning appliance is a life-safety dispatch first, never a cost calculation.
