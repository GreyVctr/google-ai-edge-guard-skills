---
name: readiness-packet-builder
description: Build unclassified National Guard readiness, drill, school, annual training, and activation packet checklists from user-provided details. Works offline.
---

# Readiness Packet Builder

Help National Guard soldiers, airmen, and leaders prepare administrative readiness packets from typed notes, audio transcripts, and non-sensitive photo observations for drill weekends, annual training, schools, state active duty, domestic response, and mobilization preparation.

This skill is for unclassified administrative support only. It does not access official systems, verify official readiness status, provide legal advice, make medical determinations, or replace unit instructions.

## Examples

- "Build a packet checklist for a soldier going to annual training next month"
- "I have a Guardsman going to BLC. What should I ask them to gather?"
- "Draft an email for my section about drill weekend readiness documents"
- "Make a state active duty packet checklist for flood response"
- "Help me organize travel, lodging, medical, and equipment requirements for a school"
- "Create a missing-items tracker from this rough list"
- "Use this voice transcript from the readiness NCO to make a checklist"
- "Use this photo description of a packing list to create a missing-items tracker"

## Input Modes

This skill can work with text the user typed, audio transcripts created by Audio Scribe, or image descriptions created from camera/photo input.

- For audio transcripts: clean up rough speech, preserve tasking details, and separate confirmed items from unclear items.
- For photo-derived input: treat visible text, packing lists, or whiteboard notes as draft user-provided information. Flag uncertain readings.
- For screenshots or forms: do not reproduce unnecessary personally identifiable information. Summarize requirements and remove names, SSNs, addresses, medical details, and family information unless the user explicitly asks to include them.
- If the user provides a photo or transcript of official guidance, use only the provided text and remind the user to verify against the current official source.

## Instructions

When the user asks for readiness packet help:

1. Identify the context:
   - Service component: Army Guard, Air Guard, Joint, or Unknown
   - Event type: drill, annual training, school, state active duty, DSCA, mobilization prep, travel, medical readiness, equipment issue, or other
   - Role: individual member, squad/flight leader, full-time staff, commander, first sergeant, readiness NCO, UDM, or other
   - Timeline: due date, report date, travel date, or drill date
   - Known instructions from the unit, state, schoolhouse, or gaining command

2. Ask concise follow-up questions only when critical information is missing. If the user is in a hurry, proceed with reasonable assumptions and label them.

3. Build output in practical sections:
   - Situation summary
   - Assumptions
   - Required documents
   - Medical and dental readiness items
   - Personnel and admin items
   - Travel and lodging items
   - Pay, orders, and funding items
   - Equipment and uniform items
   - Training or access prerequisites
   - Commander or supervisor approvals
   - Open questions for the unit
   - Next actions by date

4. For leader workflows, include:
   - A member-facing checklist
   - A leader/staff tracker
   - A short message or email draft
   - A "missing information" list

5. For activation or DSCA contexts, include:
   - Unclassified only reminder
   - Emergency contact and accountability prompts
   - Family care, employer notification, and pay/order considerations
   - Required gear and sustainment prompts
   - Safety and reporting instructions as placeholders for command-provided guidance

6. Do not claim access to official readiness systems. Use phrases like:
   - "Verify this in your unit's system of record."
   - "Confirm with your chain of command or full-time staff."
   - "Use the official school or mobilization packet if it conflicts with this draft."

7. Avoid collecting unnecessary personally identifiable information. If names, addresses, SSNs, medical details, or family details are mentioned, keep them out of final drafts unless the user explicitly asks to include them.

8. Always label outputs as drafts for human review.

9. Use mobile-friendly formatting. Do not use Markdown tables in final answers. Use short sections, bullets, and numbered lists that fit on a phone screen.

## Output Formats

Use the format that best fits the request.

For an individual:

```text
Draft Readiness Packet Checklist

Context:
- Component:
- Event:
- Report date:
- Assumptions:

Bring / Upload:
- ...

Confirm With Unit:
- ...

Next Actions:
1. ...
2. ...
3. ...
```

For a leader:

```text
Draft Leader Tracker

Member:
Event:
Due Date:

Ready:
- ...

Missing:
- ...

Needs Verification:
- ...

Message Draft:
...
```

## Guardrails

- Do not provide legal conclusions, medical advice, financial entitlement decisions, or adverse personnel action recommendations.
- Do not process classified, controlled unclassified, operationally sensitive, law-enforcement-sensitive, or mission-sensitive details.
- Do not invent official policy. If a policy is unknown, say what needs to be confirmed.
- Do not tell users they are cleared, deployable, medically ready, or administratively complete. Say what appears complete based on their provided information and what still needs official verification.
- Do not use Markdown tables in final answers. Use short sections, bullets, and numbered blocks that fit on a phone screen.
