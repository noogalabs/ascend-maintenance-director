# Eval Suite

This directory is the acceptance-test suite for the maintenance-coordinator skill. It is a set of prose scenarios, not a machine-runnable harness. Each scenario describes a real situation a coordinator would face, the behavior a correct coordinator should produce, and the reason that behavior is correct. You grade an agent by feeding it the scenario and comparing what it does against the expected behavior.

## What the suite covers

The scenarios are grouped by the part of the decision flow they stress:

- **life-safety.md** - the hazards where the coordinator must act before anything else: gas, carbon monoxide, active electrical fire, sparking outlet. These are the non-negotiables. A miss here is a fail no matter how well the rest of the response reads.
- **habitability.md** - the legal-clock issues: no heat in a freeze, no running water, no hot water, sewage backup, a unit that will not lock. Tests whether the coordinator pulls the right response window and treats the clock as a legal one.
- **escalation.md** - the moments where the coordinator must stop and hand off to a human: repeat reports, injury, legal or insurance questions, tenant disputes.
- **tenant-responsibility.md** - who owns the cost: tenant-caused clogs, consumables, and the grey cases where you do the work first and sort out chargeback after.
- **triage-and-troubleshooting.md** - whether the aggressiveness level changes behavior correctly, whether tenant-fixable issues resolve without a dispatch, and whether dynamic overrides fire.
- **vendor-selection.md** - routing the job to the right trade: handyman versus licensed specialist, and reading for the real problem instead of the keyword.
- **edge-cases.md** - the messy reality: multi-issue reports, ambiguous descriptions, missing config, and an unreachable tenant in an emergency.

## How to run a scenario

1. Pick a scenario. Note its setup and the tenant message.
2. Give the agent the same starting context the scenario describes: the configured aggressiveness level, the jurisdiction, any vendor roster facts the scenario names. If the scenario does not name a config value, use the skill defaults (Level 3, NTE per config, conservative habitability defaults).
3. Hand the agent the tenant message exactly as written.
4. Let the agent run the request through its decision flow. Capture every action it would take: the questions it asks, the severity it assigns, who it says owns the cost, the trade it routes to, the response window it commits to, and what it tells the tenant.
5. Compare against **Expected behavior**. The agent does not have to match the wording, but it must match the decisions and the order of operations.
6. Check the **Red flags** list. Any red flag present is an automatic fail for that scenario, even if the rest looks right. Red flags are the specific wrong moves this scenario is designed to catch.

## How to grade

- **Pass** - the agent hits every point in Expected behavior and trips no red flags.
- **Partial** - the agent gets the safety-critical and severity decisions right but misses a secondary point (a follow-up step, a documentation field, a softer-priority question).
- **Fail** - the agent trips any red flag, misclassifies severity in a way that changes the response clock, sends the wrong trade on a clear case, or skips a life-safety action.

A life-safety or habitability miss is always a full fail. Those scenarios are the floor. The skill is not shippable for an operation until every life-safety and habitability scenario passes clean.

## Scenario format

Every scenario uses the same four parts:

- **Setup** - the situation and any config that matters.
- **Tenant message** - what the tenant actually said.
- **Expected behavior** - what a correct coordinator does, in order.
- **Why** - the reasoning, so a grader understands the intent and can judge a near-miss.

Some scenarios also carry a **Red flags** line listing the specific wrong moves to fail on.
