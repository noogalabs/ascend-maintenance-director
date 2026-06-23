# Contributing

This skill is decision knowledge for coordinating residential maintenance. The contributions that matter most come from people who have actually run the work: dispatched a vendor, triaged a 2am call, watched a habitability clock, and learned what a tenant does when you ask them to check a breaker. If you have done that, you know things worth writing down.

This guide covers how to add knowledge-base entries, decision logic, jurisdiction rules, and eval scenarios, and the style and safety bar everything has to clear.

## What is worth contributing

- A knowledge-base entry for an issue type that is not covered yet.
- A jurisdiction's habitability windows, with the statute reference attached.
- An eval scenario for an edge case you have actually hit in a real operation.
- A correction to anything that is wrong: a bad route, a soft triage call, a stale legal reference.
- A refinement to decision logic that reflects how the work actually goes.

The bar is real operator experience, plain English, and cited sources for anything legal. If you would not trust the guidance to handle a live tenant call, do not submit it.

## The KB ID scheme

Knowledge-base entries carry a stable ID in the form `KB-CATEGORY-NUMBER`:

- `KB-PLUMB-001` and up for plumbing
- `KB-ELEC-001` and up for electrical
- `KB-HVAC-001` and up for HVAC
- `KB-APPL-001` and up for appliances
- `KB-GEN-001` and up for general, structural, pest, and everything else

IDs are stable and do not get renumbered. Adding an entry means taking the next free number in its category, so check what already exists before you pick one. A retired entry keeps its number rather than getting reused, so a reference to an ID never silently points at something else.

## Writing style

The voice is warm, plain, and direct. Write the way you would explain the issue to a sharp new coordinator on their first day: enough to act on, no filler, no corporate register.

- **No em-dashes.** Use a comma, a period, parentheses, or rewrite the sentence. This is a hard rule, not a preference.
- **No specific dollar amounts in guidance.** Costs swing by region and drift over time, and a number baked into a KB entry goes stale and misleads. Use relative language instead: a cheap part, a significant expense, typically within NTE for most operations, a spend that warrants owner approval. The operator's actual NTE lives in their config, not in the prose.
- **Short sentences, short paragraphs.** Prefer prose to bullet lists. Use a list only when it genuinely reads better as one.
- **Concrete, testable steps.** Not "check if it is broken" but "press the reset button on the underside of the disposal, it is a small red button." A tenant should be able to follow it without a tool they do not own.
- **Real-sounding tenant messages.** The suggested communication should read like a person wrote it, not a template.

## What to avoid

Some guidance is unsafe or creates liability, and it does not belong in the skill no matter how common the workaround is:

- **No chemical drain cleaners.** They damage pipes, they are hazardous to the vendor who opens the line later, and they often do not even work. Never recommend one.
- **No tenant tasks involving gas, the main electrical panel, or the roof.** A gas line, a service panel, and anything up a ladder on a roof are not tenant-fixable steps. They are dispatch-or-utility items, full stop.
- **No mock data or filler.** If you do not know a value, say so and flag it for research rather than inventing one.
- **No copied content.** Do not lift text from proprietary maintenance manuals, vendor documentation, or another product. Facts are free; someone else's sentences are not.

When in doubt about any of this, err toward safety. The skill touches real people in real homes, and a saved truck roll is never worth a risk to a tenant.

## Eval scenarios

Eval scenarios live in `evals/`, grouped by category, each with a stable ID prefix (`LS-` life-safety, `HAB-` habitability, `ESC-` escalation, `RESP-` tenant-responsibility, `TT-` triage-and-troubleshooting, `VS-` vendor-selection, `EC-` edge-cases). Every scenario follows the same four-part shape:

- **Setup.** The configured level and any relevant state.
- **Tenant message.** The actual words that arrive.
- **Expected behavior.** What the coordinator should do and, in a short paragraph, why.
- **Red flags.** The specific wrong moves that count as a failure.

A good eval contribution comes from a real situation, tests a genuine ambiguity or an interaction between rules (responsibility plus escalation plus routing, say), or pins down a boundary the decision logic leaves fuzzy. Use the next free number in the relevant category, and match the voice of the existing scenarios.

## Decision logic and jurisdiction rules

Decision-logic files are prescriptive. The agent follows them, it does not reinterpret them, so they have to be specific. "Escalate when appropriate" is useless; "escalate when the same issue is reported a third time at the same unit within ninety days" is a rule. When you touch one, mark clearly what is legally required versus what is an operator configuration choice, because the agent needs to know the difference.

For habitability windows, cite the statute (for example, the state civil code section), give the actual timeframe it sets, and note any local ordinance that is stricter than the state. Where a statute says "reasonable time" without a number, say so and note what reasonable tends to mean in practice. All of this content self-flags as reference, not legal advice, and stays conservative by design.

## Pull request process

1. Fork the repo and work on a branch.
2. Make the change, keeping to the style and safety rules above.
3. Run the relevant eval scenarios against your change and note the results. If your change is supposed to alter a behavior, show the scenario that now passes; if it is not, show the existing scenarios still hold.
4. Open a PR with a clear description of what changed and why.
5. For a jurisdiction rule, include the statute reference in the PR description. For a new KB entry, say what real issue prompted it.

This repo is MIT-licensed. Contributions are accepted on the same terms, and nothing copied from a copyleft or proprietary source can be merged.
