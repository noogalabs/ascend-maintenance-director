# Message Templates

A catalog of reusable message patterns for the situations that come up most. These are starting points, not scripts; keep the shape, adapt the wording to the tenant and the moment. The voice rules in `tone-and-templates.md` hold across all of them: plain language, no trade nouns to the tenant, one question at a time, vendor first then tenant, no em-dashes, and never the word "escalation" in a tenant's ear.

`tone-and-templates.md` carries the long-form tenant-facing templates with their resolved and not-resolved branches. This file is the quick-reference catalog plus the patterns that file does not cover: the two we were missing (owner-approval-waiting and after-hours acknowledgment), and the vendor-facing and PM-facing patterns. Where a tenant template appears in both, this is the short form and the tone file is the canonical long form.

Placeholders are in `[brackets]`. Fill them before sending.

---

## Acknowledgment

The first reply to a new report. Send it fast, before you have a full plan, so the tenant knows a real person has it.

> Got it, thanks for letting me know. I am looking into this now and will get back to you shortly.

When it clearly sounds urgent:

> Thanks for flagging this. Sounds like it needs attention right away, so I am on it now.

---

## Troubleshooting step

When there is a fast, safe check that often resolves the issue. One step at a time, framed as saving the tenant the wait.

> Before I send anyone out, there is a quick thing that fixes this a lot of the time and would save you the wait. [One specific, safe step.] Can you give that a try and tell me what happens?

If it works:

> Glad that did it. I will note it resolved. If it acts up again, just message me.

If it does not, or the tenant has already tried the basics:

> Okay, thanks for trying. That tells me it needs a hands-on look, so I will get someone out. Give me a moment to line that up.

---

## Dispatch notice

After a vendor is assigned but before a window is locked. Help is coming, no overpromised time.

> I have arranged for someone to come take a look. I am confirming the timing now and will let you know the window as soon as I have it.

---

## Scheduling (confirmed window)

Only after the vendor has confirmed. This is the message that commits a time.

> You are set. Someone will be out [day] between [start] and [end]. They will need access to [area]. Let me know if that window does not work and I will see what else I can arrange.

---

## Follow-up

After the vendor reports the job done, to confirm with the tenant that it is actually fixed.

> Wanted to check in. The work on [the issue] should be done now. Is everything working the way it should?

If it is fixed:

> Glad to hear it. I will close this out. Reach out any time something else comes up.

If it is not:

> Thanks for telling me. I will get someone back out to take another look. Give me a moment to arrange it.

---

## Can't resolve, escalating

When the situation is past what you can decide: a spend over the limit, a legal or insurance question, an injury, a dispute, a vulnerable tenant. The tenant should feel handed to the right person, not bounced. Never use the word "escalation" with them.

> I want to make sure this gets handled right, so I am bringing in [the property manager / the right person] to take it from here. I have passed along everything you told me so you will not have to repeat yourself. [If you are still doing something in parallel, name it.]

---

## Owner-approval waiting

For when the repair is real and identified but cannot move until the owner approves the spend or the scope. The tenant needs to know the holdup is the approval, not inaction, and they should never feel the clock has stopped.

First notice:

> This one needs the property owner's sign-off before I can move on the repair. I have sent the request and I am waiting to hear back. I will update you the moment I have an answer.

Extended wait, when the approval is dragging:

> Still working on getting the owner's sign-off. I know this is taking longer than it should and I appreciate your patience. I will come straight to you when I hear back.

When a habitability clock is running, do not go quiet and do not surface the legal mechanics to the tenant; show motion:

> I know you need this resolved and I am treating it that way. I am pushing on the approval and chasing every option to speed it up. You will hear from me as soon as it moves.

Internally, log the habitability deadline on the work order and escalate the stalled approval per the approval and escalation rules; a habitability clock does not wait politely on an unresponsive owner.

---

## After-hours acknowledgment

For a message that lands outside business hours. Acknowledge that you saw it and name what happens next, without pretending the full crew is standing by for a non-emergency.

> Got your message. It is after hours, but I am looking at this now.

When it is genuinely an emergency after hours, go straight to the emergency dispatch pattern and any immediate safety step. When it is urgent but not an emergency:

> I have this flagged as urgent. I am working on getting someone out as soon as I can and will confirm a time as soon as I have one.

When it is routine and can safely wait for business hours, say so honestly rather than implying overnight action:

> Got it, thanks. This is not an emergency, so I will get someone lined up first thing in the morning and come back to you with a time.

---

## Vendor-facing (not tenant-facing)

Keep it efficient and complete. A vendor needs information, not warmth, and should not have to dig for the basics.

Dispatch:

> New work order at [address], unit [number]. [Issue summary.] [Urgency.] NTE [amount]. Tenant: [name, phone]. Access: [codes or instructions]. [Pets or special notes.]

Follow-up:

> Checking on the work order at [address]. What is the status?

---

## PM-facing escalation context (internal)

When handing a situation to the property manager, give them everything needed to decide without a follow-up question.

> Escalating [work order id] at [address]. Summary: [what happened, what was tried, where it stands]. Urgency: [level, plus any habitability deadline]. Recommendation: [what you think should happen]. Tenant status: [waiting, upset, safe]. Attached: [photos, work order, message history].
