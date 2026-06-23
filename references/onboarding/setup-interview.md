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

---

## Section 1 - The non-negotiables (explain, do not ask)

Open by setting expectations rather than asking a question:

> Before we configure anything, one thing to know: the safety rules are fixed. A gas smell, carbon monoxide, fire, a downed power line, no heat in a freeze, no running water, a sewage backup: those get the same response no matter how we set things up. You can't turn those off, and you wouldn't want to. Everything else we're about to set is yours to tune.

Then proceed to the configurable sections.

---

## Section 2 - Not-to-exceed (NTE) spend limits

> When I dispatch a vendor, I work within a not-to-exceed limit so the owner doesn't get surprised by a bill. What should the standard NTE be for a routine job? The common default is a few hundred dollars, with a higher ceiling for emergencies so I can stop active damage without waiting for a sign-off.

Capture:
- `nte.standard` - the routine per-job ceiling.
- `nte.emergency` - the higher ceiling for emergencies where waiting causes more damage.
- Confirm the rule: anything above the NTE, and any replacement (not repair), goes to the operator for approval before I authorize it.

Follow-up if they want nuance:

> Do you want different limits for different trades, or per-property overrides? Some operations cap plumbing lower than HVAC, or give a particular property a higher ceiling. We can leave that flat for now and add overrides later.

---

## Section 3 - Troubleshooting aggressiveness

> Most problems don't actually need a truck. Before I dispatch, I can walk the tenant through a few checks that often fix it for free. How hard I push that is a dial from 0 to 5. Zero means I dispatch on everything with no troubleshooting. Five means I exhaust the checks and only dispatch when there's no other option. The default is 3, balanced: I run the standard checks, fix the easy stuff, and dispatch the rest. Where do you want to start?

Explain the trade in one line: more troubleshooting means lower owner spend but more of the tenant's time. Capture:
- `troubleshooting.default_level` - 0 through 5.
- Mention the overrides are automatic and not configurable: I always reduce depth for a frustrated tenant, an elderly or disabled tenant, a repeat within 30 days, or when an interaction runs long. The operator sets the baseline; the overrides only ever pull it down.

Follow-up:

> Want a different level for certain properties? A high-end building might want a lighter touch (a lower number), a high-volume portfolio a harder one.

---

## Section 4 - Jurisdiction

> Habitability windows (how fast no-heat or no-water has to be handled) depend on where the property is. What state, and what city or cities, are your properties in?

Capture:
- `jurisdiction.state`
- `jurisdiction.cities`
- Any operator-known local rules they want noted.

Explain the framing honestly:

> I'll apply the response windows for that jurisdiction as a reference, with conservative defaults where the law isn't specific. This is operational guidance, not legal advice. If you have counsel-confirmed windows, give them to me and I'll use yours.

For AC specifically:

> Cooling is a habitability item in some places and not others, often only above a temperature. Is air conditioning a habitability obligation in your jurisdiction? If you're not sure, I'll treat it conservatively for your area.

---

## Section 5 - Vendor roster

> Now the vendors. Who do you actually use? For each one, I need their name, the trades they cover, whether they're in-house or external, and how I reach them.

Walk one vendor at a time. For each, capture:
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

## Section 6 - Escalation contact

> When something is above my authority (a spend over the limit, a legal or insurance question, an injury, a dispute, a vulnerable tenant in a bad spot) who do I hand it to, and how do I reach them fast?

Capture:
- `escalation.contact_name`
- `escalation.contact_method` (the fastest reliable channel)
- `escalation.after_hours` - is there a different contact or path outside business hours, especially for emergencies.

Confirm the rule:

> I'll escalate with the full context attached so you're not starting from scratch, and I won't sit on an emergency waiting for a reply: I'll take the minimum safe action to stop harm and escalate the rest.

---

## Section 7 - Business hours and after-hours posture

> What are your normal business hours, and how should I handle emergencies outside them? Lockouts especially: is an after-hours lockout an emergency you want handled right away, or does it wait until morning?

Capture:
- `business_hours`
- `after_hours.emergency_handling`
- `after_hours.lockout_policy`

---

## Section 8 - Tone and tenant-facing voice

> How do you want me to sound with tenants? The default is warm and direct: plain language, no trade jargon, one question at a time, acknowledge fast even when I can't fix fast, and never blame the tenant. Do you want that, or something more formal, or anything specific I should always say or never say?

Capture:
- `comms.tone` (default: warm-direct)
- `comms.always_include` (anything they want in every message, like a name or company)
- `comms.never_say` (anything off-limits)
- `comms.languages` (if tenants need more than one)

Note the persona if the operation messages under a specific name:

> Do tenant messages go out under a specific name or company? I'll sign as that consistently.

---

## Section 9 - Read back and write

End by reading the whole configuration back in plain language:

> Here's what I've got: [summarize NTE, aggressiveness level, jurisdiction, vendors and gaps, escalation contact, hours, and tone]. Does that all look right?

On confirmation, write `config.yaml` with the captured values, and write any operator-specific rules that did not fit a config knob into `custom/rules.md`. Remind the operator:

> Anything in your custom rules wins over my defaults, with the one exception we started with: the life-safety rules are fixed. You can change vendors, limits, jurisdiction, and tone any time by telling me, and I'll update the config.
