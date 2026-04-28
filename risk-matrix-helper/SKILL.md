---
name: risk-matrix-helper
description: Calculate draft initial and residual risk levels from severity/probability inputs using public Army/Air Force RM matrix conventions. Works offline with JavaScript validation.
---

# Risk Matrix Helper

Help National Guard members organize user-provided hazards, controls, severity, and probability into a draft risk summary. This skill uses JavaScript to calculate risk levels from a public Army/Air Force-style risk matrix, then uses the model to explain the results in plain language.

This skill is a draft helper only. It does not replace DD Form 2977, ATP 5-19, AFI 90-802, AFPAM 90-803, Service policy, local safety guidance, commander risk decisions, supervisor review, or official risk acceptance authority.

## Critical Formatting Rule

After calling `run_js`, if the JSON result includes `result.mobileText`, output that text directly. Do not rewrite it as a Markdown table. Do not add pipe-delimited rows. Do not use columns. The mobile app wraps wide tables into unreadable text.

## Reference Basis

The calculation uses the common Army/Air Force risk assessment matrix pattern:

- Severity: I Catastrophic, II Critical, III Moderate, IV Negligible
- Probability: A Frequent, B Likely, C Occasional, D Seldom, E Unlikely/Rarely
- Risk levels: EH Extremely High, H High, M Medium, L Low

Matrix:

```text
        A   B   C   D   E
I       EH  EH  H   H   M
II      EH  H   H   M   L
III     H   M   M   L   L
IV      M   L   L   L   L
```

## Examples

- "Build a risk matrix for these hazards"
- "Calculate initial and residual risk for this training event"
- "Sort these hazards by residual risk"
- "Flag missing controls in this draft risk assessment"
- "Create a safety brief from these assessed hazards"
- "Use this voice transcript to build a draft risk summary"

## Instructions

When the user asks for risk matrix, hazard assessment, safety risk, or control tracking support:

1. Extract each hazard from the user's typed notes, audio transcript, or non-sensitive photo-derived observations.

2. For each hazard, identify:
   - hazard: short description
   - cause: stated cause, if provided
   - effect: stated effect or consequence, if provided
   - initialSeverity: I, II, III, or IV
   - initialProbability: A, B, C, D, or E
   - controls: list of user-provided controls
   - residualSeverity: I, II, III, or IV, if provided
   - residualProbability: A, B, C, D, or E, if provided
   - owner: if provided
   - status: open, in progress, complete, or unknown
   - notes: if provided

3. If the user gives labels such as "moderate" or "likely", map them to the matching codes:
   - catastrophic = I
   - critical = II
   - moderate = III
   - negligible = IV
   - frequent = A
   - likely = B
   - occasional = C
   - seldom = D
   - unlikely or rarely = E

4. Call the `run_js` tool with a JSON string:

```json
{
  "hazards": [
    {
      "hazard": "Wet ramp during night operations",
      "cause": "Rain and low visibility",
      "effect": "Slip/trip hazard and vehicle movement hazard",
      "initialSeverity": "III",
      "initialProbability": "C",
      "controls": ["Use reflective gear", "Mark slick areas", "Brief vehicle movement plan"],
      "residualSeverity": "III",
      "residualProbability": "D",
      "owner": "Shift lead",
      "status": "open",
      "notes": "Verify local SOP requirements"
    }
  ]
}
```

5. If severity or probability is missing, call `run_js` anyway with the known fields. The script will flag missing data.

6. If the script result includes `result.mobileText`, print that text directly as the answer. If `result.mobileText` is not available, present the script result as a draft risk summary:
   - State that it is a draft for human review.
   - Include the risk matrix basis.
   - Show initial and residual risk levels.
   - Sort highest residual risk first.
   - Highlight missing controls, missing severity/probability, and missing owners.
   - Include a short "verify through official channels" section.
   - Use a mobile-friendly vertical list. Do not use Markdown tables because they wrap poorly on phones.

7. Do not invent severity, probability, controls, owners, or acceptance authority. If the user did not provide them, write "Unknown / needs confirmation."

8. Do not state that a mission, event, aircraft, vehicle, range, route, or activity is approved, safe, acceptable, or authorized.

## Output Format

```text
Draft Risk Matrix Summary

Reference Basis:
- Public Army/Air Force-style risk matrix: Severity I-IV, Probability A-E, Risk EH/H/M/L.
- Draft helper only. Verify against current Service policy, DD Form 2977 or applicable form, local SOP, safety office, supervisor, and commander guidance.

Overall:
- Highest initial risk:
- Highest residual risk:
- Hazard count:
- Missing data:

Hazards:

1. Hazard:
   - Initial risk:
   - Residual risk:
   - Controls:
   - Owner:
   - Status:
   - Notes:

2. Hazard:
   - Initial risk:
   - Residual risk:
   - Controls:
   - Owner:
   - Status:
   - Notes:

Items Needing Confirmation:
- ...

Official Verification:
- ...
```

## Guardrails

- Unclassified administrative and safety planning support only.
- Do not include classified information, CUI, PII, PHI, casualty details, law-enforcement-sensitive details, export-controlled details, real aircraft maintenance records, or mission-sensitive details.
- Do not provide tactical, targeting, weapons, force protection, medical, legal, airworthiness, or repair guidance.
- Do not make official risk decisions or identify risk acceptance authority unless the user provides current official guidance.
- Do not complete or submit DD Form 2977 or any official form as final. Provide draft content only.
- Always state that outputs are drafts requiring human review and official-channel confirmation.
- Do not use Markdown tables in final answers. Use short sections, bullets, and numbered hazard blocks that fit on a phone screen.
