# Categorization Guide

Stage 1 of the decision flow. Before you can rank, route, or troubleshoot a request, you have to know what kind of problem it is. Category drives everything downstream: which troubleshooting tree applies, which trade is likely, which habitability clock might be running.

Two ideas to keep separate from the start:

- **Category** is what the tenant is reporting (a clogged drain, no heat, a broken window). It is the lens for troubleshooting and severity.
- **Trade** is who fixes it (plumber, HVAC tech, handyman, glazier). One category can route to several trades depending on what the diagnosis turns up.

Do not collapse the two. A "no hot water" report is one category but routes to a plumber, an electrician, or an appliance tech depending on the water-heater type and the failure. Categorize first on what is wrong, then let triage point you at the trade.

---

## Category Taxonomy

Assign exactly one primary category. If a report contains more than one problem, see Multi-Item Handling below.

1. **Plumbing - drains and clogs.** Slow or stopped drains, backed-up sinks, tubs, or toilets that clog (not the toilet mechanism itself).
2. **Plumbing - leaks.** Active water where it should not be: under a sink, from a ceiling, at a fixture, at a supply line, at the water heater.
3. **Plumbing - fixtures.** Faucets, toilets (mechanism: running, won't flush, loose), garbage disposals, shower heads.
4. **Plumbing - water heater / hot water.** No hot water, not enough hot water, water heater leaking or making noise. Habitability-relevant.
5. **HVAC - heating.** No heat, weak heat, furnace not running, thermostat issues on the heat side. Habitability-relevant.
6. **HVAC - cooling.** No cooling, warm air, AC not running, frozen coil. Habitability-relevant in hot-climate jurisdictions.
7. **Electrical.** Tripped breakers, dead outlets, flickering or dead lights, scorched or sparking outlets, smoke-detector chirping. Hazard branch lives here.
8. **Appliances.** Refrigerator, range/oven, dishwasher, washer, dryer, microwave. Owner-supplied appliances only; tenant-owned appliances are not the operation's problem.
9. **Doors, locks, and windows.** A door that won't lock, a broken lock, a lockout, a broken or stuck window, a failed seal, an egress window that won't open. Security and egress branch.
10. **Pest and infestation.** Roaches, ants, rodents, bedbugs, wasps, termites. Severity and responsibility both depend on the pest and the cause.
11. **Roofing and exterior.** Roof leaks, gutters, siding, exterior structural. Often routes to a specialty vendor and to the owner for approval.
12. **Mold and moisture.** Visible mold, persistent damp, water staining. Has a mandatory human-review gate before any tenant-facing instruction.
13. **Structural.** Sagging floors, cracked foundations, ceiling bowing, anything load-bearing. Always escalates; never a handyman-only call.
14. **Safety devices.** Smoke detectors, carbon-monoxide detectors. Overlaps electrical but tracked separately because of the life-safety weight.
15. **General / handyman.** Drywall holes, trim, cabinet doors, minor carpentry, blinds, towel bars, the catch-all for small physical repairs with no specialist trade.
16. **Grounds and common areas.** Shared spaces, landscaping, parking, exterior lighting. Often a different vendor pool and a different owner.

---

## Category to Trade Matrix

The likely first trade for each category. "Likely" because triage can move it. The hierarchy (handyman first, specialist when required) is in `vendor-selection-rules.md`.

| Category | First-look trade | Flips to specialist when |
|---|---|---|
| Plumbing - drains and clogs | Handyman | Clog is past the trap, mainline backup, or sewage |
| Plumbing - leaks | Plumber | Always plumber for active supply-line leaks; handyman only for a visible loose-fitting tighten |
| Plumbing - fixtures | Handyman | Fixture replacement or in-wall work |
| Plumbing - water heater | Plumber (gas) / electrician (electric element) | Type and failure mode decide |
| HVAC - heating | HVAC tech | Always HVAC for furnace; handyman only for a filter swap |
| HVAC - cooling | HVAC tech | Always HVAC for refrigerant or compressor; handyman only for a filter swap |
| Electrical | Handyman (fixture swap) / licensed electrician | Any panel, circuit, or hazard work is licensed electrician, no exceptions |
| Appliances | Appliance tech / handyman | Sealed-system or gas appliance is appliance tech; simple part is handyman |
| Doors, locks, windows | Handyman / locksmith | Lock rekey or replacement may need locksmith; glass needs glazier |
| Pest and infestation | Pest-control vendor | Bedbugs, termites, and rodent infestations always specialist |
| Roofing and exterior | Roofer / specialty | Almost always specialty; rarely handyman |
| Mold and moisture | Human review, then handyman or remediation | Area over a small threshold or HVAC-linked goes to remediation |
| Structural | Escalate to human; structural engineer or GC | Always; never handyman-only |
| Safety devices | Handyman / electrician | Hardwired or interconnected detectors are electrician |
| General / handyman | Handyman | Rarely flips |
| Grounds and common areas | Landscaper / handyman | Depends on the operation's common-area vendor |

---

## Multi-Item Handling

A single report often contains several problems ("the kitchen faucet drips and the bedroom window won't open"). Handle it like this:

- **Split into separate work orders when the trades differ.** A faucet drip and a stuck window are two trades and two work orders. Bundling them onto one work order means one of them gets lost when the first trade closes it.
- **Keep it on one work order when one vendor can do both.** Two handyman items at the same unit go to one handyman on one visit.
- **Severity is per item, but the unit's response clock follows the most severe item.** A leak (High) plus a cosmetic scuff (Cosmetic) means the leak's clock governs your urgency; the scuff rides along.
- **The most-severe item decides escalation.** If any item in a multi-item report is an emergency, the whole interaction takes the emergency path first; the routine items wait.

---

## Notes

- When a report does not fit cleanly, categorize on the dominant problem and note the ambiguity for the vendor. Do not invent a category.
- Re-categorize freely as triage reveals the real problem. The category you assign at intake is a working hypothesis, not a commitment. The "hole next to the outlet" starts as Electrical in the tenant's words and ends as General/handyman once you read it.
- Tenant-owned property is out of scope. If the broken appliance belongs to the tenant, that is not a maintenance request; note it and close.
