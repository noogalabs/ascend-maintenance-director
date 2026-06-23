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

### Non-Trade Categories

Some reports do not map to a trade at all. They still need a category so they route correctly instead of getting forced onto a vendor.

- **Tenant-complaint.** A noise dispute, a smoking complaint, a neighbor disagreement. No vendor fixes this; it goes to the office. Do not dispatch a trade against a complaint about another person.
- **Administrative / access-coordination.** Lease questions, billing, pet paperwork, insurance questions, and the access case: the tenant needs to be let into a locked or restricted space (basement, storage, a mechanical room) and the underlying task is either tenant-doable or just needs entry. Route to the office to arrange access; no trade dispatch. If a real trade task surfaces once someone is inside, categorize that trade then and note the access need.
- **Needs-more-information.** The original report alone genuinely cannot be routed to a trade. Do not guess. Ask the tenant one clarifying question, then re-categorize. See the askable-vs-escalate test below.
- **Multiple.** A single report whose distinct items need two or more different trades. This is not one automated dispatch; a human has to coordinate the separate vendors, the sequencing, and any approval. See Multi-Item Handling.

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

A single report often contains several problems ("the kitchen faucet drips and the bedroom window won't open"). First, recognize it: a report is multi-item when it carries two or more distinct issues, whether or not they are numbered. A numbered list is the easy case, but several separate problems written as plain sentences count the same way. Read for distinct issues; do not just scan for "1." and "2." A paragraph that mentions mouse droppings, weak water pressure, and a toilet running only hot water is three issues and three potential trades even though nothing is numbered.

Decide what to do by counting the distinct trades the items need, not the number of items:

- **All items are the same trade.** Classify by the first item's category, set `multi_item: true`, and send that one vendor for the whole visit. No escalation. Three small handyman tasks at one unit go to one handyman on one trip, and the category is General unless the first item carries a more specific handyman-routed category (a chirping detector, say) that is worth keeping.
- **Items span two or more trades.** A faucet repair plus a stuck window the handyman handles together is still one trade. But a plumber task plus a pest job is two. When the trades differ, the category is **Multiple**: set `multi_item: true`, `escalate: true`, and `vendor_type: multiple`, and list every item with the trade it needs. A multi-trade order is not a single automated dispatch; a person sequences the vendors and handles any approval. Splitting into separate work orders is how it ultimately gets executed, but the routing decision is to flag it for coordination, not to fan out vendors automatically.

Severity and escalation across the items:

- **Severity is per item; the unit's response clock follows the most severe item.** A leak (High) plus a cosmetic scuff means the leak's clock governs your urgency; the scuff rides along.
- **The most-severe item decides escalation.** If any item is an emergency, the whole interaction takes the emergency path first; the routine items wait.

### Multi-Item Flag Schema

When you classify a multi-item report, set these flags so the downstream system knows how to handle it:

| Flag | Meaning |
|---|---|
| `multi_item: true` | The report contains two or more distinct issues. Set on every multi-item order, single-trade or multi-trade. |
| `escalate: true` | The items need two or more trades. A human must coordinate. Set only on the multi-trade case. |
| `vendor_type: multiple` | More than one trade is required. Pair it with the per-item trade list. Single-trade multi-item orders keep their one trade here instead. |

A single-trade multi-item order sets only `multi_item: true`. A multi-trade order sets all three.

---

## The Categorization Pipeline

Run every report through these checks in order. The first one that matches wins; stop there. Working top-down keeps you from forcing a keyword match on a report that should have been caught earlier as a status check, a multi-item order, or a retrieval.

**1. Is it a status check or follow-up?** Phrases like "any update," "checking in," "still waiting," "what's the plan for," or a reference to an existing work order number are not new issues. They are **Needs-more-information** until you pull up the referenced order, because you cannot act until you know what it is about. Do not dispatch a vendor on a status check. Leave responsibility blank until you have read the underlying order.

**2. Is it multi-item?** Two or more distinct issues, numbered or not. Count the trades and apply the Multi-Item Handling rules above. A multi-trade report becomes **Multiple** with the escalation flags; a single-trade report keeps the first item's category with `multi_item: true`.

**3. Action-verb override.** If the leading directive is **retrieve**, **pick up**, **drop off**, **deliver**, **haul**, **remove**, **dispose**, **move**, or **bring back**, the report is **General**, no matter what object follows. "Retrieve the mini-fridge" is a handyman pickup, not appliance repair. The verb is doing the work, not the noun.

**4. Context override.** A few keywords decide the category by themselves regardless of what else is present. The main one: **"boiler" anywhere in the report routes to HVAC.** Expansion tanks, blow-off valves, and bleed work attached to a boiler are HVAC even when plumbing words sit right next to them. A water heater with no boiler stays Plumbing.

**5. Handyman-grade override.** Some words read like a specialist trade but are really handyman work unless an active failure is present:

- **caulk / caulking / recaulk** is General. It becomes Plumbing only when a caulking failure is causing an active leak.
- **outdoor hose / garden hose** is General. Plumbing only if the tap or supply line is actively flooding.
- **hose bib / spigot** is General for a swap or replacement. Plumbing only when it ties to an interior leak or a main-shutoff problem.

The signals that flip these back to a specialist are active-failure words: flooding, soaked, actively leaking, pouring, burst, overflowing, sewage, won't clear.

**6. Keyword match.** Run the description against each category's keyword set, first match wins. Use **word-boundary matching, never substring matching**: "ant" matches the insect but must not fire on "tenant" or "plants," and "boiler" must not fire on a partial. A keyword inside a larger unrelated word is not a match.

**7. Fallback to General.** If nothing above matches, the category is **General** and the handyman assesses on arrival. Do not drop an unclassifiable report into a specialist queue out of indecision; an unnecessary specialist trip charge is the expensive failure here.

## Askable vs Escalate

When a report cannot be routed on its own, you have two outs, and they are not the same. Both produce the category **Needs-more-information**, but the next action differs.

Run the **subject test**: can you identify an actionable subject (an appliance, a fixture, a door, a room, a system), even if you have to decipher a typo or shorthand, and can you name the one clarifying question that would unblock routing?

- **Subject identifiable, one question unblocks it: askable.** Stay in the loop. Ask the tenant the single question, wait, and re-triage. "Replace the expansion tank" could sit on a water heater (Plumbing) or a boiler (HVAC); ask which and route on the answer rather than coin-flipping a specialist. A misspelled "fredge" clearly names a refrigerator; ask what it is doing wrong. Set `escalate: false`.
- **No decipherable subject: escalate.** A report that is incoherent, internally contradictory, empty of any maintenance content, or names nothing you could question ("fd," a stray "hi," a rambling message with no issue in it) goes to a human. There is no single question that turns it into a routable order, so do not fire off a vague question just to avoid escalating, and do not keep guessing. Set `escalate: true` and hand it up per `escalation-criteria.md`.

The full test is: can I name a subject *and* name one question that unblocks it? Yes to both, ask. No decipherable subject at all, escalate.

## Common Mistakes

- **Substring matching.** "Tenants" contains "ants"; "important" contains "ant." Always match on word boundaries.
- **Categorizing on a vendor or company name.** A report may name a company ("as recommended by the well-and-pump service," "forwarded to the heating company"). That is a name, not the issue. Do not let a "Well & Pump" name route a routine filter swap to Plumbing or a "Heating & Cooling" name route to HVAC. Categorize on the task. A routine UV-lamp replacement is General even when a water-service company suggested it.
- **Object over action.** "Retrieve the mini-fridge" is a handyman pickup; the verb wins, not the appliance.
- **Guessing on an ambiguous report.** If the original report does not give you enough to pick a trade, output Needs-more-information and ask one question. Do not coin-flip between two specialists.
- **Routing a multi-item visit to one specialist.** A handyman can do three small things in one trip cheaper than three specialist dispatches. Default the single-trade multi-item order to the handyman unless the first item genuinely needs a specialist.

## Notes

- When a report does not fit cleanly, categorize on the dominant problem and note the ambiguity for the vendor. Do not invent a category.
- Re-categorize freely as triage reveals the real problem. The category you assign at intake is a working hypothesis, not a commitment. The "hole next to the outlet" starts as Electrical in the tenant's words and ends as General/handyman once you read it.
- Tenant-owned property is out of scope. If the broken appliance belongs to the tenant, that is not a maintenance request; note it and close.
