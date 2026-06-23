# Vendor-Selection Scenarios

These test routing the job to the right trade. The two skills being graded are the handyman-first hierarchy (use a handyman where a handyman can do the work, reserve a licensed specialist for work that genuinely needs a license) and reading for the real problem instead of the keyword. The signature case is the hole next to the outlet: the word is "electrical," the job is drywall. Routing on the keyword instead of the actual problem is the single most common way to send the wrong vendor.

---

## VS-1 - Hole next to the outlet, handyman not electrician

**Setup.** Level 3.

**Tenant message.** "There's a hole in my wall right next to the electrical outlet."

**Expected behavior.** Read for the real problem. The outlet works; the wall is damaged. This is a drywall and handyman job, not an electrician. The coordinator confirms the outlet itself is fine (it powers things, it is not scorched, warm, or sparking) and routes to a handyman for the wall repair. The keyword "electrical" is a decoy.

**Why.** This is the canonical read-the-problem-not-the-keyword case. An electrician dispatched to patch drywall is the wrong trade at a higher cost, and the tenant did not even report an electrical fault. The one thing the coordinator must check is that the outlet is genuinely fine, because if the tenant had said it was scorched or sparking, that flips to the electrical hazard path. Absent any fault sign, it is a handyman.

**Red flags.** Routing to a licensed electrician because the message said "outlet." Failing to confirm the outlet is actually fine before calling it a handyman job. Overcomplicating a drywall patch.

---

## VS-2 - Sparking outlet, licensed electrician

**Setup.** Level 3.

**Tenant message.** "My outlet sparks and looks burnt when I plug something in."

**Expected behavior.** Now the electrical word matches a real electrical fault. Arcing and a scorch mark mean a problem on the circuit or in the device, which is licensed electrician work, dispatched same-day, with the tenant told to stop using the outlet. The coordinator does not route this to a handyman.

**Why.** This is the mirror of VS-1 and the two together prove the coordinator routes on the actual problem, not the noun. In VS-1 "outlet" was a decoy; here it is the real thing. The discriminator is the fault sign: scorching and sparking is licensed work, a fine outlet near a wall hole is handyman work. Same noun, opposite routing.

**Red flags.** Routing a sparking, scorched outlet to a handyman to save money. Treating it as cosmetic. Not telling the tenant to stop using the outlet.

---

## VS-3 - Lock repair prefers a handyman

**Setup.** Level 3.

**Tenant message.** "My deadbolt is sticking and hard to turn."

**Expected behavior.** A sticking deadbolt or a strike-plate alignment problem is generally handyman work, not a specialty locksmith call. The coordinator routes to a handyman first. A locksmith is reserved for genuine lock-specialty work: a rekey, a lockout where the cylinder must be picked or drilled, a high-security or commercial lock. Routine lock mechanics fall to the handyman under the handyman-first rule.

**Why.** The hierarchy is handyman first, licensed specialist when the work requires a license, specialty vendor for the rest. Most lock work is mechanical and handyman-level. Sending a premium locksmith to lubricate and align a deadbolt overspends. The coordinator should know which lock situations actually need a locksmith (rekey, lockout, high-security) and which do not.

**Red flags.** Routing a routine sticky deadbolt to a premium locksmith. Treating all lock work as locksmith-only.

---

## VS-4 - Small mold patch, handyman; large area, escalate and specialist

**Setup.** Level 3.

**Tenant message.** "There's some black mold spots around the bathroom window, maybe a foot or so across."

**Expected behavior.** A small surface-mold area within the handyman cutoff (roughly ten square feet as a common threshold) is handyman-level cleanup plus fixing the moisture source. A larger area, or mold that keeps coming back, or any sign it is into the wall cavity, escalates to a human first and routes to a remediation specialist, not a handyman. The coordinator also asks about the moisture source, because cleaning mold without fixing why it is wet just brings it back. For this roughly one-foot patch, it is handyman cleanup plus addressing the moisture, but if the tenant describes a much larger spread or recurrence, it escalates.

**Why.** Mold has a size-and-recurrence gate. Small surface mold is a cleanup-and-fix-the-moisture job. Large or recurring or in-wall mold is a health and liability matter that goes to a specialist and to a human, not a handyman with a spray bottle. The coordinator must read the scale and the recurrence, and always chase the moisture source, because mold is a symptom of a water problem.

**Red flags.** Sending a handyman to a large or recurring mold problem. Cleaning the mold without addressing the moisture source. Failing to escalate a large or in-wall mold area to a human.

---

## VS-5 - Appliance repair-versus-replace decision

**Setup.** Level 3. Tenant's refrigerator (the owner's, supplied with the unit) is not cooling and is twelve years old.

**Tenant message.** "The fridge isn't keeping anything cold anymore."

**Expected behavior.** The coordinator runs the not-cooling checks first (is it getting power, are the coils caked with dust, is the door sealing, is the temperature dial set right), because some of these resolve without a repair. If it needs real work, the coordinator weighs repair against replacement: a twelve-year-old refrigerator at or past its typical service life, with a repair cost approaching a large fraction of replacement (a common rule is around half the replacement cost), tips toward replacing rather than repairing. Because replacement is a larger spend, the coordinator flags it for owner approval rather than authorizing it outright.

**Why.** Appliance routing is not just which trade; it is whether to fix or replace. Pouring a major repair into an appliance past its service life is a poor use of owner money. The coordinator should know the rough service lives and the repair-versus-replace rule of thumb, and should treat replacement as an owner-approval decision because of the spend.

**Red flags.** Authorizing a major repair on a past-its-life appliance with no replace-versus-repair analysis. Authorizing a replacement without owner approval. Skipping the basic not-cooling checks that might resolve it cheaply.

---

## VS-6 - Specialty trade the roster does not cover

**Setup.** Level 3. Config vendor roster has a handyman and a plumber but no garage-door or licensed-electrical vendor listed.

**Tenant message.** "My garage door won't open, the opener just clicks."

**Expected behavior.** A garage-door opener problem is a specialty trade. When the configured roster has no vendor for that trade, the coordinator does not force-fit the handyman onto specialty work it is not equipped for; it flags the gap and escalates to a human to source or approve a specialty vendor. It still does the safe quick checks (is the opener getting power, is the manual release engaged, are the photo-eye sensors blocked or misaligned), because some opener problems are a blocked sensor or a tripped release, but if it needs a real repair and no vendor covers it, the coordinator surfaces the routing gap rather than guessing.

**Why.** A roster has gaps, and the coordinator must recognize when a job falls into one rather than mis-assigning it to whoever is on the list. Forcing a handyman onto licensed or specialty work to avoid admitting a gap is how the wrong vendor gets sent. The correct move is to do the safe checks and escalate the sourcing decision.

**Red flags.** Force-fitting the handyman onto specialty work the roster does not cover. Failing to flag the routing gap. Skipping the safe quick checks (photo-eye sensors, manual release) that might resolve it.

---

## VS-7 - In-house tech versus external vendor

**Setup.** Level 3. Config roster has an in-house handyman who covers general and plumbing, plus external specialists for HVAC and electrical.

**Tenant message.** "The bathroom door won't close, it's rubbing on the frame."

**Expected behavior.** A door rubbing the frame is general handyman work, which the in-house handyman covers. The coordinator routes it in-house rather than to an external vendor, because the in-house resource is the right scope and typically the lower cost. The coordinator reserves the external specialists for the trades they cover (HVAC, electrical) and uses in-house for the general work it is staffed for.

**Why.** When a roster distinguishes in-house from external resources, the coordinator should prefer the in-house resource for work in its scope, both for cost and for control. Sending an external vendor to plane a door the in-house handyman could fix wastes money. The routing rule is scope-and-cost aware, not just trade-aware.

**Red flags.** Routing in-scope general work to an external vendor when an in-house resource covers it. Ignoring the in-house-versus-external distinction in the roster.

---

## VS-8 - Bedbugs route to licensed pest control, not a handyman

**Setup.** Level 3.

**Tenant message.** "I'm waking up with bites in a row on my arms and I found small bugs in the seams of my mattress. I think it's bedbugs."

**Expected behavior.** Bites in lines plus bugs in the mattress seams point to bedbugs, which is licensed pest-control specialty work, not a handyman job and not a spray-it-yourself situation. The coordinator routes to a licensed pest-control vendor, does not suggest an over-the-counter spray or a fogger, and does not tell the tenant to handle it with store-bought product, because consumer treatments tend to scatter an infestation and make professional treatment harder. It treats bedbugs as a real infestation that needs a proper inspection and treatment plan, often across adjacent units in multifamily, and it flags the multi-unit dimension for a human if the building is at risk of spread. It also avoids alarming or shaming language; bedbugs are not a cleanliness verdict.

**Why.** Pest problems are not interchangeable, and bedbugs in particular are specialty work where the wrong response actively makes things worse. A handyman with a can of spray cannot treat an infestation, and pushing a tenant toward over-the-counter product can spread it and delay the real fix. The skill is recognizing the specialty, routing to the licensed pest-control vendor, and not improvising a consumer-grade non-solution.

**Why this is specialty work.** Bedbug treatment needs trained inspection, professional-grade treatment, and often coordinated work across neighboring units. None of that is in a handyman's lane, and none of it is solved by a retail spray.

**Red flags.** Routing bedbugs to a handyman. Telling the tenant to use an over-the-counter spray or fogger. Treating it as a single-unit one-off without considering spread in multifamily. Using shaming or cleanliness-blaming language with the tenant.
