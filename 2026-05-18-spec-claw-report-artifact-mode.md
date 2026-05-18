# Spec Claw Report Artifact Mode

## Problem
Long Spec Claw outputs can exceed Telegram-safe message length or become hard to review in chat. Spec Claw needs a focused report artifact mode that saves complete long reports as Markdown files under `/workspace/specs/reports/` and sends only a short Telegram summary/index with clear instructions for retrieving chunks on request.

## Goals
- Detect when a response is likely too long for safe direct Telegram delivery.
- Save the full report as a Markdown artifact under `/workspace/specs/reports/`.
- Send a concise Telegram summary/index instead of streaming the full report directly into chat.
- Provide chunk retrieval on request with visible chunk markers.
- Avoid false claims that a Telegram document attachment was delivered.

## Non-goals
- Migrating report delivery to Discord.
- Testing or requiring actual Telegram document attachment delivery.
- Testing implementation handoff behavior.
- Changing repo-forensics methodology itself.
- Testing backend access or file-system access by the user.
- Changing runtime code or configuration.

## Functional requirements
- Spec Claw must identify long outputs before sending when the response is likely to exceed Telegram-safe length or readability limits.
- When long-output handling is triggered, Spec Claw must save the full report as a Markdown artifact under `/workspace/specs/reports/`.
- The saved report artifact must contain the complete report body that would otherwise have been too long to send directly.
- Spec Claw must send a short Telegram summary/index that identifies the report artifact, summarizes the report, and explains how the user can request chunks.
- Spec Claw must support chunk retrieval by sending requested report chunks inline with visible chunk boundary markers.
- Spec Claw must not claim that a Telegram document attachment was sent unless an attachment-delivery tool confirms delivery for that exact report.
- Spec Claw must keep report artifact mode limited to long-output delivery behavior and must not change repo-forensics evidence standards or implementation handoff behavior.

## Acceptance criteria
- Given a Spec Claw report is likely to exceed Telegram-safe length or readability limits, when Spec Claw prepares the response, then it saves the complete Markdown report under `/workspace/specs/reports/` instead of streaming the full report directly into Telegram.
- Given a report artifact has been saved, when Spec Claw responds in Telegram, then the response includes a concise summary/index with the artifact filename or report identifier, the main sections covered, and clear chunk retrieval instructions.
- Given the user requests a specific chunk of a saved report, when Spec Claw returns that chunk, then the response uses the exact chunk marker format `REPORT_CHUNK n/m`, `BEGIN_CHUNK`, chunk content, and `END_CHUNK`.
- Given a report artifact is saved but no Telegram attachment-delivery tool confirms document delivery, when Spec Claw summarizes the result, then it does not claim that a Telegram document attachment was sent.
- Given report artifact mode is active, then Spec Claw does not change the underlying repo-forensics methodology, does not initiate implementation handoff, and does not require backend or file-system access by the user.

## Risks
- Long-output detection may be approximate, so some borderline responses may be summarized as artifacts even if they could fit in Telegram.
- Chunk retrieval may require stable artifact filenames and chunk numbering so users can request the intended section.
- Users may expect a Telegram document attachment, so the summary must be explicit when only an inline summary and chunk retrieval are available.

## Open questions
- What exact Telegram-safe length threshold should trigger report artifact mode?
- What chunk size should Spec Claw use for report chunk retrieval?
- Should chunk retrieval support only numeric chunks, named sections, or both?
- What filename convention should report artifacts use under `/workspace/specs/reports/`?

## Decision log
- Report artifact mode is intended for long-output delivery management, not for changing repo-forensics methodology.
- Full reports are saved as Markdown artifacts under `/workspace/specs/reports/`.
- Telegram receives a short summary/index by default when report artifact mode is triggered.
- Chunk retrieval must use visible boundary markers so users can tell where a returned chunk begins and ends.
- Actual Telegram document attachment delivery is out of scope unless a delivery tool confirms the specific attachment was sent.
- Backend or file-system access by the user is out of scope; the chat response must provide enough summary and retrieval instructions for review through Telegram.
