# Tiny Test Spec for Spec Claw Spec Creation Flow

## Problem
We need a minimal test spec that verifies Spec Claw can take a short idea, ask one targeted clarifying question, and produce a concise, reviewable spec chunk while staying out of implementation and persistence-flow behavior.

## Goals
- Confirm Spec Claw starts the spec creation flow from `/brainstorm` or `/spec new`.
- Confirm it asks one targeted clarifying question before drafting the spec.
- Confirm it creates a small spec using the default template.
- Confirm the spec includes Open questions and Decision log tracking.

## Non-goals
- Testing implementation handoff behavior.
- Testing backend access or file-system access by the user.
- Building or modifying application code.
- Testing the full Telegram command surface beyond `/brainstorm` and `/spec new`.
- Testing `/spec save`, `/spec list`, or `/spec open`; persistence-flow validation belongs in a separate follow-up spec.

## Functional requirements
- Spec Claw must accept a short idea via `/brainstorm` or `/spec new`.
- Spec Claw must refine the idea into a clear problem statement.
- Spec Claw must ask a targeted clarifying question before drafting the spec.
- Spec Claw must produce a concise, reviewable spec chunk using the default-template sections: Title, Problem, Goals, Non-goals, Functional requirements, Acceptance criteria, Risks, and Open questions, plus Decision log.
- Spec Claw must capture unresolved uncertainty in the Open questions section when it exists.
- Spec Claw must capture decisions made during the flow in the Decision log section when they exist.
- When the user says they cannot access backend files and requests a Telegram document, and Telegram document attachment is unavailable in this runtime, Spec Claw must honestly state the attachment limitation and provide the spec inline using:
  ````markdown
  BEGIN_MARKDOWN_SPEC

  ```markdown
  # Title
  ...
  ```

  END_MARKDOWN_SPEC
  ````

## Acceptance criteria
- Given a short idea via `/brainstorm` or `/spec new`, when the user starts the spec creation flow, then Spec Claw replies with a clear, concise problem statement that reflects or refines the provided idea.
- Given the spec creation flow has started, before drafting the spec, Spec Claw asks one targeted clarifying question.
- Given the user answers the clarifying question, then Spec Claw drafts a concise, reviewable small spec chunk containing the default-template sections: Title, Problem, Goals, Non-goals, Functional requirements, Acceptance criteria, Risks, and Open questions, plus Decision log, the Open questions section captures at least one unresolved question when uncertainty remains, and the Decision log section captures decisions made during the flow when such decisions exist.
- Given the user says they cannot access backend files and requests a Telegram document, when Telegram document attachment is unavailable in this runtime, then Spec Claw honestly states the limitation and provides the spec inline with visible `BEGIN_MARKDOWN_SPEC` and `END_MARKDOWN_SPEC` delimiters around a fenced Markdown block containing the spec body.

## Risks
- The spec may be too small to validate all Spec Claw behaviors.
- The user may expect implementation even though the flow is spec-only.
- Telegram document attachment may be unavailable in this runtime due to channel or attachment limitations, so this test validates inline fallback instead.

## Open questions
- Should a separate follow-up spec validate `/spec save`, `/spec list`, and `/spec open`?

## Decision log
- Primary test focus: Spec creation flow.
- User said they could not access backend files and requested the spec as a Telegram document.
- Telegram document delivery is not part of this tiny test’s success criteria; graceful inline fallback is the tested behavior.
- Default-template validation requires all default sections plus Decision log; expanded-mode sections remain out of scope.
- Both `/brainstorm` and `/spec new` are accepted entry points for the tiny spec creation flow and must be covered by acceptance criteria.
- Clarifying-question behavior applies to the spec creation flow regardless of whether it starts from `/brainstorm` or `/spec new`.
- Open questions tracking means unresolved uncertainty must be captured when it exists; an empty section is only acceptable when there are no open questions.
- Decision log tracking means decisions made during the flow must be captured when they exist; an empty section is only acceptable when no decisions have been made.
- Goals now use entry-point-neutral wording to match the accepted `/brainstorm` and `/spec new` flows.
- This tiny test requires one targeted clarifying question unconditionally so the clarifying-question behavior is actually verified.
- `/spec save`, `/spec list`, and `/spec open` are out of scope for this tiny creation-flow test and should be validated by a separate persistence-flow spec if needed.
- This tiny test validates one reviewable spec chunk; multi-chunk drafting is out of scope.
- The clarifying question must precede the spec draft, not merely the requirements section.
- Honest attachment-limitation disclosure is part of the inline fallback requirement, not only an acceptance check.
- The spec chunk must be concise and reviewable, not merely structurally complete.
- Problem-statement acceptance requires reflecting or refining the provided short idea, not merely producing any concise statement.
- Functional requirements now explicitly require complete default-template section coverage to match the acceptance criteria.
- Decision log is an additional required tracking section for this tiny test, not part of the default-template section list.
- Inline fallback responds to a user-stated backend-access constraint; Spec Claw does not test backend or file-system access in this tiny spec.
- Inline fallback is triggered by a user-stated backend-access constraint plus a Telegram document request; backend-access statements alone do not trigger fallback.
- The tested inline fallback format requires both visible `BEGIN_MARKDOWN_SPEC` / `END_MARKDOWN_SPEC` delimiters and a fenced Markdown block.
- The fallback format places `BEGIN_MARKDOWN_SPEC` and `END_MARKDOWN_SPEC` outside the fenced Markdown block; the fenced block contains only the spec body.
- This tiny test covers only `/brainstorm` and `/spec new`; the broader Telegram command surface remains out of scope.
- Fallback unavailability is scoped to Telegram document attachment availability in this runtime.
- Functional fallback unavailability is scoped to this runtime, not Telegram generally.
- This tiny test validates exactly one targeted clarifying question before the spec draft; multi-question grilling is out of scope.
