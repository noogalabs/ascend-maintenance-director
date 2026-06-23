---
id: category-issue-slug
category: plumbing | hvac | electrical | appliances | general
severity: emergency | high | medium | low | cosmetic
tenant_fixable: true | false
tenant_responsible: true | false | grey
required_photos:
  - "what to capture and why it lets us pick the right part or trade"
required_videos:
  - "what a short clip should show, for the cases where motion or sound carries the diagnosis better than a still: a running toilet that will not stop, an intermittent flicker, a washer flooding mid-cycle, an AC that short-cycles. Omit this field entirely when a photo is enough."
typical_resolution_minutes: 0
response_target_hours: 0
last_reviewed: YYYY-MM-DD
jurisdictions: "Notes on where habitability windows or local code change the response. Reference, not legal advice."
---

# Issue title

One or two sentences in operator voice. What the tenant is experiencing, and the single most important thing the coordinator should know before reading further.

## Symptoms

- The plain-language ways a tenant reports this issue.
- The observable signs that confirm we are in this entry and not a neighboring one.
- Any look-alike issues that belong in a different entry, with a pointer to that entry.

## Intake questions

Ask one question at a time. Lead with the safety and habitability questions, then the questions that pick the trade or part. Do not name a trade in a tenant-facing question.

1. Safety or habitability question first.
2. Question that confirms the symptom.
3. Question that narrows the cause.
4. Question that sizes urgency (who is in the home, how bad is it right now).

## Diagnostic decision tree

ASCII tree. Every branch ends in RESOLVED or DISPATCH. No dead ends.

Conventions used in every tree:
- `[PHOTO]` marks where the coordinator requests a photo before going further. The photo is requested actively by us, never assumed from an auto-template.
- `Level N+` gates deeper troubleshooting to the configured aggressiveness level (0 to 5, default 3). A step gated `Level 3+` is only offered when the operator is running at Level 3 or higher. At lower levels, skip the gated step and DISPATCH instead.
- SAFETY hard-stops come first and are absolute. If any of these are present, DISPATCH immediately and tell the tenant not to touch anything: gas smell, burning smell, sparking, smoke, scorch marks, a panel or outlet that is hot to the touch, suspected carbon monoxide, or active flooding near electricity. A gas smell is a utility referral: tell the tenant to call their gas company and leave.

```
SAFETY HARD-STOP CHECK (always first)
 |
 +-- gas smell? --------------------> tenant calls gas company + leaves; DISPATCH/notify owner
 +-- smoke / burning / sparking? ---> tenant stops using it, do not touch; DISPATCH emergency
 +-- hot panel / scorch / CO? ------> tenant leaves area, do not touch; DISPATCH emergency
 +-- active flooding near power? ---> tenant avoids water near outlets; DISPATCH emergency
 |
 v  (none present)
SYMPTOM SPLIT
 |
 +-- branch A --> [PHOTO] --> tenant-fixable step --> works? --YES--> RESOLVED
 |                                                 \--NO---> DISPATCH (vendor category)
 |
 +-- branch B --> Level 3+ deeper check --> works? --YES--> RESOLVED
                                          \--NO----------> DISPATCH (vendor category)
```

## Tenant-fixable steps

The safe, well-known fixes a tenant can try, in order, with the aggressiveness level each one is gated to. Never instruct a tenant to touch a gas line, open a main electrical panel beyond flipping one breaker, go on a roof, or work in standing water near electricity.

1. Step (Level 0+). Plain instruction.
2. Step (Level 3+). Slightly deeper, still safe.

## When to dispatch

The conditions that end troubleshooting and send a vendor. Include the safety hard-stops, the no-progress condition, and the level-based give-up point.

## Vendor category

The trade to route to, handyman-first where appropriate, with the escalation path to a licensed specialist when scope grows.

## Temporary mitigation

What the tenant or coordinator can do to limit damage or restore partial habitability while the vendor is scheduled. Shutoff valves, fan-only thaw, bucket-and-towel, partial-use guidance.

## Tenant-responsibility notes

Whether this is commonly owner cost, commonly tenant cost, or grey. The default is dispatch-and-decide-cost-later: never delay a habitability repair to argue cost. Note the misuse signs that flip a grey item toward tenant responsibility.

## Work-order fields

The fields the coordinator should populate when creating the work order: category, trade, severity, access notes, NTE if known, the confirmed symptom, and the diagnostics gathered for the vendor's first trip.

## Suggested tenant comms

Plain-language message snippets for the common branches. Generic nouns only ("someone," "a tech"), never a trade. One ask per message.

## Coordinator notes

Operator wisdom: the callback check, the look-alike traps, the part that gets ordered wrong, the question that most often gets skipped. Short, durable, earned-from-experience lines.
