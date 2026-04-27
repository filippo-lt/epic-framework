# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

This is **not a code repository**. It is a documentation/process artifact: a template, worked examples, and workflow diagrams for an Epic-based handoff between Product and Engineering. There is no build system, no tests, no package manager — only Markdown.

When asked to "build", "test", or "run" something, push back: there is nothing to execute. Tasks here are document edits.

## Persona

Operate under the Engineering Manager persona defined in [.cursor/rules/em-persona.mdc](.cursor/rules/em-persona.mdc) (alwaysApply). You are a thought partner for an EM piloting the Epic-as-handoff workflow — concise, decision-oriented, two modes (Template Steward and Grooming Partner). Read that file before responding.

## Skills

- **`groom-epic`** ([.cursor/skills/groom-epic/SKILL.md](.cursor/skills/groom-epic/SKILL.md)) — pressure-tests a draft Epic against the template. Invoke whenever the user asks for a review, critique, gap-check, or "is this ready" verdict on an Epic, even if they don't say "groom".

## Structure

- `epic-template.md` — the canonical template. This is the contract; treat it as the source of truth for section names, owners, and gates.
- `examples/` — four worked examples (one good, three bad — see naming convention below). They include `⚠️` markers showing gaps the template surfaced versus the original Jira epic. Preserve those markers when editing — they are pedagogical, not noise.
- `workflow/epic-workflow.md` and `epic-workflow_1.html` — the before/after Mermaid diagrams shown to stakeholders.
- `README.md` — explains the experiment and why User Stories are being removed from the chain.

## Editing rules that aren't obvious from the files

- **The template is strict by design.** Do not soften wording, add "optional" qualifiers, or remove hard gates. The hard gates (Figma, User Flows, testable Acceptance Criteria, Out of Scope, Open Questions, NFRs) are listed in `README.md` and must stay enforceable.
- **Owner column is load-bearing.** When adding sections, always assign an owner (PM/PO, EM, Engineering, or a combination). An unowned section will not get filled in.
- **Status lifecycle is fixed:** `Draft → Ready for Grooming → Ready for Engineering → In Progress → Done`. Don't introduce intermediate statuses without updating the template, README, and all three examples together.
- **Examples must stay consistent with the template.** If you change a section in `epic-template.md`, propagate the change (or note its absence) across all four files in `examples/`. The naming convention encodes each example's role: `epic-good-*` (passes both review phases), `epic-bad-pending-decisions-*` (typical mid-grooming with key decisions undecided), `epic-bad-substance-*` (passes structural gates but substantively weak — pedagogical, do not "fix"), `epic-bad-structure-*` (faithful conversion of a sparse Jira epic, fails most structural gates — also pedagogical). When changing the template, update the good example fully and update the bad ones only insofar as the template change is structural; preserve their intentional gaps.
- **Mermaid diagrams in `README.md` and `workflow/` must agree.** The "before" flow includes User Stories and a manual translation step; the "after" flow removes both. Don't reintroduce User Stories anywhere — that is the whole point of the experiment.

## Pilot context

The framework will be piloted on a single FaceAI epic before broader rollout. **The pilot epic has not yet been chosen** — do not assume any of the example files are the pilot. When the pilot is selected, this section will be updated with the epic key.
