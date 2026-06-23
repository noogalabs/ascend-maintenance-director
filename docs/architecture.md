# Architecture

## A skill, not a service

This is a portable Agent Skill: a bundle of files an LLM agent loads to gain a capability. There is no server, no database, no background process, and no runtime to deploy. The skill is decision knowledge. The agent that loads it brings its own harness for everything that touches the outside world.

This is a deliberate design choice, not a limitation. Property-management operations already run on a mix of channels (email, SMS, voice, a property-management platform) and an existing agent harness. A skill that shipped its own runtime would force an operator to adopt our integration choices. A skill that ships only knowledge drops into whatever harness an operation already has.

## What the harness provides

The agent running this skill is responsible for:

- **Channels.** Reading tenant messages and sending replies, however the operation communicates (email, SMS, a portal, voice transcripts).
- **Work-order state.** Creating, reading, and updating work orders, wherever they live.
- **Vendor contact.** Reaching vendors to confirm windows.
- **Scheduling and persistence.** Remembering state across an interaction, running any follow-up cadence.
- **Escalation delivery.** Getting an escalation in front of the human operator.

The skill tells the agent *what* to decide and *why*. The harness executes the *how*.

## File layout

```
SKILL.md                         Entry point: principles, decision flow, aggressiveness scale.
README.md                        Overview.
AGENTS.md                        How an agent loads and operates the skill.
LICENSE                          MIT.
references/
  decision-logic/                One file per decision-flow stage, loaded on demand.
  knowledge-base/                Per-issue troubleshooting trees.
  communication/                 Tone, templates, intake questions, photo guidance.
  schemas/                       Ideal data shapes for work orders, properties, tenants, vendors, owners.
assets/
  config.defaults.yaml           Safe conservative defaults.
  config.template.yaml           Operator-facing template, fully commented.
custom/                          Operator overlay (gitignored). Wins over defaults except life-safety.
docs/                            Architecture and adoption.
evals/                           Acceptance scenarios.
```

## Progressive disclosure

`SKILL.md` is small enough to keep in context. The `references/` files are loaded only when the agent reaches the stage that needs them. This keeps the working context lean: the agent does not carry the full habitability table or every troubleshooting tree at all times, only the principles and the flow, pulling detail as a decision demands it.

## The custom/ overlay

`custom/` is where an operation's private configuration lives: NTE limits, vendor roster, jurisdiction, tone, responsibility defaults. It is gitignored so private configuration never lands in a shared repo. Custom rules override the skill's defaults with a single exception: life-safety rules (gas, freeze, electrical hazard) are fixed and cannot be overridden. This lets an operator tune everything that is a business choice while guaranteeing the safety floor holds.

There are three ways to put something in the overlay, and choosing the right one matters because two of them freeze a file from upstream updates and one does not.

1. **A plain-English rule in `custom/rules.md`.** This is the right path for almost everything. It is a freeform file of additive instructions that the agent reads once and applies on top of all the base knowledge: a tweak to how an existing issue is handled ("for kitchen-drain clogs, always send the handyman, never treat it as an emergency"), a house rule ("no non-emergency dispatch on Sundays"), or an extra emergency trigger the operation wants ("any standing water on a finished floor is an emergency"). Because the rule sits on top of the base files rather than copying them, the base content keeps getting upstream updates. This is how you modify existing behavior without forking a file.

2. **A new file at a new path.** When the operation needs knowledge the base does not cover at all, a brand-new entry goes in `custom/` at a path that does not exist in the base (`custom/knowledge-base/general/pool-maintenance.md`, carrying a local ID). The agent finds it alongside the base entries when it scans the knowledge base. Nothing is overridden; something new is simply added.

3. **A same-path file that fully replaces a base file.** Copying a non-KB reference file (a decision-logic or communication file) to the identical relative path under `custom/` replaces the base file wholesale. This is the heavy option, reserved for a genuine top-to-bottom rewrite, because it freezes that file from upstream updates. The replacement is total, not a section-by-section merge: a partial merge would force the agent to diff and reconcile markdown, which is fragile and model-dependent, so the design chooses whole-file replacement, which is simple and visible. Prefer a rule in `custom/rules.md` for anything short of a full rewrite.

The mental test is modify versus create. Are you changing knowledge that already exists, or adding knowledge that does not? Modifying existing behavior is a rule. Adding new knowledge is a new file. A full replacement is rare and deliberate. The tradeoff of the same-path replacement is that when an upstream update changes a base file the operator has frozen, the operator has to review and fold those changes in by hand, which is why it is the last resort and a plain rule is the default.

`config.yaml` and `custom/rules.md` are the two agent-writable surfaces. When an operator states a durable preference in conversation, or answers the onboarding "anything else I should know" question, the agent records the structured part in `config.yaml` and the plain-English part in `custom/rules.md`. The agent does not invent file overrides or new KB entries on its own; those are deliberate edits an operator makes.

## Why not MCP, and why a skill rather than a service

An MCP server is the right shape for giving an agent access to a live tool or a data source: pull a tenant record, write a work order, query a vendor's calendar. This skill is none of those. It is a body of reasoning and reference material, the judgment for what to do with a maintenance report, not a connector to where the data lives. Wrapping that judgment in an MCP server would mean running a process, managing a connection, and binding the skill to one protocol, all to deliver something that is fundamentally just text the agent reads.

The same logic answers why this ships as a skill and not as a hosted service. A service forces an operator onto our runtime, our integration choices, and our uptime. A file bundle drops into whatever harness an operation already runs, costs nothing to operate, and is trivial to inspect, fork, and contribute to. Operations already own their channels and their PM platform; what they lack is the codified judgment, so that is the only thing the skill provides.

The skill and an MCP server are complementary, not competing. If an operation wants to expose its PM platform data to the agent, the right move is an MCP server for that data, with this skill supplying the knowledge of what to do once the data is in hand. One provides access; the other provides judgment.

## Roadmap (v0.2+)

These are additions under consideration that do not change the core "knowledge, not runtime" architecture.

- **Per-property memory, a second brain for each unit.** Today the skill reasons from the report in front of it. A natural next step is a durable per-property memory that carries the history that makes a coordinator good over time: recurring issues at a unit, what has already been tried and by whom, which fixes held and which did not, and a vendor history per property (who has been there, how they performed, who an owner refuses). With that memory, a third drain clog is not a fresh ticket but a known pattern, and a dispatch goes to the vendor who actually solved it last time. The memory would be data the harness persists, with the skill defining what is worth remembering and how to use it, keeping the runtime boundary intact.

- **PM-platform integration plugins.** The skill is deliberately platform-agnostic and defines work-order fields and dispatch requirements rather than knowing any one system. A v0.2 direction is a thin set of mapping plugins that translate those abstract fields onto specific platforms, with AppFolio, Buildium, DoorLoop, Propertyware, and RentVine as the first targets. These would live at the integration seam, most naturally as MCP servers the harness wires in, so the skill stays pure decision knowledge while an operation gets a clean path from its existing platform into the coordinator's flow.

- **Optional deterministic helpers.** Small utilities for the calculations that should be exact rather than reasoned: an NTE check, a habitability-deadline computation, a vendor-ranking pass. These would be optional helpers a harness can call, never a requirement for using the skill.

- **More coverage.** Additional KB entries for less common issues, more jurisdictions with statute references, and example configs for common operator profiles (a small portfolio, a mid-size one, a luxury one).

## Why config is YAML and knowledge is Markdown

Config is data an operator edits and an agent reads as structured values, so it is YAML. Decision knowledge is reasoning an agent reads as language, so it is Markdown. Keeping the two formats separate keeps the boundary clear: the operator owns the YAML, the skill owns the Markdown.
