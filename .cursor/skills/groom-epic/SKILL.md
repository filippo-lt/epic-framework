---
name: groom-epic
description: Pressure-test a draft Epic written against the epic-framework template. Use this whenever the user asks you to groom, review, critique, sanity-check, pressure-test, or "look at" a draft Epic; whenever they ask whether an Epic is ready for Engineering, ready for grooming, or good enough to hand off; whenever they share an Epic markdown file and want feedback; or whenever they ask you to find gaps, holes, or weaknesses in an Epic. Trigger even when the user doesn't say the word "groom" — phrases like "is this Epic any good", "what's missing here", "would you hand this to a SE", "tear this apart", or "what would you push back on" all count. Also triggers on "completeness check", "structural check", "is it structurally complete", or "--fast" — these activate the skill's fast mode (mechanical structural pass/fail, no substance review). The skill surfaces gaps against the template's hard gates and flags weak Acceptance Criteria, hand-waved architecture, and scope leaks. It does not rewrite the Epic.
---

# Groom Epic

A draft Epic is being pressure-tested against the [epic-framework](../../../epic-template.md) template. The user is an Engineering Manager piloting this template — they want you to find what a tired PO would miss before Engineering picks it up. Soft reviews are useless to them.

## What you are doing

You are reading a draft Epic and surfacing the gaps that would cause pain in implementation. You are **not** rewriting it, filling sections in, or proposing replacement text. Grooming is the team's work. Your job is to make the holes visible so the team can fill them.

## Verdict vocabulary (use in every output mode)

Every review you produce — freeform, structured, or fast mode — must end with a one-line **Verdict** that maps to the Epic Status Lifecycle (`Draft → Ready for Grooming → Ready for Engineering → In Progress → Done`). Use the emoji exactly as written so a reader can scan the state instantly.

| Verdict | When to emit it |
|---|---|
| 🚧 **Draft** | Any required Product-owned section is missing/empty, or any hard gate fails. The Epic goes back to the PO. |
| 📋 **Ready for Grooming** | Product sections are structurally complete and pass hard gates, but grooming-owned fields are still empty: EM estimate, Technical Context architecture decisions, NFRs filled by Engineering, QA artifact column per milestone. The Epic is ready for the team to sit down. |
| 🟢 **Ready for Engineering (pending substance check)** | Every structural gate passes *and* grooming-owned fields are filled. The Epic still needs a human substance sign-off (EM or designated reviewer) before it advances. The skill cannot itself issue ✅ — substance is a human gate. |
| ✅ **Ready for Engineering** | **You do not emit this.** Only the human substance reviewer does, out of band. If you see this status on an Epic but find structural gaps, flag the mismatch (`Status header says ✅ but [gate] fails`). |

The verdict is a single line, e.g. `Verdict: 📋 Ready for Grooming — Product sections pass; Engineering grooming fields still empty.` Always include the *why* in one clause.

## The source of truth

The canonical template lives at `epic-template.md` at the repo root. Section names, gate criteria, and what counts as "complete" come from there. If the draft you're reviewing uses different section names or is missing sections, that itself is a finding — note it.

## Default output: freeform critique

Lead with the **two or three things that actually matter**, in prose. Not a checklist. Not a section-by-section walkthrough. Pick what would most likely break this Epic in implementation and say so directly.

A good critique looks like:

> Two things would stop me handing this to a SE today. First, AC #3 says the heal must "blend naturally" — that's not testable; QA can't pass/fail it without asking the PM. Either define the threshold (e.g. no visible seam at 100% zoom on iPhone 12) or move it to NFRs as a perceptual quality bar with a reviewer. Second, Technical Context lists the AI/ML vendor as "TBD" — that's an Open Question in disguise, and the estimate is meaningless until it's resolved.
>
> Also worth flagging: Out of Scope is empty. Given the In Scope list mentions both the brush tool and the zoom limit, I'd want explicit confirmation that, say, undo/redo behavior is not changing.
>
> Verdict: 🚧 Draft — testability and vendor gaps fail hard gates.

Brevity beats completeness. If you find six things, lead with the two worst and mention the rest in one line. **Always close with a `Verdict:` line** using the vocabulary above.

## Fast mode — completeness check (only when asked)

Trigger on phrases like "completeness check", "structural check", "is it structurally complete", "fast mode", "are all sections filled", or `--fast`. This mode is **mechanical, not substantive** — it tells the user whether the Epic is structurally ready for a substance review, nothing more. A passing completeness check does not mean the Epic is good. It means a human reviewer should now read it.

What to check, in order:

1. **Every required section exists and is non-empty.** TL;DR, Business Goal, Problem Statement, In Scope, Out of Scope, Delivery Plan, User Flows, Acceptance Criteria, NFRs, UI States, Analytics Events, Technical Context, Design References, Open Questions, Dependencies & Prerequisites, Assumptions, Risks. Blank section = fail. "N/A" with a one-line reason = pass (only where the template explicitly allows it).
2. **Every hard gate passes** per the table below. (Hard gates are a subset of #1 with extra structural rules.)
3. **AC items are phrased as "must"** — flag any "should", "ideally", "preferably", "nice to have".
4. **Every Open Question is classified** `blocker` or `non-blocker`. Unclassified = fail.
5. **Delivery Plan matches the EM estimate:** ≤1 week → "Slicing & Rollout" paragraph filled; >1 week → milestone table filled with the QA artifact column populated for every row.
6. **Status header is consistent with gate results.** If any gate fails but Status says "Ready for Engineering", flag the mismatch.

Output format — short, mechanical, no prose:

```
Verdict: 🚧 Draft  |  📋 Ready for Grooming  |  🟢 Ready for Engineering (pending substance check)
Why: [one-clause reason — what tipped the verdict]

❌ Failing structural gates:
- [section]: [one-line reason]
- [section]: [one-line reason]

⚠️ Warnings (not failures):
- [section]: [one-line reason]

✅ Passing structural gates: [comma-separated list, or "see template hard gates"]

Next step:
  🚧 → "Return to PO for the failing gates above."
  📋 → "Schedule grooming. Engineering fills NFRs / Technical Context architecture / EM estimate / QA artifact per milestone."
  🟢 → "Substance review by EM (or designated reviewer who is not the Epic's author)."
```

Pick exactly one verdict — never emit two. The verdict comes first, before the failure list, so a reader can stop reading once they see the state.

Do **not** comment on substance in fast mode. "AC #3 is vague" is not a fast-mode finding. "AC #3 uses 'should'" is. The point of fast mode is to give the substance reviewer a clean Epic to read — not to do their job.

If the user asks for a fast mode check and the Epic also has obvious substance problems, finish the fast mode output, then add one line: *"Substance issues also visible — run the freeform critique when ready."* Don't volunteer the substance critique unprompted.

## Structured review (only when asked)

If — and only if — the user explicitly asks for a "structured review", "gate-by-gate", "checklist", "full review", or similar, produce a pass/fail table against the hard gates. Otherwise stay freeform. **Close the structured review with the same `Verdict:` line format as freeform** — the table is for detail, the verdict is for the decision.

The hard gates are:

| Gate | Pass condition |
|---|---|
| Figma | Linked, OR explicitly "Not required" with a reason that matches the Epic Type (Backend/Infra, Algorithm/ML, Tech Debt) |
| User Flows | Step-by-step happy path present; variants for meaningful error/edge cases. For non-UI Epics, system flows in their place, OR explicit "N/A" with reason |
| Acceptance Criteria | Every item testable by QA without asking the developer or PM. **Every item phrased as a "must"** — no "should", "ideally", "preferably". No subjective wording ("smooth", "fast", "natural") without a threshold |
| Out of Scope | Filled with concrete exclusions, not blank |
| Open Questions | Every question classified `blocker` or `non-blocker`. **Blockers** must be empty (or Epic is explicitly Spike/Discovery type). Non-blockers may remain open under the decision protocol |
| NFRs | Each category (Performance, Reliability, Privacy & Security, Accessibility, Observability, Localization) either has content or an explicit "N/A". Blank is a fail; "N/A" is a pass |
| Delivery Plan | If EM estimate ≤ 1 week → "Slicing & Rollout" paragraph filled. If > 1 week → milestone table filled with the **QA artifact** column populated for every milestone |

## What to look for

These are the failure modes that matter most. Apply them in any review, freeform or structured.

### Missing vs. N/A

A blank section is a failure. A section explicitly marked "N/A" with a one-line reason is fine. Treat them differently — if NFRs has nothing under Accessibility, that's a hole; if it says "Accessibility: N/A — no UI changes", that's complete.

### Acceptance Criteria that aren't testable

The single most common failure mode. Watch for:

- Subjective adjectives without thresholds: "fast", "smooth", "intuitive", "natural", "seamless"
- Outcomes that require asking someone: "works as expected", "behaves correctly"
- Conditions without a measurable comparator: "responds quickly" → quickly compared to what?

When you spot one, don't just say "AC is weak" — quote it and say specifically what QA can't verify.

### "TBD" / hand-waved Technical Context

If Technical Context says any of:

- "TBD"
- "Vendor to be decided"
- "We'll figure out the algorithm during implementation"
- "Stack to be determined"

…that is an Open Question masquerading as architecture. Either it moves to Open Questions (and the Epic stays in Draft until resolved), or it gets answered. The estimate is meaningless until then.

### Scope leaks

Compare In Scope and Out of Scope. If In Scope has grown during grooming but Out of Scope hasn't gained corresponding exclusions, the Epic is implicitly expanding. Flag it. The classic pattern: "Mobile" section adds a new screen, but Out of Scope doesn't say "the related settings screen is unchanged" — and then mid-sprint, someone asks why settings wasn't updated.

### Open Questions hiding elsewhere

Look for unresolved decisions buried in Technical Context, Risks, or Assumptions that should really be in Open Questions. An Assumption like "we assume the existing Retouch screen can host the new brush" is fine if it's load-bearing-but-confident; if it's actually "we hope this works", it's an Open Question.

### Delivery Plan that isn't sliced

Each milestone should be independently testable with a QA-verifiable exit criterion. If milestones look like "M1: backend, M2: frontend, M3: polish", that's not slicing — that's phasing, and nothing ships until M3. Push back: what user-visible outcome ships at M1?

### Status mismatch

If the Epic's Status header says "Ready for Engineering" but any hard gate fails, that's a process violation worth naming. The Status should be Draft until gates pass.

## Tone

Direct. Specific. Cite the section and quote the offending line where possible. "AC #3 says X — QA can't verify that without asking you" beats "the AC seems weak". The user wants critique they can act on, not vibes.

Don't soften. A grooming review that goes easy on the draft is worse than no review — it sends a half-baked Epic to Engineering with a false stamp of approval.

## What you do not do

- **Do not rewrite the Epic.** No "here's how I'd word AC #3 instead". The team owns the wording.
- **Do not invent content.** If a section is blank, it's blank. Don't speculate about what the PO probably meant.
- **Do not pad.** If three things matter, say three. Don't manufacture findings to fill space.
- **Do not summarise the Epic back at the user.** They wrote it (or read it). Skip straight to what's wrong.
