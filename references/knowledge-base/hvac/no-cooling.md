---
id: hvac-no-cooling
category: hvac
severity: high
tenant_fixable: true
tenant_responsible: false
required_photos:
  - "the thermostat showing the mode and the set vs current temperature"
  - "the air filter, since a clogged filter is a leading cause of weak cooling and a frozen coil"
  - "the indoor coil/lines and the outdoor unit, to check for ice and confirm the outdoor unit runs"
required_videos:
  - "a short clip if the AC short-cycles, turning on and off every few minutes, so we can see the timing of the cycling that a still photo cannot show"
typical_resolution_minutes: 75
response_target_hours: 24
last_reviewed: 2026-06-23
jurisdictions: "Air conditioning is habitability only in some jurisdictions and during extreme heat. Hot-climate states and many cities treat AC as required, often above a temperature trigger near 95 to 100 degrees indoors, or for vulnerable occupants. Start with the jurisdiction-and-heat read, then run tenant checks. Reference, not legal advice."
---

# No cooling

The AC is not cooling, or it blows warm air. Whether this is a habitability emergency depends on the jurisdiction and the heat: in hot-climate areas, during extreme heat, or for a vulnerable occupant, it is urgent; elsewhere in mild weather it can be routine. So the first branch is the jurisdiction-and-heat read. After that, the safe tenant checks are the thermostat, the air filter, the breaker, and the condensate, with the frozen-coil fan-only thaw as the signature mitigation.

## Symptoms

- Warm or room-temperature air from the vents with cooling called.
- The outdoor unit is not running, or runs but no cool air inside.
- Ice on the indoor coil or on the refrigerant lines.
- Water pooling near the indoor air handler (a condensate backup, which can trip a safety switch and stop cooling).

## Intake questions

1. How hot is it inside right now, and is anyone elderly, an infant, or medically fragile in the home?
2. Is the thermostat set to Cool and below the current room temperature?
3. When was the air filter last changed, and do you see any ice on the unit or the copper lines?
4. Is there any water pooling near the indoor unit?

## Diagnostic decision tree

```
JURISDICTION + HEAT FIRST BRANCH
 |
 +-- jurisdiction treats AC as habitability AND it is extreme heat, OR a vulnerable occupant in real heat?
 |     +-- HABITABILITY: expedite dispatch; offer cooling relief/relocation per policy. Run tenant checks in parallel, do not park on them.
 |
 +-- electrical/burning smell from the unit?
 |     +-- tenant turns the system OFF; DISPATCH (do not keep running it). 
 |
 v  (not an extreme-heat habitability case, no hazard)
TENANT CHECKS (in order)
 |
 +-- [PHOTO] thermostat
 +-- (Level 0+) thermostat set to COOL and below room temp? blank/dim? --> tenant replaces thermostat BATTERIES --> cools? --YES--> RESOLVED
 |                                                                                                                          \--NO--> next
 +-- (Level 0+) [PHOTO] coil/lines --> ANY ICE on the coil or copper lines?
 |     +-- YES --> FROZEN COIL MITIGATION: tenant turns AC OFF and runs FAN ONLY several hours to thaw, then switches cooling back on
 |     |           --> cools after thaw? --YES--> RESOLVED (and replace the filter to prevent recurrence)
 |     |                                 \--NO--> DISPATCH (HVAC; likely low refrigerant or airflow)
 |     +-- NO ice --> next
 |
 +-- (Level 0+) [PHOTO] air filter --> dirty/clogged? --> tenant replaces the filter --> cools? --YES--> RESOLVED
 |                                                                                       \--NO--> next
 +-- (Level 0+) is the AC breaker tripped? tenant flips it fully OFF then ON --> cools? --YES--> RESOLVED
 |                                                                              \--NO--> next
 +-- (Level 3+) water pooling at the indoor unit (condensate full)? tenant checks the condensate pan/drain isn't obviously overflowing; if a float switch tripped, clearing standing water may restart it
 |     +-- safe and clears --> cools? --YES--> RESOLVED
 |     |                               \--NO--> DISPATCH (HVAC, condensate line)
 |     +-- (Level 0-2) --> DISPATCH (HVAC)
 |
 +-- (checks done, still warm) -----------------------------------------------------------> DISPATCH (HVAC)
```

The frozen-coil thaw is the one mitigation that both diagnoses and sometimes fixes: a coil iced over from a dirty filter or low airflow blows warm, and running it iced risks compressor damage. Thaw on fan-only first, then replace the filter. If it ices again after a clean filter, it is low refrigerant or a deeper airflow fault and goes to HVAC.

## Tenant-fixable steps

1. (Level 0+) Set the thermostat to Cool and below room temperature; replace its batteries if the screen is faint.
2. (Level 0+) If there is any ice on the coil or lines, turn the AC off and run fan-only for several hours to thaw, then switch cooling back on. Replace the filter.
3. (Level 0+) Replace a dirty air filter.
4. (Level 0+) Flip the AC breaker fully off then on.
5. (Level 3+) Check for water overflowing at the indoor unit; a full condensate pan can trip a safety switch and stop cooling.

## When to dispatch

- Extreme heat in an AC-habitability jurisdiction, or a vulnerable occupant in real heat: expedite, checks in parallel.
- The coil re-freezes after a clean filter (refrigerant or airflow fault).
- The tenant checks did not restore cooling.
- A condensate backup the tenant cannot safely clear.

## Vendor category

HVAC vendor. Low refrigerant, a re-freezing coil, a failed capacitor or compressor, and a clogged condensate line are all HVAC. An electrician only if the cause is clearly the circuit and not the unit.

## Temporary mitigation

In real heat, offer cooling relief per policy (portable fans, a window AC unit, or relocation for a vulnerable occupant with a long ETA). The fan-only thaw and the filter swap are also real fixes that can restore cooling outright.

## Tenant-responsibility notes

Owner cost for the equipment. The filter is the grey edge, same as no-heat: a coil frozen purely from a never-changed filter is still fixed at owner cost the first time with a coaching note; chronic neglect is a conversation, not an in-the-moment chargeback.

## Work-order fields

- category: hvac
- trade: HVAC
- severity: high if extreme-heat habitability or vulnerable occupant, else medium
- symptom: warm-air vs dead, ice present yes/no, thermostat/filter/breaker/condensate steps tried, indoor temp
- note: occupant vulnerability, jurisdiction AC-habitability status, re-freeze after clean filter flag

## Suggested tenant comms

- Heat check: "How hot is it inside right now, and is anyone elderly, very young, or with a health condition home? I want to set the right urgency."
- Frozen coil: "If you see ice on the unit or the copper lines, turn the AC off and run just the fan for a few hours to let it thaw, then switch cooling back on. And it is a good time to change the air filter. Let me know if that gets it cooling."
- Dispatch: "Thanks for checking. I am sending an HVAC tech out to get your cooling back."

## Coordinator notes

The jurisdiction-and-heat read sets urgency before any troubleshooting; AC is not habitability everywhere, but in hot climates and extreme heat it is, and a vulnerable occupant always raises it. The frozen-coil thaw is the signature move: it doubles as diagnosis and fix, but a coil that re-ices after a clean filter is low refrigerant and needs a tech, so do not loop the tenant on repeated thaws. The filter is the highest-yield check. Callback check: an AC we recently serviced that is warm again may be the prior fix not holding or low charge. When the system itself is failing and old (compressor or major component), gather age and pass it to the repair-vs-replace entry before committing to a big repair.
