# Adoption Guide

How to put this skill into service in your operation. The skill is harness-agnostic, so the steps below are about configuration and integration, not installation of a runtime.

## Step 1 - Read the entry point

Read `SKILL.md` first. It is the contract: the eight Core Principles, the seven-stage decision flow, the 0-5 aggressiveness scale, and the communication rules. Everything else in the repo supports those. If you read nothing else, read that.

## Step 2 - Create your overlay

Copy `assets/config.template.yaml` to `custom/config.yaml`. The template is fully commented; work through it top to bottom. At minimum, set:

- **NTE limits.** The standard and emergency spend ceilings. Defaults are $500 / $1,500; adjust to your owners' tolerance.
- **Aggressiveness level.** Default 3. Raise it if you are cost-sensitive and high-volume, lower it for a high-touch portfolio.
- **Tenant-responsibility defaults.** Match your leases. Out of the box only bulbs and detector batteries default to the tenant.
- **Tone.** Your tenant-facing register and, if you want one, an outbound signature.

## Step 3 - Add your vendor roster

List your vendors under `vendors:` in the overlay, with their trades and reliability. Include in-house staff. Flag any vendor or trade that should always go to you for a decision (appliance repair-vs-replace is a common one). Note your gaps: any trade with no vendor (licensed electrician, roofer, locksmith, pest control are the usual ones) so the skill knows to flag those jobs instead of improvising.

## Step 4 - Set your jurisdiction

Set `state` and `city` so the habitability response windows resolve to your jurisdiction instead of the conservative defaults. Set `ac_is_essential_service` if you operate in a hot-climate jurisdiction where cooling is a habitability obligation. When you operate across jurisdictions, leave it conservative and let the per-property logic tighten where needed.

## Step 5 - Wire the channels in your harness

The skill decides; your harness acts. Connect it to:

- The channel tenants report on (email, SMS, a portal, voice transcripts).
- Your work-order system (read and write).
- Your vendor-contact channel.
- A path to deliver escalations to a human.

The skill does not care which tools these are. It expects the harness to give it the report, accept its decisions, and carry out the dispatch and messaging.

## Step 6 - Run propose-only, then go live

Set `go_live_immediately: false` to start. Run the skill against a sample of real reports and review its categorization, severity calls, troubleshooting, and routing before it acts on anything. When its judgment matches yours, flip `go_live_immediately: true`.

## Integration patterns

- **Advisor.** The skill recommends; a human approves every action. The most conservative way to start.
- **Co-pilot.** The skill acts within its NTE and the configured rules, escalates the rest. The common steady state.
- **Triage front door.** The skill handles intake, categorization, severity, and troubleshooting, then hands a clean, ranked, photo-backed work order to a human dispatcher.
- **Full loop.** The skill runs the whole flow including dispatch and follow-up, escalating only what the rules require. Appropriate once you trust its calls.

## Keeping it tuned

- Revisit the aggressiveness level after a few weeks against your real dispatch rate.
- Update the vendor roster as it changes; an out-of-date roster is the most common cause of a wrong route.
- Keep your jurisdiction and lease defaults current; those drive the legal-adjacent decisions.
