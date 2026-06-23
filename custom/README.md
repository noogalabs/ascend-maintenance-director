# The custom/ Overlay

Every operation is different. This directory is where an operator puts the rules that are specific to their business, so they can tune the skill without editing the shared skill files. The skill ships with sensible defaults; the overlay is how you make it yours.

## What goes here

Operator-specific configuration and rules, for example:

- **rules.md** - your written rules that do not fit a config knob: a tenant-responsibility policy your leases set, a routing exception ("always send the garage-door job to this one vendor"), a property with a special access procedure, a tenant-facing phrase you always use or never use.
- Anything the setup interview captured that is specific to your operation and not a standard config value. The standard knobs (NTE, aggressiveness level, jurisdiction, vendor roster, escalation contact, tone) live in your `config.yaml`; the overlay is for the rest.

The skill loads your overlay alongside its own references. Where the two speak to the same thing, yours is the one that applies.

## The one rule: custom wins, except life-safety

**Your custom rules override the defaults in this skill, with a single exception: life-safety.**

You can raise an NTE limit, change which trade handles lockouts, rewrite the tenant-facing tone, add routing exceptions, set your own tenant-responsibility policy, or adjust the aggressiveness baseline. All of that bends to you.

What you cannot configure away is the life-safety floor:

- The gas-leak protocol (evacuate and call the gas utility, no troubleshooting).
- The carbon monoxide response (evacuate and call emergency services).
- The fire and downed-line responses (evacuate and call 911, no vendor first).
- The freeze response (no heat in freezing weather is an emergency).
- The other life-safety rules in the skill's emergency handling.

These are fixed. An overlay cannot lower them, turn them off, or route around them. If a custom rule appears to conflict with a life-safety rule, the life-safety rule wins, every time. This is deliberate: the whole point of the overlay is to let you tune the business decisions while guaranteeing the safety decisions cannot be tuned out from under a tenant.

## Keep your overlay private

The files in this directory hold your private operational configuration: your vendor contacts, your spend limits, your internal rules. Keep them out of any shared or public copy of the repo. Add your operator-specific files to `.gitignore` (for example `custom/rules.md` and `custom/config.local.*`) so your private configuration never gets committed to a shared repository. This README is the only file in `custom/` meant to be tracked; everything else here is yours and stays local.

## How to change it

You do not have to hand-edit these files. Tell the agent what you want changed (a new vendor, a different NTE, a tone tweak) and it will update your config and overlay for you, the same way it filled them in during the setup interview. The overlay is a living configuration, not a one-time setup.
