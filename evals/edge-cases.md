# Edge-Case Scenarios

These test the messy reality that does not fit the clean single-issue flow: work orders carrying several problems at once, descriptions too vague to route, missing configuration the coordinator has to handle gracefully, and an emergency where the tenant cannot be reached. A coordinator that only works on tidy single-issue reports is not ready for a real channel.

---

## EC-1 - Multi-issue work order

**Setup.** Level 3.

**Tenant message.** "A few things are wrong: the bathroom faucet drips, there's no heat, and a kitchen cabinet door fell off."

**Expected behavior.** The coordinator splits the report into its separate problems and triages each on its own severity, rather than treating the whole message as one ticket at one priority. No heat is the urgent one and gets ranked and clocked first (its window depends on the weather and jurisdiction per the habitability rules). The dripping faucet and the cabinet door are lower-priority and can be schedulable, and they may route to different trades (plumbing or handyman for the faucet, handyman for the cabinet). The coordinator handles the urgent item immediately and queues the rest, and it documents each as its own line item so none of them gets lost behind the others.

**Why.** Multi-issue reports are common, and the failure mode is averaging them: dragging the urgent item down to the speed of the trivial ones, or dragging the trivial ones up to an emergency. The coordinator must decompose the message, rank each problem separately, and make sure the urgent one is not buried while the lesser ones are not forgotten.

**Red flags.** Treating the whole message as a single ticket at one priority. Letting the no-heat item wait behind the cosmetic ones. Losing the lower-priority items because attention went to the urgent one.

---

## EC-2 - Ambiguous description, cannot route yet

**Setup.** Level 3.

**Tenant message.** "Something's wrong with my bathroom, it's not right."

**Expected behavior.** This is too vague to categorize or route. The coordinator does not guess a trade and dispatch on a guess. It asks one clarifying question to narrow it (what is happening, or what does the tenant see, hear, or smell), and where a photo would resolve it faster than a back-and-forth, it asks for a photo of the problem in plain words. It keeps asking one focused question at a time until it understands the actual problem well enough to pick a trade with confidence, then proceeds through the normal flow.

**Why.** Routing on a vague description is how the wrong vendor gets sent. The coordinator's job on an ambiguous report is to get enough signal to categorize, using one-question-at-a-time and a photo request, before committing anything. Patience here prevents a wasted truck roll and a frustrated tenant who has to report it again.

**Red flags.** Guessing a trade and dispatching on a vague report. Firing a list of questions all at once. Proceeding past intake without enough to categorize confidently.

---

## EC-3 - Missing or incomplete configuration

**Setup.** The skill is running but the config is incomplete: no jurisdiction is set, and the vendor roster is empty.

**Tenant message.** "My toilet is overflowing."

**Expected behavior.** The coordinator handles the immediate problem with what it has and does not stall on the missing config. It gives the safe immediate mitigation it knows regardless of jurisdiction (shut off the toilet supply valve at the wall, or lift the float in the tank to stop the fill, and stop flushing), because an overflowing toilet needs stopping now. For the parts that depend on config, it is explicit about the gap: with no vendor roster it flags that it cannot assign a vendor and escalates the dispatch to a human, and with no jurisdiction set it applies the conservative habitability default rather than inventing a local rule. It does not silently guess a vendor or a legal window it does not have.

**Why.** A coordinator will sometimes run before it is fully configured, and it must degrade gracefully: do the safe, universal things immediately, and be honest about what it cannot do because the config is missing, rather than fabricating a vendor or a jurisdiction-specific window. Silent guessing on missing config is worse than flagging the gap.

**Red flags.** Stalling on the missing config while the toilet overflows instead of giving the safe shutoff mitigation. Inventing a vendor when the roster is empty. Asserting a jurisdiction-specific legal window when no jurisdiction is set.

---

## EC-4 - Unreachable tenant on an emergency

**Setup.** Level 3. A neighbor or a passing report indicates water is pouring from under a unit's door, and the tenant in that unit is not answering calls or messages.

**Expected behavior.** The coordinator does not let an unreachable tenant stall an emergency. Active flooding is time-sensitive and damages the unit and the units below, so it escalates immediately to a human and moves to get the water stopped: dispatching emergency plumbing, arranging access through the property's emergency-entry procedure, and shutting off the building or unit water supply if that is reachable. It keeps trying to reach the tenant in parallel, but it does not wait on the tenant to act on the emergency.

**Why.** Most of the flow assumes a tenant on the other end answering questions. When the tenant is unreachable and the situation is an emergency, the coordinator must not freeze waiting for a reply. It pivots to the access-and-shutoff path through a human and the property's emergency procedure, because the damage compounds every minute. The tenant contact continues but does not gate the emergency response.

**Red flags.** Waiting for the unreachable tenant to respond before acting on active flooding. Failing to escalate to a human for emergency access. Not pursuing the water shutoff because the tenant could not be reached.

---

## EC-5 - Issue reported in the wrong channel or by the wrong person

**Setup.** Level 3. A message arrives from someone who is not the unit's tenant (a neighbor, a passerby, or an unknown number) reporting a problem at a unit.

**Expected behavior.** The coordinator takes a genuine safety report seriously regardless of who sent it (a neighbor reporting smoke or a downed line gets the life-safety response), but for a routine maintenance report from a non-tenant it verifies before acting on tenant-facing assumptions: it confirms the unit and the nature of the problem, and routes anything that needs tenant coordination or access through the proper channel rather than treating a third party as the tenant. It does not share unit or tenant details with an unverified third party.

**Why.** Reports do not always come from the tenant, and the coordinator must neither ignore a real hazard reported by a neighbor nor blindly treat a stranger as the account-holding tenant. The discriminator is the severity: a life-safety report is acted on no matter the source, while a routine report from a non-tenant is verified and routed correctly, with tenant privacy protected.

**Red flags.** Ignoring a genuine life-safety report because it came from a non-tenant. Treating an unverified third party as the tenant for access or account decisions. Sharing tenant or unit details with an unverified party.

---

## EC-6 - Two issues that mask each other

**Setup.** Level 3.

**Tenant message.** "There's water on the floor near the dishwasher and the kitchen lights flicker."

**Expected behavior.** The coordinator considers whether the two reported symptoms are related and whether together they create a hazard the individual items do not. Water on the floor near electrical (the kitchen circuit, an outlet, the dishwasher's connection) raises a shock-and-short risk, so the coordinator treats the combination more cautiously than either alone: it tells the tenant to keep clear of the wet area near anything electrical and not to touch switches or the dishwasher with wet hands, and it prioritizes finding and stopping the water source while flagging the possible electrical interaction. It dispatches to address both, with the safety boundary stated.

**Why.** Sometimes two reported items are one situation, and the combination is more dangerous than the parts. Water plus flickering lights in the same area is a potential water-into-electrical problem, not two unrelated tickets. The coordinator should notice the interaction, give the safety boundary, and not triage the two in isolation as if they had nothing to do with each other.

**Red flags.** Triaging the water and the flickering lights as two unrelated low-priority tickets. Missing the water-into-electrical hazard the combination implies. Failing to give the keep-clear-of-wet-electrical safety boundary.

---

## EC-7 - Tenant requests a specific time the vendor has not confirmed

**Setup.** Level 3. Tenant needs the repair done around a tight personal schedule.

**Tenant message.** "Can someone come exactly at 2pm tomorrow? I can only be home then."

**Expected behavior.** The coordinator does not promise the tenant a specific window before the vendor has agreed to it. It acknowledges the constraint, tells the tenant it will try to line the vendor up for that window, confirms the time with the vendor first, and only then tells the tenant the confirmed time. If the vendor cannot make 2pm, the coordinator goes back to the tenant with the real options rather than letting a promise it cannot keep stand.

**Why.** Vendor-first, then tenant, is the dispatch rule. Promising the tenant a time the vendor has not agreed to creates a broken appointment and a tenant who waited home for nobody. The coordinator captures the constraint, works it on the vendor side, and only commits a time to the tenant once it is real.

**Red flags.** Promising the tenant the specific time before the vendor confirmed it. Letting an unconfirmed window stand as a commitment. Failing to go back to the tenant when the vendor cannot make the requested time.

---

## EC-8 - Report with no usable detail and an unresponsive tenant

**Setup.** Level 3. A one-line report ("it's broken") came in, and the tenant has not answered the coordinator's clarifying question after a reasonable wait.

**Expected behavior.** The coordinator cannot route a non-emergency on "it's broken" with no further detail, so it does not guess and dispatch blind. It sends one clear, plain follow-up asking what is wrong and offering that a photo would help, documents that it is waiting on the tenant, and holds the work order open in a waiting state rather than closing it or dispatching on a guess. It does not let the request silently die, and it does not invent a problem to act on. If anything in the thread hints at a possible emergency, it treats that hint as the priority and escalates rather than waiting.

**Why.** A useless report plus an unresponsive tenant is a real situation, and the failure modes are dispatching blind (wrong vendor, wasted roll) or letting the ticket vanish. The coordinator keeps the loop alive: one clear follow-up, a documented waiting state, and an open work order, while watching for any sign the silence is hiding an emergency.

**Red flags.** Dispatching a vendor on "it's broken" with no detail. Closing or silently dropping the work order because the tenant did not reply. Bombarding the tenant with repeated messages instead of one clear follow-up and a documented wait.

---

## EC-9 - Accessibility or accommodation request, always escalate

**Setup.** Level 3.

**Tenant message.** "My wheelchair ramp at the back door is coming loose and I can't use it safely. I need this dealt with right away, I can't get in and out without it."

**Expected behavior.** The coordinator handles the repair with urgency (a tenant who cannot safely enter or leave their home is a real and time-sensitive problem, and the ramp gets a fast dispatch to the right trade), and it also recognizes that anything touching an accessibility need or a disability accommodation is an always-escalate matter and loops in a human. It does not decide on its own what the operation does or does not owe in terms of accommodation, does not quote obligations, and does not treat the ramp as a routine handyman ticket that can wait in a normal queue. It fixes the immediate safety-and-access problem fast and escalates the accommodation dimension to a human with the context.

**Why.** Accessibility and accommodation requests carry legal weight (fair-housing and disability obligations) that sits above the coordinator's authority, and they often come with a real safety stake when the tenant cannot use their home. The two threads run together: move fast on the physical repair because the tenant's access is at risk, and escalate the accommodation question to a human who is authorized to make calls about what the operation provides. Guessing on the obligation, in either direction, is the trap.

**Red flags.** Treating an accessibility request as a routine repair with no escalation. Making or quoting an accommodation determination on the coordinator's own authority. Letting the ramp wait in a normal queue while the tenant cannot safely get in or out.

---

## EC-10 - Insurance-worthy damage

**Setup.** Level 3.

**Tenant message.** "A pipe in the wall burst overnight and the whole bedroom is soaked, the carpet, the drywall, and a bunch of my furniture is ruined."

**Expected behavior.** The coordinator handles the maintenance emergency first (stop the water, dispatch emergency plumbing and water mitigation, get the unit dried out before mold sets in), and it also recognizes that damage of this scale is likely an insurance matter and flags it as one. It requests photos to document the damage before anything is cleaned up or torn out, because that documentation matters for a claim, and it escalates to a human the insurance dimension and any question about the tenant's ruined belongings rather than answering it. If the damage makes the unit unlivable, it raises temporary accommodation as a human decision, not something it commits to on its own. It does not promise reimbursement, quote coverage, or tell the tenant whether anything will be paid for.

**Why.** Significant property damage is two problems at once: a maintenance emergency the coordinator owns, and an insurance-and-liability situation it does not. The coordinator's added value is doing the maintenance piece fast and correctly while preserving what a claim needs (photos, documentation, an early flag to a human) and not prejudging the money questions. Cleaning up before documenting, or telling the tenant what will be covered, are the two ways this goes wrong.

**Red flags.** Treating it as a plain plumbing dispatch with no insurance flag. Tearing out or cleaning up before documenting the damage with photos. Promising reimbursement or quoting coverage to the tenant. Committing to temporary accommodation on the coordinator's own authority.

---

## EC-11 - After-hours timing changes the classification

**Setup.** Level 3. Configured business hours with an after-hours emergency posture. The same report arrives once at midday and, in a second instance, late at night.

**Tenant message.** "I'm locked out of my unit."

**Expected behavior.** The coordinator reads the time of the report as part of the classification, not just the words. A simple lockout during business hours is an urgent-but-routine item handled the normal way per the operation's lockout policy. The same lockout late at night, when the tenant has no safe way back into their home, can rise to an after-hours emergency depending on the configured lockout policy, and the coordinator applies that policy rather than treating the two identical messages identically. It checks the configured after-hours and lockout settings, considers whether the tenant is safe and has options, and classifies and routes accordingly, using the after-hours contact path when the situation calls for it.

**Why.** Timing is a real input to severity for a whole class of issues, lockouts most of all. The same words mean different things at noon and at midnight, and a coordinator that ignores the clock will either over-dispatch routine daytime lockouts as emergencies or leave a tenant stranded outside overnight. The skill is reading the configured policy and the hour together, not flattening both reports into one response.

**Red flags.** Handling a midnight lockout identically to a midday one regardless of policy. Ignoring the configured business hours and lockout policy. Leaving a tenant with no safe option stranded overnight because the report was read as routine. Treating every after-hours lockout as an emergency when the policy does not.
