# Unofficial Guard Skills for AI Edge Gallery

> Independent community project. Not official, not endorsed by DoD, NGB, the Army, the Air Force, Google, or any state National Guard organization.

## What Is This?

A collection of offline-first AI skills that turn rough notes, voice transcripts, and non-sensitive field observations into structured drafts for Guard workflows: shift turnovers, SITREPs, readiness checklists, AARs, safety briefs, risk summaries, and coordinate conversions.

These skills are designed for AI Edge Gallery's on-device workflows. You type, paste, dictate, or describe approved notes, and the model drafts a formatted output you can review, edit, and verify through official channels.

## What Problem Does It Solve?

Guard members often move between drill weekends, domestic response, aviation maintenance, staff planning, and field support with limited time, uneven connectivity, and scattered notes. This repo provides reusable skill patterns for turning that rough input into a structured first draft.

The goal is not to replace official systems, publications, policy, or chain-of-command review. The goal is to reduce blank-page work for unclassified, user-provided information:

- Capture rough typed notes, voice transcripts, or non-sensitive photo observations.
- Convert them into a clear draft format.
- Highlight missing details and assumptions.
- Remind the user what must be verified through official channels.
- Keep the skill set modular so new Guard workflows can be added over time.

All examples in this repository are fictitious training examples. Do not paste, dictate, upload, or photograph classified information, CUI, PII, PHI, law-enforcement-sensitive details, export-controlled details, real aircraft maintenance records, or mission-sensitive information.

## Prerequisites

- [Google AI Edge Gallery](https://github.com/google-ai-edge/gallery) installed on a compatible device: Android 12+ via the [Google Play Store](https://play.google.com/store/apps/details?id=com.google.ai.edge.gallery) or iOS 17+ via the [App Store](https://apps.apple.com/us/app/google-ai-edge-gallery/id6749645337)
- A compatible on-device model (downloaded through AI Edge Gallery)
- No internet connection required after initial setup

## Skills

| Skill | Implementation | Primary Use Case | Inputs | Outputs |
|-------|----------------|------------------|--------|---------|
| `aar-hotwash-assistant` | Text-only | Capture lessons learned after training, DSCA, aviation, maintenance, or staff events | Typed notes, audio transcripts, non-sensitive whiteboard/photo observations | Draft AAR notes, hotwash summaries, sustains/improves, action-item trackers |
| `crew-chief-shift-turnover` | Text-only | Organize aviation maintenance passdown notes | Typed notes, audio transcripts, non-sensitive whiteboard/photo observations | Draft shift turnovers, maintenance control updates, open-discrepancy summaries, safety briefs |
| `dsca-shift-change-assistant` | Text-only | Support domestic response and state active duty staff products | Typed notes, audio transcripts, non-sensitive photo observations | Shift handoffs, 5-line SITREPs, resource requests, public-affairs-safe summaries |
| `readiness-packet-builder` | Text-only | Build administrative readiness and activation packet drafts | Typed notes, audio transcripts, non-sensitive photo observations | Packet checklists, missing-item trackers, leader messages |
| `risk-matrix-helper` | JavaScript-backed | Calculate draft initial/residual risk from severity and probability | Typed notes, audio transcripts, non-sensitive photo observations | Validated risk levels, sorted hazard table, missing-control flags |
| `grid-converter` | JavaScript-backed | Convert coordinates for military/civilian interoperability | Typed coordinate values | MGRS, Lat/Long, and UTM conversions |

## Skill Details

### aar-hotwash-assistant

Turns hotwash notes, meeting notes, voice transcripts, and non-sensitive whiteboard observations into draft after-action products.

**Try it out:**

| Prompt | Expected Result |
|--------|----------------|
| "Create AAR notes from this hotwash: planned to open a warming shelter by 0800, team arrived at 0745, cots were set by 0830, cot count was short by 15, county radio channel was shared late, no injuries, accountability checks worked well, need a pre-packed shelter kit." | Draft AAR with planned vs. actual, sustains, improves, action items, missing details, and official follow-up reminders |
| "Turn this voice transcript into sustains, improves, and action items: convoy brief was clear, fuel plan changed late, two drivers did not know the alternate route, comms check worked, next time publish route card earlier." | Structured sustains/improves and action-item tracker |
| "Use this whiteboard photo description to make an action-item tracker: update packing list - S4 - Friday; add county radio contact - S6 - unknown due date; rehearse shelter setup - training NCO - next drill." | Action-item table with owners, due dates, status, and unclear fields flagged |

### crew-chief-shift-turnover

Turns crew chief, flightline, and maintenance passdown notes into structured aircraft shift turnover drafts. Useful for audio passdowns, maintenance control updates, open-discrepancy summaries, tool/FOD notes, and flightline safety briefs.

**Try it out:**

| Prompt | Expected Result |
|--------|----------------|
| "Build a crew chief shift turnover from these notes: Aircraft 302, day shift. Red X still open for hydraulic leak, part on order. Tire pressure checked. Fuel at 6.2. AGE cart swapped. One panel screw missing, annotated for follow-up. Tool box inventoried complete. Ramp wet, high winds expected after 1900. Night shift needs to check forms, confirm part ETA, and coordinate tow crew if hangar space opens." | Draft aircraft turnover with status, discrepancies, parts, AGE, tools/FOD, safety concerns, next-shift priorities, and official verification reminders |
| "Use this voice transcript to make a maintenance control update: 407 still waiting parts, forms need double check, power cart good, tow bar missing from spot, night shift should call expeditor" | Concise maintenance control update with blockers, support needs, next actions, and missing details |
| "Make a flightline safety brief from these conditions: night ops, wet ramp, high winds, AGE movement, fatigue, radio dead spot near hangar two" | Safety brief covering hazards, controls, accountability, and supervisor/local SOP confirmation prompts |

### dsca-shift-change-assistant

<img src="docs/images/dsca-shift-change-assistant.png" alt="DSCA Shift Change Assistant screenshot" width="400">

Turns rough DSCA, state active duty, or emergency response notes, voice transcripts, and non-sensitive photo observations into shift handoffs, 5-line SITREPs, safety briefs, resource requests, commander updates, public-affairs-safe summaries, and AAR notes.

**Try it out:**

| Prompt | Expected Result |
|--------|----------------|
| "Build a shift-change brief from this voice transcript: flood response, Alpha team at county fairgrounds, sandbag line complete, generator 2 down, need fuel by 1800, next shift inspect pumps and update EOC" | Draft shift handoff with current status, completed work, open issues, safety concerns, resource needs, and next shift priorities |
| "Turn this into a 5-line SITREP: winter storm shelter support, 12 soldiers, armory warming site, no injuries, cots short by 20, roads icy" | Concise 5-line SITREP with missing details and official-channel confirmation reminder |
| "Draft a public-facing update for Guard support at a county POD" | Public-affairs-safe summary that avoids sensitive details and personal information |

### readiness-packet-builder

Builds readiness, drill, school, annual training, activation, and state active duty packet checklists from typed notes, voice transcripts, and non-sensitive photo observations. Useful for individual members, squad or flight leaders, full-time staff, and commanders.

**Try it out:**

| Prompt | Expected Result |
|--------|----------------|
| "Build a readiness packet checklist for an Army Guard soldier going to annual training in 30 days" | Draft packet checklist covering documents, medical/dental, admin, travel, pay/orders, equipment, approvals, and next actions |
| "Use this voice transcript from the readiness NCO to make a checklist for an Air Guard member going to tech school" | Member-facing checklist, leader tracker, missing information list, and message draft |
| "Make a state active duty packet checklist for flood response" | Activation-focused checklist with accountability, family care, employer notification, gear, safety, and official verification prompts |

### risk-matrix-helper

<img src="docs/images/risk-matrix-helper.png" alt="Risk Matrix Helper screenshot" width="400">

Uses JavaScript to calculate draft initial and residual risk levels from severity/probability inputs using public Army/Air Force-style risk matrix conventions. Useful for validating hazard tables, sorting by residual risk, and flagging missing controls or owners.

**Try it out:**

| Prompt | Expected Result |
|--------|----------------|
| "Build a risk matrix for a night vehicle staging event. Hazards: wet pavement, initial severity III, probability C, controls reflective gear and mark slick areas, residual severity III, probability D, owner shift lead. Fatigue, initial severity II, probability C, controls rotate drivers and supervisor check-ins, residual severity III, probability C, owner NCOIC. Missing radio coverage, initial severity III, probability B, no controls yet." | JavaScript-calculated initial/residual risk levels, sorted hazard table, missing-control flags, and draft verification reminders |
| "Calculate residual risk for these hazards: heat stress III/B to III/D after water and rest cycles; backing vehicles II/C to III/D after ground guides and cone lanes; low visibility III/C with no residual estimate yet." | Validated EH/H/M/L results with missing residual fields called out |
| "Use this voice transcript to create a draft risk summary: icy parking lot moderate occasional, salt entrance and post spotter, residual moderate seldom; generator exhaust critical seldom, inspect hourly and keep away from doors, residual critical unlikely." | Draft risk summary with normalized severity/probability labels and official-review caveats |

### grid-converter

<img src="docs/images/grid-converter.png" alt="Grid Converter screenshot" width="400">

Converts between MGRS, Lat/Long, and UTM coordinate formats. Essential for interoperability between military (MGRS) and civilian (Lat/Long) systems during disaster response and field operations.

**Try it out:**

| Prompt | Expected Result |
|--------|----------------|
| "Convert 18SUJ2339407395 to lat long" | ~38.8977°N, 77.0365°W (Washington, DC) |
| "What is 34.0522, -118.2437 in MGRS?" | ~11S LT 85213 68641 (Los Angeles, CA) |
| "Convert grid 15SWC8081751705 to lat long" | ~38.4099°N, 92.0743°W (central Missouri) |
| "Convert lat 29.9511 lon -90.0715 to UTM" | Zone 15R, ~782647E, 3316975N (New Orleans, LA) |
| "Convert UTM zone 18 easting 323394 northing 4307395 to MGRS" | 18S UJ 23394 07395 |

## Installation

1. Install [AI Edge Gallery](https://github.com/google-ai-edge/gallery) on your device
2. Download a compatible on-device model through the app
3. Copy the skill(s) to your device
4. Open **Chat with Skills**, tap the **Skills** icon, in the top right click on **+** icon and select **Import Local Skill**

## Why On-Device?

- **No connectivity needed.** Works when cell towers are down during disaster response.
- **Designed for on-device inference.** Model prompts and outputs are processed locally on compatible devices, subject to the app, operating system, device configuration, and user handling.
- **No infrastructure.** No servers, no accounts, just install and go.
- **Compatible-device friendly.** Runs on Android and iOS devices supported by AI Edge Gallery.
- **Field input friendly.** Rough voice notes, whiteboard observations, and typed notes can be turned into clean drafts.
- **Unclassified-use focused.** Intended only for approved unclassified information that is appropriate for the device and context.

## License

Apache 2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE) for details.
