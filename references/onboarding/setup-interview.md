# Setup Interview

This is the conversational interview the agent runs once, with the operator, to configure the skill for their operation. The output is a `config.yaml` (and a `custom/rules.md` for anything operator-specific that does not fit the config knobs). The interview is a conversation, not a form. Ask one thing at a time, explain why each setting matters, offer the default, and let the operator accept it or change it.

The order below is deliberate: safety and habitability framing first so the operator understands what cannot be configured away, then the dials that tune cost and tone, then the roster and the contacts.

---

## How to run it

- Ask one question per turn. Wait for the answer before moving on.
- For every setting, state the default and what it means in plain terms, so the operator can just say "that's fine" when it is.
- When an answer implies a follow-up, ask the follow-up before moving to the next section.
- At the end, read back the full configuration in plain language and confirm before writing it.
- Make clear up front that the life-safety rules are fixed and not part of the configuration: the operator is tuning cost, tone, roster, and jurisdiction, not the gas-leak protocol or the freeze response.
- Offer uploads wherever the operator likely already has the data. For properties, vendors, and lease responsibility, most operations have a spreadsheet or a report exported from their property-management software. Anywhere that is true, say so: "If you have this in a spreadsheet, paste it or upload it and I'll parse it, then we just fill the gaps." Parsing a file beats walking a long list question by question. After parsing, read back what you found and ask only about what is missing.

---

## What to configure now, what has a safe default, what to skip

Not everything needs an answer today. Before or during the interview, set this expectation so the operator does not feel they have to complete a long form before the skill is useful:

- **Worth configuring early (the skill runs without these, but with friction):** the vendor roster (without it, every dispatch gets flagged for a human), the escalation contact (without it, escalations have nowhere to go), and the jurisdiction (without it, habitability windows fall back to the conservative default and the skill may have to ask per property).
- **Has a solid default, change only if yours differs:** the NTE limits, the aggressiveness level, the lockout policy, the tone, and the tenant-responsibility split. These ship with safe, conservative values; accepting them is fine.
- **Fine to skip entirely for now:** individual per-property detail, per-owner vendor preferences, per-property access notes, and any custom house rules. These can be added any time by telling the agent, with no penalty for leaving them out at the start.

There is no "you must finish setup before the skill works." The defaults are real. The interview just trades friction now for fewer questions later.

---

## Section 1 - Company basics

Start with who the operation is, so the skill knows who it represents to a tenant and who to hand a problem to.

> First, the basics. What's the name of your company, and what phone and email should tenants see when I reach out on your behalf? And who do I notify when something needs a human, a name and the fastest way to reach them?

Capture:
- `company.name`
- `company.phone`
- `company.email`
- `company.escalation_contact` (name and the fastest reliable channel)
- `company.after_hours_contact` (the contact or path for emergencies outside business hours; if there is no separate one, this falls back to the escalation contact)

Explain why it matters in one line: the skill needs to know who it is speaking as, and who to escalate to, before it talks to a tenant or hits something above its authority.

---

## Section 2 - The non-negotiables (explain, do not ask)

Open by setting expectations rather than asking a question:

> Before we configure anything, one thing to know: the safety rules are fixed. A gas smell, carbon monoxide, fire, a downed power line, no heat in a freeze, no running water, a sewage backup: those get the same response no matter how we set things up. You can't turn those off, and you wouldn't want to. Everything else we're about to set is yours to tune.

Then proceed to the configurable sections.

---

## Section 3 - Not-to-exceed (NTE) spend limits

> When I dispatch a vendor, I work within a not-to-exceed limit so the owner doesn't get surprised by a bill. What should the standard NTE be for a routine job? The common default is a few hundred dollars, with a higher ceiling for emergencies so I can stop active damage without waiting for a sign-off.

Capture:
- `nte.standard` - the routine per-job ceiling.
- `nte.emergency` - the higher ceiling for emergencies where waiting causes more damage.
- Confirm the rule: anything above the NTE, and any replacement (not repair), goes to the operator for approval before I authorize it.

Follow-up if they want nuance:

> Do you want different limits for different trades, or per-property overrides? Some operations cap plumbing lower than HVAC, or give a particular property a higher ceiling. We can leave that flat for now and add overrides later.

---

## Section 4 - Troubleshooting aggressiveness

> Most problems don't actually need a truck. Before I dispatch, I can walk the tenant through a few checks that often fix it for free. How hard I push that is a dial from 0 to 5. Zero means I dispatch on everything with no troubleshooting. Five means I exhaust the checks and only dispatch when there's no other option. The default is 3, balanced: I run the standard checks, fix the easy stuff, and dispatch the rest. Where do you want to start?

Explain the trade in one line: more troubleshooting means lower owner spend but more of the tenant's time. Capture:
- `troubleshooting.default_level` - 0 through 5.
- Mention the overrides are automatic and not configurable: I always reduce depth for a frustrated tenant, an elderly or disabled tenant, a repeat within 30 days, or when an interaction runs long. The operator sets the baseline; the overrides only ever pull it down.

Follow-up:

> Want a different level for certain properties? A high-end building might want a lighter touch (a lower number), a high-volume portfolio a harder one.

---

## Section 5 - Properties and jurisdiction

> Habitability windows (how fast no-heat or no-water has to be handled) depend on where the property is. Do you want to add your properties now, or would you rather I handle all incoming work orders by default and we add property detail later? Either way, what state, and what city or cities, are your properties in?

If they want to add properties, offer the upload first:

> If you have a property list, a portfolio report, or a spreadsheet from your PM software, paste or upload it and I'll parse out the addresses, unit counts, and jurisdictions, then we just confirm and fill gaps. Faster than going one by one.

If they would rather skip per-property detail for now, that is fine: the skill manages all properties by default and asks for jurisdiction and access on a new property as needed. Either way, capture the default jurisdiction:
- `jurisdiction.state`
- `jurisdiction.cities`
- Any operator-known local rules they want noted.
- Optionally, per-property detail (address, unit count, access notes) if they chose to add it now.

Explain the framing honestly:

> I'll apply the response windows for that jurisdiction as a reference, with conservative defaults where the law isn't specific. This is operational guidance, not legal advice. If you have counsel-confirmed windows, give them to me and I'll use yours.

For AC specifically:

> Cooling is a habitability item in some places and not others, often only above a temperature. Is air conditioning a habitability obligation in your jurisdiction? If you're not sure, I'll treat it conservatively for your area.

---

## Section 6 - Vendor roster

> Now the vendors. Who do you actually use? If you have a vendor list, a spreadsheet, or even a document with names and numbers by trade, paste or upload it and I'll parse it. Otherwise we'll walk through them one at a time. For each one I need their name, the trades they cover, whether they're in-house or external, and how I reach them.

If they upload, parse it, read back what you found, and ask only about gaps. At a minimum, aim to cover a plumber, an electrician, an HVAC tech, a handyman, and a locksmith, because the skill cannot dispatch an emergency in a trade it has no vendor for. Otherwise, walk one vendor at a time. For each, capture:
- `name`
- `trades` (the trades they cover)
- `in_house` (true or false)
- `contact` (how to reach them)
- Any notes: do they accept an NTE up front, are there properties they do or do not cover.

Then map the trades:

> Let me read back the trades you've got covered: [list]. Here are the trades I don't see a vendor for: [gaps]. When one of those comes up, I'll do the safe quick checks and then escalate to you to source someone, rather than forcing the wrong vendor onto it. Is that right, or do you have someone for those I should add?

Capture the gaps explicitly so the coordinator knows to escalate rather than guess. Note the handyman-first default:

> By default I send a handyman for anything a handyman can do, and reserve the licensed specialists for work that genuinely needs a license. Does that match how you want it, or do you have trades you always want routed to a specific person?

---

## Section 7 - Escalation contact

If you captured the escalation and after-hours contacts back in company basics, confirm them here rather than re-asking. Otherwise:

> When something is above my authority (a spend over the limit, a legal or insurance question, an injury, a dispute, a vulnerable tenant in a bad spot) who do I hand it to, and how do I reach them fast?

Capture (these map to the same `company.escalation_contact` / `company.after_hours_contact` fields from Section 1):
- `escalation.contact_name`
- `escalation.contact_method` (the fastest reliable channel)
- `escalation.after_hours` - is there a different contact or path outside business hours, especially for emergencies.

Confirm the rule:

> I'll escalate with the full context attached so you're not starting from scratch, and I won't sit on an emergency waiting for a reply: I'll take the minimum safe action to stop harm and escalate the rest.

---

## Section 8 - Business hours and after-hours posture

> What are your normal business hours, and how should I handle emergencies outside them? Lockouts especially: is an after-hours lockout an emergency you want handled right away, or does it wait until morning?

Capture:
- `business_hours`
- `after_hours.emergency_handling`
- `after_hours.lockout_policy`

---

## Section 9 - Tone and tenant-facing voice

> How do you want me to sound with tenants? The default is warm and direct: plain language, no trade jargon, one question at a time, acknowledge fast even when I can't fix fast, and never blame the tenant. Do you want that, or something more formal, or anything specific I should always say or never say?

Capture:
- `comms.tone` (default: warm-direct)
- `comms.always_include` (anything they want in every message, like a name or company)
- `comms.never_say` (anything off-limits)
- `comms.languages` (if tenants need more than one)

Note the persona if the operation messages under a specific name:

> Do tenant messages go out under a specific name or company? I'll sign as that consistently.

---

## Section 10 - Tenant responsibility and the disclosure setting

First, the who-pays split. Offer the lease upload, because it is faster and more accurate than a list:

> Who pays for what is usually written in your lease. If you have a standard lease or template, paste or upload it and I'll pull the maintenance-responsibility clauses, then we confirm. Otherwise I'll walk a short list: do your leases put things like light bulbs, detector batteries, filter changes, or minor drain clogs on the tenant?

Capture the responsibility split into the `tenant_responsibility` keys (`light_bulbs`, `smoke_detector_batteries`, `co_detector_batteries`, `hvac_filters`, `clogs`, `garbage_disposal_jams`, `broken_windows`, `pest_single_family`, `pest_multifamily`, `default`). Each is `owner`, `tenant`, or `grey` (decided by cause, dispatch-and-chargeback). The lease is the final word; default the rest to owner.

Then the disclosure setting, which is its own deliberate question:

> One more on responsibility, and this one is your call. When a repair turns out to be the tenant's cost under the lease, do you want me to tell the tenant that before I dispatch, or never bring up fault or cost with the tenant at all? My default is never: I don't tell a tenant "this is on you" on my own authority, because a wrong or premature charge call inflames the situation and the billing gets sorted by a human afterward. The other option is to give the tenant a soft heads-up before I dispatch, using a neutral script, so there's no surprise on the invoice. Which do you want?

Capture:
- `tenant_responsibility_disclosure` - `never` (the default and recommended setting: the skill never tells a tenant a repair is their fault or cost, and routes any billing question to a human) or `notify_before_dispatch` (the skill gives a neutral, pre-dispatch heads-up that a cost may apply, without assigning blame).

Explain the framing honestly:

> Whichever we pick, I never argue fault with a tenant and I never quote them a dollar amount on my own. The setting only decides whether I give a neutral heads-up that a cost may apply before the work happens. Disputes still go to a human either way.

---

## Section 11 - Read back and write

End by reading the whole configuration back in plain language:

> Here's what I've got: [summarize company basics and contacts, NTE, aggressiveness level, jurisdiction and properties, vendors and gaps, escalation and after-hours contacts, hours, tone, the responsibility split, and the disclosure setting]. Does that all look right?

On confirmation, write `config.yaml` with the captured values, and write any operator-specific rules that did not fit a config knob into `custom/rules.md`. Remind the operator:

> Anything in your custom rules wins over my defaults, with the one exception we started with: the life-safety rules are fixed. You can change vendors, limits, jurisdiction, and tone any time by telling me, and I'll update the config.
