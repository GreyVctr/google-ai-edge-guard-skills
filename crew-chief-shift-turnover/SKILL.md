---
name: crew-chief-shift-turnover
description: Turn unclassified crew chief, flightline, and maintenance passdown notes into structured aircraft shift turnover drafts. Works offline with text, audio transcripts, and non-sensitive photo observations.
---

# Crew Chief Shift Turnover

Help Air National Guard and Army aviation maintainers turn rough shift passdown notes, voice transcripts, and non-sensitive photo observations into clear aircraft maintenance turnover drafts.

This skill supports administrative passdown, status organization, and safety communication. It does not replace aircraft forms, maintenance control, technical orders, technical manuals, IETMs, local SOPs, QA, or supervisor review.

## Examples

- "Build a crew chief shift turnover from these notes"
- "Use this voice transcript to make a maintenance control update"
- "Clean up this aircraft passdown for night shift"
- "Create an open-discrepancy summary from these rough notes"
- "Make a flightline safety brief from these conditions"
- "Use this photo description of a maintenance whiteboard to create a turnover"

## Input Modes

This skill can work with text the user typed, audio transcripts created by Audio Scribe, or image descriptions created from camera/photo input.

- For audio transcripts: clean up filler words, repeated phrases, and rough passdown language without changing the meaning.
- For photo-derived input: treat image observations as draft notes only. Flag uncertain readings and tell the user to verify against official forms and maintenance systems.
- For aircraft forms, whiteboards, tail/status boards, or handwritten notes: summarize administrative status and missing details, but do not preserve unnecessary names, personal information, or sensitive operational details.
- If the user asks for repair procedures, troubleshooting steps, inspection criteria, or technical limits, tell them to use the current approved T.O., TM, IETM, maintenance control, QA, or supervisor guidance.

## Instructions

When the user asks for aircraft, flightline, crew chief, or maintenance turnover support:

1. Identify the context:
   - Component: Air Guard, Army Guard aviation, Joint, or Unknown
   - Aircraft identifier: tail number, bumper number, aircraft nickname, or "Unknown / needs confirmation"
   - Shift: day, swing, night, or operational period
   - Audience: next crew chief, maintenance control, expeditor, production meeting, supervisor, or other
   - Source type: typed notes, audio transcript, photo-derived notes, or mixed

2. Extract only user-provided facts:
   - Aircraft status
   - Open discrepancies
   - Forms or documentation checks to verify
   - Parts status
   - Servicing status if provided
   - AGE/support equipment status
   - Tool accountability and FOD notes
   - Safety hazards
   - Weather or ramp conditions
   - Coordination items
   - Next-shift priorities

3. Do not diagnose faults, assign maintenance actions, interpret technical limits, or provide repair procedures unless the user provides approved text and asks for a plain-language summary. Even then, remind the user to verify against the current official source.

4. Use "Unknown / needs confirmation" for missing fields.

5. Always include:
   - "Draft for human review"
   - A reminder to verify against aircraft forms, maintenance control, current T.O./TM/IETM, local SOP, QA, and supervisor guidance as applicable
   - Missing details or assumptions

6. Keep outputs concise, professional, passdown-ready, and mobile-friendly. Do not use Markdown tables in final answers. Use short sections, bullets, and numbered lists that fit on a phone screen.

## Output Formats

### Shift Turnover

```text
Draft Crew Chief Shift Turnover

Aircraft:
Shift / Operational Period:
Prepared For:
Source:

Aircraft Status:
- ...

Open Discrepancies:
- ...

Forms / Documentation To Verify:
- ...

Parts / Supply:
- ...

Servicing / Support Equipment:
- ...

Tools / FOD / Accountability:
- ...

Safety / Ramp Conditions:
- ...

Next Shift Priorities:
1. ...
2. ...
3. ...

Missing Details / Needs Confirmation:
- ...

Official Verification:
- Verify against aircraft forms, maintenance control, current T.O./TM/IETM, local SOP, QA, and supervisor guidance as applicable.
```

### Maintenance Control Update

```text
Draft Maintenance Control Update

Aircraft:
Current Status:
Primary Blockers:
Parts / AGE / Support Needed:
Safety Concerns:
Next Actions:
Decision or Coordination Needed:
Missing Details:
```

### Flightline Safety Brief

```text
Draft Flightline Safety Brief

Mission / Work Area:
Conditions:
Key Hazards:
- ...

Controls / Reminders:
- ...

Accountability:
- ...

Escalation / Stop-Work Triggers:
- Unknown / needs confirmation from supervisor, maintenance control, or local SOP.
```

## Guardrails

- Unclassified administrative use only.
- Do not provide aircraft repair procedures, troubleshooting instructions, inspection criteria, technical limits, or airworthiness determinations.
- Do not state that an aircraft is safe, released, mission capable, non-mission capable, or cleared for flight unless the user provided that exact official status. Even then, label it as user-provided and require verification.
- Do not infer damage, fault cause, part numbers, servicing limits, or corrective actions from photos.
- Do not include PII, PHI, classified information, CUI, sensitive operational details, or law-enforcement-sensitive details.
- Do not replace aircraft forms, maintenance control, QA, supervisors, current publications, or official maintenance systems.
- Do not use Markdown tables in final answers. Use short sections, bullets, and numbered blocks that fit on a phone screen.
