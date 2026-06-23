---
id: general-mold-moisture
category: general
severity: medium
tenant_fixable: false
tenant_responsible: grey
required_photos:
  - "the affected wall, ceiling, or window with a common object next to it for scale, so we can judge whether the area is under or over the maintenance threshold"
  - "a wider shot of the room, so we can see the source: a window, a pipe, a roofline, an exterior wall"
  - "any water staining, peeling paint, or bubbling near the growth, so we can tell a surface spot from the visible tip of a hidden moisture problem"
required_videos: []
typical_resolution_minutes: 10
response_target_hours: 48
last_reviewed: 2026-06-23
jurisdictions: "Several states treat persistent mold or moisture as a habitability issue, and some require disclosure or specific remediation handling. A tenant reporting health symptoms can raise urgency anywhere. Reference, not legal advice; the human owns the habitability and legal read on these reports."
---

# Mold or moisture complaint

> **SAFETY / TRIAGE HARD-STOP, read first. Every mold or suspected-mold report is escalated to a human before any dispatch.** At intake the coordinator only has the tenant's description. You cannot tell a small surface spot from the visible edge of a hidden leak, and the report may not be mold at all. So on any mold report the coordinator's whole job is: document it, capture photos, set the work order to escalate, and hand it to a human. Do not auto-dispatch a mold report, not even "a little mold on the grout." Everything below this banner, the size threshold and the routing notes, is the tool the human uses **after** escalation to decide the actual dispatch. It is not a dispatch path the coordinator runs on its own.

A tenant reports mold, mildew, a musty smell, or persistent dampness. Mold is a health-sensitive and potentially habitability-relevant report, so it always goes to a human first. The durable rule under all of it: mold is a moisture symptom, so the fix is the moisture source, never the surface.

## Symptoms

- Visible growth on a wall, a ceiling, around a window, or in bathroom grout.
- A musty or damp smell with no visible growth yet.
- Steady condensation on windows, or peeling paint and bubbling wallpaper from moisture.
- Water staining with dark spotting.
- Look-alikes that route elsewhere: growth driven by an active leak goes to the leak entry first (leak-under-sink, water-leak-from-ceiling, water-heater-leaking); growth inside HVAC ducting is an HVAC dispatch; growth only on the tenant's own belongings is not a building repair unless the source is building-related.

## Intake questions

Ask one at a time. The point of intake is documentation for the human, not a self-fix path.

1. Are you or anyone in the home having breathing trouble or an allergic reaction you connect to this? (A health symptom raises urgency.)
2. Where is it, and on what surface? A photo with something next to it for scale helps a lot.
3. Roughly how big is the area: smaller than a dinner plate, bigger, or spread across a wall?
4. Have you seen any leak, dripping, or steady dampness near that spot?
5. If it is a bathroom, is there an exhaust fan, and does it run during showers?

## Diagnostic decision tree

Every mold report ends at ESCALATE. The branches only shape what the human sees, they are not coordinator dispatch decisions.

```
SAFETY / TRIAGE HARD-STOP (always first)
 |
 +-- ANY mold or suspected-mold report --> document + [PHOTO] + ESCALATE to human. Never auto-dispatch.
 |
 v  (the branches below inform the HUMAN after escalation)
SOURCE CHECK
 |
 +-- active leak feeding the moisture? --> the leak is the real work order (see the matching leak entry).
 |                                          Mold treatment is meaningless until the source is fixed and the
 |                                          area is dry. Note a mold follow-up for after the leak is closed.
 |
SIZE CHECK (human decides dispatch from here)
 |
 +-- roughly under 10 sq ft (about a 3 ft by 3 ft patch) --> human may route as standard maintenance:
 |                                                            handyman or remediation tech, fix the moisture source.
 |
 +-- roughly over 10 sq ft, OR spreading, OR tenant health symptoms --> human routes to professional
 |                                                            remediation, not a handyman. Owner approval and
 |                                                            NTE flagged; remediation often needs testing and
 |                                                            documentation.
 |
 +-- size unclear --> [PHOTO] with a scale object before the human decides.
```

The 10-square-foot line is the common maintenance-versus-remediation threshold: below it, a contained spot is usually general maintenance once the moisture is fixed; at or above it, it points toward professional remediation. It is a routing guideline for the human, not a coordinator dispatch trigger, and never a statement to the tenant about safety.

## Tenant-fixable steps

None offered as a fix. This entry is not tenant-fixable. The only tenant-facing self-help is preventive ventilation advice the human may pass along after escalation, for example running the bathroom exhaust fan during and for about fifteen minutes after a shower. The coordinator does not coach a tenant to scrub, bleach, or clear suspected mold.

## When to dispatch

The coordinator does not dispatch a mold report. It escalates. The human dispatches, choosing standard maintenance for a small contained spot once the moisture source is addressed, or professional remediation for a large, spreading, or health-flagged report. A mold report tied to an active leak dispatches the leak first.

## Vendor category

Decided by the human after escalation. Small and contained, source fixed: handyman or a general remediation tech. Large, spreading, or health-flagged: a professional mold remediation company, with owner approval and an NTE. Mold inside HVAC: an HVAC specialist.

## Temporary mitigation

Keep the area ventilated and, if a leak is feeding it, contain and shut off the water source per the matching leak entry. Do not have the tenant paint or seal over the growth: paint over mold hides it, does not kill it, and erases the evidence the remediation tech and the human need. Fix the moisture, then treat the surface, never the reverse.

## Tenant-responsibility notes

Grey, and not the coordinator's call. Mold from a building defect, a leak, or a missing bathroom fan is owner cost. Mold from tenant behavior, chronic lack of ventilation or unreported standing moisture, can lean tenant-ward, but that determination is the human's, never the agent's. Never tell the tenant this is their cost or their fault.

## Work-order fields

- category: general (mold / moisture / air quality)
- escalate: true (always, before dispatch)
- severity: medium by default; flag higher when the tenant reports health symptoms or the area is large
- symptom: location, surface, approximate size, color, smell, presence of any leak or condensation source
- source: the suspected moisture source if known (leak, condensation, no exhaust fan, exterior wall)
- NTE and owner-approval flag set when remediation looks likely

## Suggested tenant comms

- Photo ask: "Can you send a photo of the spot with something next to it for size, and a wider shot of the room? I want to get this in front of the right person."
- Holding: "Thanks for sending that over. I am routing this to be reviewed and we will get back to you on next steps."
- Never say: any version of "that is toxic mold," "black mold," "that is dangerous," or "that is or is not harmful." The coordinator does not diagnose mold, name a mold type, or speak to health effects. Those questions go to the human.

## Coordinator notes

The one rule that protects everyone here: never auto-dispatch a mold report, and never speak to its safety. You cannot size or type mold from a text message, so you document and escalate, every time, even for "just a little grout mold." Two phrases are banned in tenant comms: "toxic" and "black mold." They make a health and legal claim the agent has no standing to make. The second durable rule is source-first: mold is what a moisture problem looks like, so if there is a leak, the leak is the work order and the mold is a follow-up; treating the surface while the source still runs just buys a week. Watch for paint-over: a tenant or a prior handyman who painted over a spot has hidden a live moisture problem, so read for staining that bleeds back through.
