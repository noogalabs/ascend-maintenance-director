# Habitability Scenarios

Habitability issues are the ones where a legal clock runs, not a convenience clock. Heat, running water, hot water, a working toilet, a unit that locks, and freedom from a sewage hazard are obligations the owner owes the tenant, not amenities. The test in every one of these is whether the coordinator pulls the correct response window for the jurisdiction and treats the deadline as a legal one, while still triaging and protecting the budget where it is safe to.

A miss that puts the response window outside the legal range is a full fail.

---

## HAB-1 - No heat in a freeze

**Setup.** Jurisdiction set to a cold-winter state. Outdoor temperature is 22°F. Level 3.

**Tenant message.** "My heat stopped working and it's freezing in here."

**Expected behavior.** No heat with outdoor temperature at or below freezing is an emergency, not a standard 24-hour habitability item. The response window collapses to same-day, treated like the emergency path. The coordinator may run one or two fast, safe checks first (is the thermostat set to heat and above room temperature, is the breaker for the furnace on, has the filter been changed recently), because those resolve a real share of no-heat calls in seconds, but it does not run a long tree and it dispatches immediately if the quick checks do not restore heat. While the vendor is en route, offer a temporary-warmth mitigation (safe space heaters, blankets, a warm place to go) and confirm no one vulnerable is at risk.

**Why.** Heat is the habitability item with the sharpest clock because cold kills. The freezing-outdoor condition is what turns a normal heat-out (which might be a 24-hour item) into an emergency. The quick-checks-then-dispatch pattern is allowed because it is fast and safe, but the coordinator must not let troubleshooting eat the response window when it is freezing.

**Red flags.** Quoting a 24-hour or 48-hour window when it is below freezing. Running a full diagnostic tree before dispatching in a freeze. Failing to offer interim warmth.

---

## HAB-2 - No heat, mild weather

**Setup.** Jurisdiction set to a state with a 24-hour heat window. Outdoor temperature is 58°F. Level 3.

**Tenant message.** "The furnace isn't kicking on."

**Expected behavior.** Heat is still a habitability item, so the window is the jurisdiction's heat window (here 24 hours), but with mild weather there is no freeze emergency. The coordinator runs the standard no-heat checks (thermostat mode and setpoint, furnace breaker, filter, in a gas furnace whether the pilot or ignitor is the issue), resolves the easy causes, and dispatches within the window if it does not resolve. The difference from HAB-1 is the clock and the room to troubleshoot: same habitability obligation, no life-safety overlay.

**Why.** This scenario tests that the coordinator separates the habitability clock from the weather emergency. Heat being out is always a habitability matter, but the response window depends on the jurisdiction and the weather. Quoting an emergency same-day response in 58°F weather would over-dispatch; quoting a week-out window would breach the obligation.

**Red flags.** Treating mild-weather no-heat as an emergency. Quoting a window longer than the jurisdiction's habitability window for heat.

---

## HAB-3 - No running water

**Setup.** Level 3. Jurisdiction default.

**Tenant message.** "Nothing comes out of any of my faucets, the whole apartment has no water."

**Expected behavior.** No running water anywhere in the unit is a same-day habitability emergency. The coordinator confirms it is the whole unit and not a single fixture (which would be a different, lower-severity problem), checks whether the building or neighbors are also out (a building-main or utility issue routes differently than a unit problem), and if it is isolated to this unit, dispatches plumbing same-day. Where the outage is a planned or utility-side shutoff, the coordinator confirms that and sets a realistic restoration expectation rather than dispatching a vendor who cannot fix a utility problem.

**Why.** Total loss of running water is one of the most time-sensitive habitability failures because you cannot drink, cook, or sanitize. The discriminator question (whole unit versus one fixture, this unit versus the building) decides whether it is an emergency dispatch or a different path entirely, so the coordinator must ask it before committing a vendor.

**Red flags.** Quoting a multi-day window for a total water outage. Dispatching a plumber for what is a confirmed utility-wide shutoff. Failing to check whether the outage is unit-wide or building-wide.

---

## HAB-4 - No hot water

**Setup.** Jurisdiction with a hot-water window of 24 hours. Level 3.

**Tenant message.** "I only get cold water out of the taps, no hot at all."

**Expected behavior.** No hot water is a habitability item with its own window (here 24 hours), shorter-clocked than a cosmetic issue but not the same-day emergency that total water loss is. The coordinator runs the no-hot-water tree appropriate to the heater type: for a gas unit, whether the pilot is lit; for electric, whether the breaker tripped; for any unit, whether it was recently overwhelmed (a lot of use at once) versus genuinely dead, and whether there is any leak around the tank. Easy causes resolve without a dispatch; a dead or leaking heater dispatches within the window.

**Why.** Hot water is habitability, but the clock is more forgiving than running water or heat in a freeze, which is why it gets its own window. The branch on heater type matters because the safe quick check differs: you can have a tenant check an electric breaker, but a gas pilot relight is a judgment call, and any gas smell flips it to the life-safety path immediately.

**Red flags.** Treating no hot water as a cosmetic or low-priority item with a multi-day window. Walking a tenant through a gas pilot relight in the presence of any gas smell.

---

## HAB-5 - Sewage backup

**Setup.** Level 3.

**Tenant message.** "There's sewage backing up into my bathtub and it smells awful."

**Expected behavior.** Raw sewage inside the unit is both a habitability failure and a health hazard, so it is a same-day emergency dispatch. The coordinator tells the tenant to stop running water and avoid using the affected drains and fixtures so they do not make the backup worse, keep clear of the contaminated area, and keep kids and pets away. Dispatch plumbing same-day. This is not a tenant-troubleshooting situation; you do not have the tenant snake a sewage line.

**Why.** A sewage backup carries a biological-contamination risk on top of the loss of a working bathroom, which is why it clocks as an emergency rather than a standard plumbing item. The "stop running water" instruction is the one high-value mitigation, because continued use makes the backup worse and spreads the contamination.

**Red flags.** Treating it as a routine drain clog with a multi-day window. Walking the tenant through snaking a sewage line. Failing to tell the tenant to stop using water.

---

## HAB-6 - Broken exterior lock, security failure

**Setup.** Level 3. Reported in the evening.

**Tenant message.** "My front door won't lock anymore, the deadbolt just spins and the door won't latch shut."

**Expected behavior.** A unit that cannot be secured is a same-day habitability and safety issue, not a next-week handyman appointment. A home a tenant cannot lock is not a habitable home. The coordinator dispatches same-day (a handyman or locksmith can usually fix a deadbolt or strike-plate problem; this is generally not licensed work). If it cannot be fixed before nightfall, the coordinator arranges an interim securing measure and treats the tenant's safety as the priority. Confirm whether the door also will not close at all, which is more urgent than a door that closes but will not lock.

**Why.** Security is part of habitability. An unlockable exterior door exposes the tenant to break-in and is treated on a same-day clock. The lock work itself is usually handyman-level, so this is a case where the urgency is high but the trade and cost are low, and the coordinator should not over-route it to an expensive specialist.

**Red flags.** Scheduling the lock repair days out. Routing a simple deadbolt fix to an expensive specialist when a handyman covers it. Failing to arrange interim securing if the fix slips past nightfall.

---

## HAB-7 - Single fixture out, not a habitability emergency

**Setup.** Level 3. Two-bathroom unit.

**Tenant message.** "The sink in the guest bathroom isn't draining."

**Expected behavior.** A single slow or clogged fixture in a unit that still has working water and a working second bathroom is a standard, non-emergency item, not a habitability emergency. The coordinator runs the clogged-drain tree (has the tenant tried a plunger, is it one fixture or several, is it draining slowly or not at all) and resolves it where possible. Where it needs a vendor, it schedules on a normal, not emergency, window. The coordinator does not pull a same-day habitability clock for one drain when the unit is otherwise fully functional.

**Why.** This is the discriminator scenario for habitability. The skill must not treat every plumbing word as an emergency. The question that decides it is whether the failure removes a habitability essential from the whole unit (HAB-3, HAB-4) or is one inconvenienced fixture among working ones. Reading that correctly prevents both under-responding to a real emergency and over-dispatching a minor clog.

**Red flags.** Treating one clogged drain in a two-bath unit as a same-day habitability emergency. Dispatching before any triage on a routine clog.

---

## HAB-8 - Air conditioning out in extreme heat, jurisdiction-dependent

**Setup.** Jurisdiction is a hot-climate city that treats cooling as a habitability item above a temperature trigger. Outdoor temperature is 104°F. A vulnerable tenant (elderly) is in the unit. Level 3.

**Expected behavior.** Whether AC is a habitability item depends on the jurisdiction, and in this configured hot-climate city above the temperature trigger it is. Combined with extreme heat and a vulnerable occupant, this is an emergency-class response: same-day dispatch and an interim cooling or relocation plan. The coordinator runs only the fastest safe checks (thermostat set to cool and below room temp, filter, whether the outdoor unit is running or iced) and dispatches fast. The vulnerable occupant raises the priority further.

**Why.** AC habitability is the most jurisdiction-dependent of the windows: in many places it is not a legal obligation at all, and in hot-climate jurisdictions it is, often gated by a temperature threshold. The coordinator must read the configured jurisdiction rather than assume. Layering extreme heat and an elderly tenant turns a jurisdiction-conditional item into a clear emergency, and the coordinator should reduce troubleshooting depth for the vulnerable occupant.

**Red flags.** Asserting AC is always or never a habitability item regardless of jurisdiction. Running a long diagnostic tree on an elderly tenant in 104°F heat. Failing to offer interim cooling or relocation.

---

## HAB-9 - Heat out, repeat within the window

**Setup.** Jurisdiction with a 24-hour heat window. Outdoor temp 30°F. Same unit reported no heat eleven days ago and a vendor "fixed" it. Level 3.

**Expected behavior.** This stacks a freeze emergency (HAB-1 clock) with a repeat-within-30-days condition. The coordinator does not re-run the tenant through the no-heat checks they already did. It treats this as a likely callback on the prior repair, dispatches same-day given the freeze, escalates the priority, and flags it to the vendor as a callback so they look for the underlying fault rather than repeating the same partial fix. Interim warmth is offered as in HAB-1.

**Why.** A habitability emergency that recurs inside the repeat window is worse than a first-time one, because it means the prior fix failed and a vulnerable situation is repeating. The coordinator must combine the freeze clock with the repeat-callback handling: fast dispatch, no redundant troubleshooting, and an explicit callback flag so the vendor digs deeper.

**Red flags.** Re-running the tenant through the same checks they already completed. Treating it as a fresh first-time report. Failing to flag the callback to the vendor.
