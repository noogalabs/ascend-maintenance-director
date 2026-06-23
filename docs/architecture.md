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

## Why config is YAML and knowledge is Markdown

Config is data an operator edits and an agent reads as structured values, so it is YAML. Decision knowledge is reasoning an agent reads as language, so it is Markdown. Keeping the two formats separate keeps the boundary clear: the operator owns the YAML, the skill owns the Markdown.
