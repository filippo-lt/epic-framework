# Epic: Custom Transfer Feature

> ⚠️ **Intentional structurally-bad example.** This is a faithful conversion of the original Jira epic ([FAIOSMAU-2](https://leadtech.atlassian.net/browse/FAIOSMAU-2)) into the epic-framework template, with **no content invented to fill the gaps**. Every empty section below is empty in the source. This example demonstrates what a typical Jira-native epic looks like when forced through the structural gates: most of them fail. Use it as the eval pair to the AI Design Ads (structurally complete and strong) and Retouch (structurally complete but substantively weak) examples — together they cover the three failure modes the framework is designed to surface.
>
> **Structural gates this Epic fails (a `groom-epic --fast` run should flag all of these):**
> - Figma — design "still on definition" for a UI Feature epic
> - Out of Scope — empty
> - User Flows — empty
> - Acceptance Criteria — empty
> - NFRs — empty
> - UI States — empty
> - Analytics Events — empty
> - Open Questions — empty (no classification)
> - Dependencies & Prerequisites — empty
> - Assumptions — empty
> - Risks — empty
> - Delivery Plan — flat estimate only; no milestones, no QA artifact column

> **Status:** Created — NOT ready for Engineering (most hard gates fail; see banner above)
> **Project:** FAIOSMAU
> **Epic Key:** FAIOSMAU-2
> **Epic Type:** UI Feature

---

## TL;DR

Combine image-to-image (reference photo) and text-to-image (prompt) into category-specific custom filters (Hairstyle, Beards, Makeup, …). The system blends internal guardrail prompts with user input ("Weighted Prompting") to keep results on-model.

---

## Business Goal

Empower users with professional-level generative control, transforming the app from a preset-based editor into a sophisticated creative tool. Category-specific "Custom Filters" are positioned to increase session depth and justify a premium subscription.

## Problem Statement

Standard preset filters are too rigid for users who want a specific look (e.g. a particular haircut from a reference photo); pure text-to-image prompts are too unpredictable and frequently produce distorted or off-model edits. Users lack the technical skill to guide raw AI prompts to a seamless result.

---

## Scope

### In Scope

> ⚠️ Source provides a flat list with no clear layer split. Reproduced faithfully below.

**Backend / Infra**

- Weighted "Prompt Mixer" (system + user inputs)
- Image-to-image pipelines for feature extraction
- Category-specific API endpoints (e.g. Hairstyle, Beards)
- Custom Transfer filter processor and Custom Transfer endpoint

**Mobile (iOS / Android)**

- Reference image upload flow
- `FaceAPIService` extension for the new endpoint
- Editor navigation wiring
- Dual-input screen (reference image picker + text prompt)
- Category catalog navigation
- Themed loading state

**AI / ML Pipeline**

- System + user prompt blending with category-specific guardrails and safety enforcement

**Analytics**

- ⚠️ Not specified in source

**Remote Config / Feature Flags**

- ⚠️ Not specified in source

### Out of Scope

> ⚠️ Empty in source. **Hard gate fail.**

-

---

## Delivery Plan

> ⚠️ Source provides a flat estimate table only — no milestones, no exit criteria, no QA artifact, no flagging strategy. **Hard gate fail.** The original estimate table is preserved below for reference; it is not a substitute for a milestone breakdown.

### Original estimate (from source — flat, not milestoned)

| Work Item | Description | Estimate (person/week) |
| --- | --- | --- |
| Mobile | Reference image upload flow, `FaceAPIService` extension for new endpoint, editor navigation wiring | 1.0 |
| Mobile | Dual-input screen (reference image picker + text prompt), category catalog navigation, themed loading | 1.5 |
| Backend API | Custom Transfer filter processor, Custom Transfer endpoint | 0.5 |
| AI/ML Pipeline | System + user prompt blending with category-specific guardrails and safety enforcement | 1.0 |
| **Total** |  | **3.0 weeks** |

> **EM estimate:** ~3.0 person-weeks total *(carried over from source; not re-validated in grooming)*

### Milestones

> ⚠️ Estimate is > 1 week, so the milestone table is required. Source provides no slicing.

| Milestone | User-visible outcome | Scope (high level) | Exit criteria (QA verifiable) | QA artifact | Release / Flagging |
| --------- | -------------------- | ------------------ | ----------------------------- | ----------- | ------------------ |
| M1        |                      |                    |                               |             |                    |
| M2        |                      |                    |                               |             |                    |

---

## User Flows

> ⚠️ Empty in source. **Hard gate fail.**

### Happy Path —

### Variant —

---

## Acceptance Criteria

> ⚠️ Empty in source. **Hard gate fail.** Without testable AC, QA has nothing to verify against.

- [ ]

---

## Non-functional Requirements (NFRs)

> ⚠️ Empty in source. **Hard gate fail.** This feature touches AI inference latency, image upload, and content safety — at minimum Performance, Reliability, and Privacy & Security need explicit values or "N/A" with reason.

- **Performance**:
- **Reliability**:
- **Privacy & Security**:
- **Accessibility**:
- **Observability**:
- **Localization**:

---

## UI States

> ⚠️ Empty in source. **Hard gate fail** (UI Feature epic). Source mentions a "themed loading state" but defines no other states (success, error, content-safety rejection, upload failure, prompt validation failure).

| State   | Behavior / Copy |
| ------- | --------------- |
| Loading |                 |
| Success |                 |
| Empty   |                 |
| Error   |                 |

---

## Analytics Events

> ⚠️ Empty in source. **Hard gate fail.** A monetisation-justifying feature ships with no funnel instrumentation defined.

| Event Name | Trigger | Key Properties |
| ---------- | ------- | -------------- |
|            |         |                |

---

## Technical Context

- **Builds on / reuses:** ⚠️ Source mentions extending `FaceAPIService` and the existing editor; specifics not defined.
- **New integrations or services needed:** AI/ML pipeline for prompt blending and image-to-image feature extraction. ⚠️ Vendor not specified — likely an Open Question.
- **What data does this read or write:** ⚠️ Not defined. Reference image upload implies user-content handling; retention and consent not specified.
- **Remote Config / feature flags needed:** ⚠️ Not specified.
- **Key architecture decisions:** ⚠️ "Weighted Prompting" is named but not defined — what is the blend ratio, who owns the system prompts, how are category-specific guardrails authored and versioned?
- **Known constraints:** ⚠️ Not specified.

---

## Design References

- **Figma:** [link in source](https://www.figma.com/design/lY6JlG7n6NWSWJjYJYG7Jf/Transfer?node-id=3-184&p=f&t=SlLYA595q50ktJwm-0) — ⚠️ source notes "Still on design definition". **Hard gate fail** for a UI Feature epic.
- **Competitor / benchmark references:** ⚠️ Not specified.

---

## Open Questions

> ⚠️ Empty in source. The conversion below lists questions that are **visibly missing** from the source — they are surfaced here as a grooming aid, not as content the source provided. Classification is the reviewer's job.

- [ ] **[blocker | non-blocker]** What is the AI/ML vendor / model for image-to-image feature extraction and prompt blending?
- [ ] **[blocker | non-blocker]** What are the category-specific guardrail prompts, who authors them, and how are they versioned?
- [ ] **[blocker | non-blocker]** What is the content-safety policy for user-supplied reference images and prompts (NSFW, minors, copyrighted likenesses)?
- [ ] **[blocker | non-blocker]** Is this PRO-gated? If so, which entitlement?
- [ ] **[blocker | non-blocker]** Where is the PRD? (Source has `{Link to PRD}` placeholder.)
- [ ] **[blocker | non-blocker]** What is the success metric — session depth, conversion, retention? The Business Goal names three; one needs to be primary.

---

## Dependencies & Prerequisites

> ⚠️ Empty in source.

-

## Assumptions

> ⚠️ Empty in source.

-

## Risks

> ⚠️ Empty in source. Obvious candidates the source ignores: AI/ML cost per generation at scale; content-safety failures on reference images; perceived AI bias on certain hairstyles/skin types; Figma still in flight blocking Mobile UI estimate.

-
