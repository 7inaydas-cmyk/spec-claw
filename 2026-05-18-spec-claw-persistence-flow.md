# Spec Claw Persistence Flow

## Problem
Spec Claw needs a small, focused validation spec for persistence commands after a spec draft exists, without retesting creation-flow behavior or expanding into implementation, real Telegram document attachment delivery, or runtime configuration changes.

## Goals
- Confirm Spec Claw can save a drafted Markdown spec with `/spec save <slug>`.
- Confirm the saved Markdown exists in the specs workspace.
- Confirm `/spec list` shows the saved spec.
- Confirm `/spec open <slug>` retrieves the saved spec content or a concise retrievable representation.

## Non-goals
- Validating `/brainstorm` behavior.
- Validating `/spec new` creation-flow behavior.
- Testing implementation handoff behavior.
- Testing backend access or file-system access by the user.
- Testing real Telegram document attachment delivery.
- Testing the full Telegram command surface beyond `/spec save <slug>`, `/spec list`, and `/spec open <slug>`.
- Changing runtime code or configuration.

## Functional requirements
- Given a reviewable Markdown spec draft exists in the active Spec Claw flow, Spec Claw must accept `/spec save <slug>` for an explicit user-provided slug.
- Spec Claw must persist the saved spec as Markdown in the specs workspace using the requested slug or the runtime-defined filename convention for that slug.
- Spec Claw must confirm whether the save succeeded or failed without implying user backend/file-system access is required.
- Spec Claw must accept `/spec list` and return a concise list that includes the saved spec.
- Spec Claw must accept `/spec open <slug>` and return the saved spec content or a concise retrievable representation of it.
- Spec Claw must keep this validation limited to persistence commands and must not invoke implementation handoff or real Telegram document attachment delivery.

## Acceptance criteria
- Given a reviewable Markdown spec draft exists and `persistence-test` is not already used, when the user runs `/spec save persistence-test`, then Spec Claw writes a Markdown file to the specs workspace and confirms the save.
- Given the spec has been saved, when the user runs `/spec list`, then the response includes a runtime-defined identifier for the saved spec, such as slug, filename, title, or a combination, sufficient for the user to identify and open it.
- Given the `persistence-test` spec has been saved, when the user sends `/spec open persistence-test`, then Spec Claw returns the saved spec content or a concise retrievable representation that matches the saved Markdown spec.
- Given the user only exercises `/spec save <slug>`, `/spec list`, and `/spec open <slug>`, then Spec Claw does not retest `/brainstorm` or `/spec new`, does not initiate implementation handoff, and does not attempt real Telegram document attachment delivery.
- Given persistence validation is being performed, then success does not depend on the user having backend or file-system access.

## Risks
- The runtime may already define duplicate slug handling, and this spec should not contradict that existing behavior.
- Saved-spec filename conventions may include dates or other runtime-defined prefixes beyond the user-provided slug.
- A concise `/spec open <slug>` response may differ from raw file contents while still proving the saved spec can be retrieved.

## Open questions
- What exact behavior should `/spec save <slug>` use when the requested slug already exists: reject, overwrite after confirmation, version the filename, or open the existing spec?
- What exact filename convention maps a user-provided slug to a Markdown file in the specs workspace?
- Should `/spec list` show only user-facing slugs, full filenames, titles, or a combination?

## Decision log
- This follow-up spec is separate from the finalized tiny creation-flow spec tagged `tiny-spec-reviewed-v1`.
- The persistence validation scope is limited to `/spec save <slug>`, `/spec list`, and `/spec open <slug>`.
- `/brainstorm` and `/spec new` creation-flow validation are out of scope for this follow-up spec.
- The spec verifies saved Markdown exists in the specs workspace without requiring backend or file-system access by the user.
- Duplicate slug behavior is left as an Open question because it is not specified here as a current runtime rule.
- Implementation handoff, runtime code/config changes, full Telegram command-surface testing, and real Telegram document attachment delivery are out of scope.
