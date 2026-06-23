# Maintenance Coordinator Skill

A portable Agent Skill that turns any LLM agent into a residential maintenance coordinator. Bring your own harness: this is a file bundle of decision knowledge, not a server or an app. Point your agent at it and it gains the judgment to take a tenant's maintenance report, rank it, decide who pays, troubleshoot it, route it to the right vendor, dispatch it, and follow it to a closed work order.

## What it is

The skill carries the things that are expensive to get right in property maintenance:

- A seven-stage decision flow from a tenant's first message to a verified-closed work order.
- A 0-5 troubleshooting aggressiveness dial that trades dispatch cost against tenant time, with dynamic overrides for frustrated, elderly, or repeat-issue tenants.
- Severity and emergency classification, including the life-safety rules that never bend (gas, freeze, electrical hazard).
- Habitability response windows grounded in how US habitability law generally works, conservative by design.
- A tenant-vs-owner responsibility matrix, NTE-gated owner-approval rules, and a handyman-first vendor selection hierarchy.
- A per-issue troubleshooting knowledge base, communication templates, and data schemas (provided alongside this core).

## What it is not

It is not a lawyer and not a contractor. It routes serious electrical, gas, and structural work to licensed vendors instead of troubleshooting it, and it surfaces legal and liability questions to a human. It does not include a runtime, a database, or an integration; your harness provides the channels for reading tenant messages, sending replies, and writing work orders.

## Scope (v0.1)

- **US only.** Habitability windows and responsibility defaults are built around US norms.
- **Residential.** Built for residential rentals, not commercial property.
- **Reactive maintenance.** Tenant-reported problems and the loop to close them, not preventive or capital planning.

## Getting started

1. Read `SKILL.md`. It is the entry point and carries the core principles, the decision flow, and the aggressiveness scale.
2. Copy `assets/config.template.yaml` to `custom/config.yaml` and set your NTE limits, vendor roster, jurisdiction, and tone. See `docs/adoption-guide.md`.
3. Load the skill into your agent harness and run it against a few real reports in propose-only mode before going live.

The `references/decision-logic/` files are loaded on demand when the agent reaches the relevant decision; you do not need to read them top to bottom.

## Roadmap

A couple of directions under consideration for a later version, neither of which changes the "knowledge, not runtime" design:

- **Per-property memory, a second brain for each unit.** A durable history per property: recurring issues, what has already been tried and by whom, which fixes held, and a vendor history per unit. With it, a third drain clog reads as a known pattern rather than a fresh ticket, and a dispatch can go to the vendor who actually solved it last time. The harness persists the memory; the skill defines what is worth remembering and how to use it.
- **PM-platform integration plugins.** Thin mapping plugins that translate the skill's abstract work-order fields onto a specific platform, with AppFolio, Buildium, DoorLoop, Propertyware, and RentVine as the first targets. These live at the integration seam (most naturally as MCP servers a harness wires in), so the skill stays pure decision knowledge while an operation gets a clean path from its existing platform into the flow.

See `docs/architecture.md` for the fuller version.

## License

MIT. See `LICENSE`. Permissive on purpose: build on it, fork it, embed it, no copyleft obligations.

Built clean-room from operational property-management knowledge and public-domain facts about standard troubleshooting and US habitability norms. Run propose-only against a sample of real reports before going live.

Built clean-room from operational property-management knowledge and public-domain facts about standard troubleshooting and US habitability norms.
