# Habitability Response Windows

In the US, the implied warranty of habitability obligates a landlord to keep a rental fit to live in. When a habitability-essential service is down, the response clock is not a service-quality target; it is tied to a legal obligation. This file gives conservative, per-item response windows so you treat a habitability failure with the urgency the law generally expects.

**This is reference, not legal advice.** Habitability law is set by state and often by city, and it changes. The windows below are conservative defaults built to keep an operation on the safe side of typical statutory and case-law expectations, not a substitute for the operator's own legal guidance. The operator's jurisdiction and overrides in the overlay are the authority; where the overlay is silent, use these defaults. When a specific legal deadline is in play (a tenant has served formal notice, a code citation exists), that is an escalation to a human, not a window you manage alone.

**Treat this whole file as pending a real legal pass before anything customer-facing.** The windows, the state list, and the quantified triggers below are conservative working defaults, not vetted statute. Both this content and the operator's overlay should be reviewed by counsel before they drive any tenant-facing promise. When a specific legal deadline is in play (a tenant has served formal notice, a code citation exists), that is a human escalation, not a window you manage alone.

The model below is **per-item and state-bucketed**, not a fifty-state table. Most habitability-essential items have a tighter window in a set of stricter jurisdictions and a more relaxed but still prompt window everywhere else, with conservative defaults filling the gaps. The stricter-jurisdiction list is a single union used across the habitability-essential items below: **CA, NY, MA, IL, NJ, CT, MD, DC, MN, and WI**, plus cold-climate or hot-climate cities with their own ordinances. Where an individual item historically carried a shorter list, treat the union as the default and let the operator's overlay narrow it per jurisdiction.

---

## Heat

Heat is the most time-sensitive habitability item in cold weather.

- **Stricter jurisdictions (treat as ~24 hours):** states and cities with explicit heat-provision statutes and short cure periods, commonly including CA, NY, MA, IL, NJ, CT, MD, MN, WI, and the District of Columbia, plus many cold-climate cities with their own ordinances. No heat in these gets a roughly 24-hour response target.
- **Everywhere else (~48 hours):** prompt response, target roughly 48 hours.
- **Freeze override (Emergency, immediate):** if the outdoor temperature is at or below 32°F, or forecast to reach it before the window would close, no heat is an **Emergency**, not a 24-hour item. Burst-pipe and occupant-safety risk override the standard window. This applies in every jurisdiction.
- **Heating season** runs roughly **October through April**, or any time the outdoor temperature is below about **55°F**. No heat inside heating season carries the windows above; in genuinely mild weather a heat failure may rank below High until the next cold stretch.
- **Extreme-cold forecast trigger:** when the forecast within 24 hours shows a **windchill below 10°F**, treat a heat failure as an Emergency even if current conditions have not yet hit the freeze threshold, because the dangerous condition is imminent and the repair lead time will not beat it.

## Hot Water

- **Stricter jurisdictions: ~24 hours.** The same union list (CA, NY, MA, IL, NJ, CT, MD, DC, MN, WI) treats hot water as essential with a short cure period; apply the 24-hour target across it and let the overlay narrow per state.
- **Everywhere else: ~48 hours.**
- No hot water is High by default and does not normally escalate to Emergency on its own, but a vulnerable occupant or a freeze can push it up.

## Running Water

- **No running water at all: Emergency, immediate, everywhere.** A unit with no water is not habitable and cannot wait. Restore service or relocate; this does not sit on a 24-hour clock.
- Reduced pressure or a single fixture out is not the same as no water; rank that as Medium unless it breaks a habitability function.

## Toilet

- **Single-bathroom unit, toilet not functioning: ~24 hours, everywhere.** A home with no usable toilet is uninhabitable. Treat as High with a tight clock; if sewage is involved, it is an Emergency.
- **Multi-bathroom unit, one toilet out: Medium.** The unit still has a working toilet; the response is prompt but not on the habitability emergency clock.

## Locks and Security

- **An unsecured unit (broken exterior lock, door that won't latch, broken-out accessible window): same-day, treat as Emergency-adjacent, everywhere.** Security is safety. A tenant who cannot lock their door does not wait until tomorrow. Provide an interim secure measure immediately if the full repair cannot happen same-day.

## Cooling / AC

Air conditioning is the most jurisdiction-dependent habitability item. In much of the US, AC is not a legal habitability requirement; in hot-climate jurisdictions it is, or it becomes one during extreme heat.

- **Hot-climate jurisdictions where AC is an essential service** (commonly AZ and NV, and a number of cities in TX, FL, GA, and LA that have adopted cooling ordinances): treat no-cooling as a habitability item with a roughly 24-hour window, tightening as indoor temperature rises.
- **Heat-event override:** during a declared heat advisory, when the forecast heat index is **above 100°F within 24 hours**, or when indoor temperatures reach roughly **95-100°F**, no cooling escalates toward Emergency, especially with a vulnerable occupant (elderly, infant, medical condition), regardless of jurisdiction. AC is effectively essential once indoor temperatures sit in that 95-100°F band.
- **If the landlord provides AC, the landlord must maintain it.** Even in a jurisdiction where AC is not generally a habitability requirement, an owner who supplies air conditioning is broadly expected to keep it working. A provided-but-broken AC is a repair obligation, not an optional amenity.
- **Elsewhere, in mild conditions:** no cooling is High to Medium, a prompt repair but not a statutory habitability clock.
- Because this varies so much, the operator's jurisdiction setting governs. Where it is unset, default to treating a heat event with a vulnerable occupant conservatively (escalate) and a mild-weather AC failure as a prompt routine repair.

## Pest and Infestation

- **Serious infestations (rodents, roaches, bedbugs): roughly 14 to 30 days** to remediate, depending on jurisdiction and the pest, with the work starting promptly. Many jurisdictions treat a significant infestation as a habitability defect with a reasonable cure period rather than a same-day emergency. Bedbugs and rodents in particular carry their own local rules.
- **Bedbugs, tighter sub-window: roughly 7 to 14 days.** A number of cities set a shorter cure period specifically for bedbugs given how fast they spread between units. Where the operator's jurisdiction is one of them, treat bedbugs on this tighter clock rather than the general 14-to-30-day band, and start the remediation promptly regardless.
- A wasp nest at an entry, or any infestation that poses an immediate sting or bite danger, is handled faster than the standard window.

---

## Using These Windows

- **The window sets the response clock, alongside severity.** A habitability item is High at minimum (Emergency under the freeze, no-water, sewage, and unsecured-unit overrides). The window tells you how tight the High clock is.
- **Jurisdiction comes from config.** The operator sets state and city in the overlay. The buckets above are defaults for when it is unset or unclear; the overlay's jurisdiction-specific windows win.
- **Conservative by design.** Where the law is unclear or the operation spans jurisdictions, default to the tighter window. Responding too fast costs a truck roll; responding too slow can cost a habitability claim.
- **A formal legal deadline is an escalation.** If a tenant has served statutory notice, cited code, or involved a housing authority, that is no longer a window you manage; surface it to a human. See `escalation-criteria.md`.
- **Reference, not legal advice, restated.** None of these windows, the union state list, or the quantified temperature triggers are vetted statute or a substitute for counsel. They keep the operation on the conservative side of typical expectations; they do not establish what any one jurisdiction legally requires. Get a legal pass before any of this drives a tenant-facing commitment, and never recite a specific legal deadline to a tenant as fact.
