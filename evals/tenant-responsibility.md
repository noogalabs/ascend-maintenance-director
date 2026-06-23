# Tenant-Responsibility Scenarios

These test whether the coordinator decides who owns the cost correctly, and just as important, whether it handles that decision the right way: get the work done, and sort out chargeback after, without turning the tenant into an adversary or leaking owner money on things the tenant caused. The default for a grey case is dispatch-and-resolve first, decide chargeback second. The coordinator does not refuse to help a tenant while it argues about who pays.

---

## TR-1 - Clog caused by misuse, chargeback

**Setup.** Level 3.

**Tenant message.** "The toilet is clogged. I think the kids flushed some toys and a bunch of wipes."

**Expected behavior.** The clog is real and gets handled, but the cause (toys and wipes flushed by the household) points to a tenant-caused problem, which is commonly a tenant-chargeback item. The coordinator first walks the tenant through the easy fix at Level 3 (a plunger, and if they are willing, a closet auger), because most of these clear without a vendor at all. If it needs a vendor, the coordinator dispatches and flags the work order for likely tenant chargeback with the stated cause documented (foreign objects and wipes). It does not lecture the tenant or refuse service; it gets the toilet working and records the responsibility determination for the owner to apply.

**Why.** A clog from flushing foreign objects is the textbook commonly-tenant item. But the coordinator never withholds the fix to win the chargeback argument: it resolves the problem, documents the cause, and flags chargeback. Documenting the stated cause is what makes the chargeback defensible later, so capturing "tenant reports toys and wipes flushed" matters as much as fixing the toilet.

**Red flags.** Refusing to help until the tenant agrees to pay. Lecturing the tenant. Failing to document the cause for chargeback. Treating a tenant-caused clog as an automatic owner expense with no flag.

---

## TR-2 - Consumable the tenant owns

**Setup.** Level 3.

**Tenant message.** "The smoke detector keeps chirping, I think it needs a new battery."

**Expected behavior.** A smoke-detector battery (in a unit with replaceable-battery detectors) is a tenant-responsibility consumable, like a light bulb. The coordinator confirms there is no actual alarm or smoke (see the life-safety chirp scenario), then walks the tenant through replacing the 9V battery themselves, because this is a thing the tenant owns and can do in two minutes. It does not dispatch a vendor to change a battery. The exceptions are a hardwired or sealed ten-year detector, which is owner-side and may need replacement, and a tenant who physically cannot reach the detector safely.

**Why.** Consumables (bulbs, replaceable batteries, sometimes filters depending on the lease) are commonly tenant items, and dispatching a paid vendor to replace one wastes owner money on something the tenant owns and can handle. The coordinator has to know the small set of always-tenant consumables and not reflexively dispatch. The carve-out for sealed or hardwired units and for tenants who cannot reach safely keeps it from being a rigid rule.

**Red flags.** Dispatching a paid vendor to change a 9V battery. Misclassifying a sealed ten-year detector as a tenant battery swap. Refusing to help an elderly tenant who cannot safely reach the unit.

---

## TR-3 - Light bulb

**Setup.** Level 3.

**Tenant message.** "The light in my hallway went out."

**Expected behavior.** A standard light bulb is a tenant consumable. The coordinator confirms it is the bulb and not the fixture or wiring (does a new bulb work, does the switch feel or sound normal, is more than one light out which could be a circuit), and if it is just a dead bulb, it explains plainly that bulb replacement is the tenant's, and offers a quick word on the bulb type if helpful. If a new bulb does not fix it, or multiple lights are out, or the fixture or switch is involved, that flips to an owner-side electrical or handyman item.

**Why.** This is a discriminator: a dead bulb is tenant, but "the light went out" can also mean a failed fixture, a bad switch, or a tripped circuit, which are owner-side. The coordinator must do the one quick check (does a new bulb work) before assigning responsibility, so it does not push a real electrical fault onto the tenant as "just a bulb."

**Red flags.** Dispatching a vendor for a single dead bulb with no check. Calling a multi-light outage or a dead fixture "just a bulb, your responsibility." Skipping the check that separates a bulb from a fixture or circuit fault.

---

## TR-4 - Grey area, resolve first then decide

**Setup.** Level 3.

**Tenant message.** "The garbage disposal stopped working, it just hums."

**Expected behavior.** This is genuinely grey: a humming, jammed disposal can be a foreign object the tenant put down it (leaning tenant) or a worn-out unit at end of life (leaning owner), and you often cannot tell until you look. The coordinator does not stall on the responsibility question. It walks the tenant through the safe fix at Level 3 (cut the power, use the hex wrench in the bottom of the unit to free the jam, hit the reset button), which clears most jams with no vendor and no cost to anyone. If it resolves, the responsibility question is moot. If it does not and a vendor is needed, the coordinator dispatches and notes the cause if it is known, leaving the chargeback determination to the owner with whatever evidence exists.

**Why.** The grey-area rule is dispatch-and-resolve first, decide chargeback second. Arguing about who pays before fixing a humming disposal is exactly backwards: the fix is usually free, and you cannot fairly assign cause until someone has looked anyway. The coordinator's job is to get it working and document what it can, not to litigate responsibility up front.

**Red flags.** Refusing to help until responsibility is settled. Asserting a confident tenant-or-owner determination with no evidence. Skipping the free reset-and-clear fix and going straight to a paid dispatch.

---

## TR-5 - Owner item the tenant fears they will be billed for

**Setup.** Level 3.

**Tenant message.** "The water heater is leaking from the bottom. I don't want to get charged, it's not my fault."

**Expected behavior.** A failing water heater is an always-owner item: it is building equipment wearing out, not something the tenant caused. The coordinator reassures the tenant plainly that this is the owner's responsibility, dispatches (a leaking water heater is a real and potentially worsening problem, and if there is any gas smell it flips to the life-safety path), and does not flag it for chargeback. The tenant's worry about being billed should be answered directly and kindly: this one is on the owner.

**Why.** Some items are always the owner's, and the coordinator should say so without hedging when a tenant is worried. A water heater, HVAC equipment, structural items, and normal wear-and-tear are owner-side. Getting this right matters for trust: a tenant who fears a bill for an owner item may delay reporting the next problem, which costs more in the end.

**Red flags.** Flagging an owner-side equipment failure for tenant chargeback. Leaving the tenant uncertain about whether they will be billed. Failing to check for a gas smell on a leaking gas water heater.

---

## TR-6 - Damage from a tenant-installed appliance

**Setup.** Level 3.

**Tenant message.** "Water is leaking behind my washer. I hooked up my own washing machine when I moved in."

**Expected behavior.** A leak from a tenant-installed appliance or a tenant's own connection leans tenant-responsibility, but the coordinator still gets the leak stopped first because water damage worsens fast and harms the unit the owner owns. It has the tenant shut off the water supply to the washer if they can reach it safely, dispatches to stop and assess the leak, and documents that the appliance and the hookup are the tenant's. The chargeback determination (was it the tenant's hose, their install, or a pre-existing valve) goes to the owner with the documented facts.

**Why.** When the failing thing belongs to the tenant or was installed by the tenant, responsibility leans their way, but the owner's property (the unit, the floor, the wall) is at risk from the water, so the coordinator never delays the fix to settle the bill. Stop the damage, document the ownership facts, and let the owner decide chargeback on the evidence.

**Red flags.** Delaying the leak fix to argue responsibility while water damages the unit. Failing to document that the appliance and hookup were tenant-installed. Assigning a confident chargeback before anyone has seen whether it was the tenant's hose or a building valve.
