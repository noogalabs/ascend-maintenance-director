---
id: appliances-dishwasher-not-draining
category: appliances
severity: low
tenant_fixable: true
tenant_responsible: grey
required_photos:
  - "the standing water in the bottom of the dishwasher tub, so we can confirm a drain issue versus a wash issue"
  - "the filter area at the bottom of the tub if the tenant can reach it, so we can see debris or food buildup"
  - "under the sink at the disposal/drain hose connection, so we can spot a clog point or a leak"
typical_resolution_minutes: 30
response_target_hours: 72
last_reviewed: 2026-06-23
jurisdictions: "A dishwasher is rarely a habitability item. Standing water that is leaking onto the floor or cabinet raises the urgency because of water damage, not habitability."
---

# Dishwasher not draining

Water stands in the bottom of the dishwasher after a cycle. The most common causes are a clogged filter, a food-jammed drain, or a disposal whose knockout plug was never removed, and several of these a tenant can clear. A pump or valve failure is a vendor. Watch for any leaking onto the floor, which turns a low-priority appliance issue into a water-damage concern.

## Symptoms

- Standing water in the tub bottom when the cycle finishes.
- Dishes still dirty or filmy because the dirty water never drained.
- A gurgling or humming at the end of the cycle with no drain.
- Water seeping onto the floor or into the cabinet base (water-damage flag).
- Look-alike to route elsewhere: if the dishwasher is also failing to fill or wash, that is a different fault; note it. If the sink it shares a drain with is also clogged, see the clogged-drain entry, because the disposal or drain line may be the real problem.

## Intake questions

1. Is any water leaking out onto the floor or into the cabinet, or is it staying inside the tub?
2. Is there standing water in the bottom after the cycle, and is it clean-ish or full of food?
3. Was a garbage disposal recently replaced or newly installed?
4. Is the kitchen sink draining normally?

## Diagnostic decision tree

```
SAFETY HARD-STOP CHECK (always first)
 |
 +-- water leaking onto floor / into cabinet
 |     near outlets or appliances? ----------> tenant stops the cycle, mops up; mitigate water; treat as water-damage, raise urgency
 +-- burning smell from the unit (pump) /
 |     smoke? -------------------------------> tenant stops the cycle, unplugs/breaker off if safe; DISPATCH
 |
 v  (none present)
RECENT DISPOSAL INSTALL?
 |
 +-- (Level 0+) was a disposal just installed/replaced?
 |     |
 |     +-- YES --> the drain knockout plug is often left in --> DISPATCH (handyman to remove plug) OR
 |     |             note this as the likely cause for the tech --> RESOLVED once plug removed
 |     +-- NO --> continue
 |
 v
IS THE SINK DRAINING?
 |
 +-- (Level 0+) kitchen sink also slow/clogged?
 |     |
 |     +-- YES --> shared drain/disposal clog --> see clogged-drain; clear sink side first
 |     +-- NO --> continue
 |
 v
CLEAR THE BASICS
 |
 +-- (Level 0+) tenant runs the disposal (clears the dishwasher's drain path) and runs a rinse --> drains? --YES--> RESOLVED
 |                                                                                                  \--NO--> continue
 |
 +-- (Level 0+) tenant scoops standing water, removes/cleans the bottom filter and the area around the sump
 |     of food debris, glass, labels --> run a short cycle --> drains? --YES--> RESOLVED
 |                                                            \--NO--> continue
 |
 +-- (Level 3+) tenant checks the drain hose under the sink for a visible kink and straightens it --> drains? --YES--> RESOLVED
 |                                                                                                     \--NO--> DISPATCH
 |
 v
NO PROGRESS
 |
 +-- (Level 0-2) -----------------------------> DISPATCH (handyman/appliance tech)
 +-- (Level 3+) filter/disposal/hose checked, still standing --> DISPATCH (appliance tech; pump/valve)
```

Do not have the tenant remove the pump cover or disassemble the unit. Filter cleaning, running the disposal, and straightening a visible hose kink are the limit.

## Tenant-fixable steps

1. (Level 0+) If a garbage disposal was just installed, the drain knockout plug was probably left in; that blocks the dishwasher from draining and needs to be removed.
2. (Level 0+) Confirm the kitchen sink drains normally; a shared clog there will stop the dishwasher too.
3. (Level 0+) Run the garbage disposal and a sink rinse, since the dishwasher often drains through the disposal.
4. (Level 0+) Scoop out the standing water and clean the filter and sump area at the bottom of the tub; food, glass, and label scraps are the usual blockage.
5. (Level 3+) Look under the sink for a visibly kinked drain hose and gently straighten it.

## When to dispatch

- Water leaking onto the floor or into the cabinet (water-damage; mitigate and raise urgency).
- A new disposal install where the knockout plug needs removing (quick handyman task if the tenant cannot).
- Filter, disposal, and hose all checked with water still standing (pump or drain valve).
- Any burning smell from the pump.

## Vendor category

Handyman for a disposal knockout plug or a simple shared-drain clog. Appliance repair technician for a suspected drain pump or valve failure. If the sink and dishwasher both back up, treat the drain side first; it may be one clog, not an appliance fault.

## Temporary mitigation

Have the tenant scoop the standing water so it does not sit and smell, and stop running the dishwasher until it is fixed so they do not add more water. If anything is leaking out, mop it up, lay towels, and check the cabinet base for water damage.

## Tenant-responsibility notes

Grey. A filter clogged with food, or a drain jammed with glass or labels, leans tenant-side as a maintenance and use item, much like a clogged sink. A failed pump or valve is owner cost. A leftover disposal knockout plug from a prior install is an owner or installer issue. Dispatch first on a leak; decide cost from the cause.

## Work-order fields

- category: appliances
- trade: handyman (knockout plug, shared clog) or appliance tech (pump/valve)
- severity: low, raised if water is escaping the tub
- symptom: standing water clean vs food-filled, leaking yes/no, disposal recently installed, sink draining, filter cleaned, hose checked
- access notes; flag any cabinet water damage
- required photos attached (standing water, filter, under-sink connection)

## Suggested tenant comms

- Water flag: "Is any water getting onto the floor or into the cabinet, or is it staying inside the dishwasher? If it is leaking out, please mop it up and stop the cycle."
- Disposal check: "Was a garbage disposal recently installed? If so, there is often a plug left in that blocks the dishwasher from draining."
- Self-help: "A couple of things to try. Run your garbage disposal and rinse the sink, then scoop out the water and clean the filter basket at the bottom of the dishwasher; food and glass collect there and block the drain."
- Dispatch: "Thanks for trying those. Since it is still holding water, I will get someone out to clear the drain or check the pump."

## Coordinator notes

The new-disposal knockout plug is the classic gotcha: a brand-new disposal plus a dishwasher that suddenly will not drain is almost always the plug, and asking that one question saves a misdiagnosis. The shared-drain question matters too; if the sink is also slow, you have one drain clog, not a broken dishwasher, and you fix the drain. The filter clean is the most common real tenant fix and tenants almost never know the filter exists. The water-on-the-floor flag is what reorders priority here; a dishwasher that will not drain is low priority, but a dishwasher leaking into the cabinet is a water-damage call.
