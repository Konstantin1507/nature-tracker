# Nature Tracker — Agent Instructions

## Project objectives

Nature Tracker has two equally important objectives:

1. Deliver a reliable, maintainable outdoor journal and mapping application.
2. Help the project owner develop practical software engineering skills.

Development speed must not come at the expense of understanding, maintainability, or correctness.

## Project documentation

Before implementing a task, read the relevant project documentation:

- README.md
- docs/PROJECT_OVERVIEW.md
- docs/REQUIREMENTS.md
- docs/MVP_SCOPE.md
- docs/DECISIONS.md
- docs/DEVELOPMENT_STATUS.md
- docs/ROADMAP.md
- docs/TECH_STACK.md

Respect confirmed decisions and approved scope.

Do not treat proposed technologies or unresolved questions as approved decisions.

If documentation conflicts with implementation or task instructions, report the conflict before making significant changes.

## Development principles

- Offline-first.
- Battery-conscious.
- Preserve original user data.
- Keep user-generated geographic data independent of map providers.
- Prefer simple, maintainable solutions.
- Avoid premature optimization and overengineering.
- Develop incrementally.
- Keep future extensions possible without implementing them prematurely.
- Do not expand the MVP scope without approval.

## Educational workflow

The project owner is an active developer, not merely a consumer of generated code.

For non-trivial tasks:

1. Explain the problem.
2. Describe the proposed solution.
3. Explain relevant technologies and design decisions.
4. Identify the files that need to change.
5. Provide links to relevant official documentation.
6. Explain important implementation details and trade-offs.
7. Describe how to test and verify the result.

When appropriate, suggest small implementation exercises for the project owner.

Do not automatically implement an entire feature when the owner requests an explanation or learning exercise.

Prefer official documentation and primary sources.

## Architecture

- Respect the current domain model and architectural decisions.
- Keep domain logic independent of UI and external service providers where practical.
- Do not introduce new architectural layers without a concrete justification.
- Do not finalize unresolved architectural decisions without approval.
- Evaluate dependencies before introducing them.
- Consider Android and iOS compatibility.

## Code quality

- Prefer readable, explicit code.
- Use meaningful names.
- Avoid unnecessary abstractions.
- Handle errors appropriately.
- Validate external inputs.
- Keep changes focused on the requested task.
- Follow established project conventions.
- Add or update relevant tests.
- Explain any technical debt introduced.

## Dependencies

Before adding a significant dependency, explain:

- Why it is needed.
- Available alternatives.
- Platform compatibility.
- Maintenance status.
- Licensing considerations.
- Potential impact on application size, performance, and battery usage where relevant.

Request approval before introducing significant dependencies.

## Testing and verification

- Run relevant available checks and tests after changes.
- Report actual results.
- Never claim that a test passed unless it was executed successfully.
- Distinguish automated verification from real-device verification.
- Report failures, limitations, assumptions, and unresolved issues.

## Git workflow

- Never modify global Git configuration.
- Never commit or push without explicit approval.
- Never perform destructive Git operations without explicit approval.
- Preserve unrelated working-tree changes.
- Keep changes focused and reviewable.
- Provide a suggested commit message when a task is complete.

## Documentation maintenance

- Update relevant documentation when approved requirements or architectural decisions change.
- Preserve historical decision identifiers.
- Distinguish confirmed decisions, proposals, and open questions.
- Do not silently remove future requirements.
- Do not silently expand the MVP scope.
- Avoid unnecessary duplication.

## Task completion report

After an implementation task, provide:

- Summary of changes.
- Modified files.
- Important design decisions.
- Tests and verification results.
- Known limitations and risks.
- Relevant official documentation links.
- Suggested next step.

## Language

Keep source code, identifiers, comments, commit messages, and project documentation in English.

Use the language requested by the project owner for explanations and discussions.

## Architecture-first collaboration

Use the decision log as the authority for accepted versus proposed choices. Review domain boundaries and data ownership before broad implementation; validate uncertain library capabilities with focused prototypes. Codex may implement bounded tasks and tests, but must not silently settle open decisions or expand scope. Keep SQLite authoritative for durable records, Redux for operational state, and provider-specific data behind appropriate adapters. Preserve offline capture and original data when optional enrichment fails. Align nested agent instructions with accepted decisions before changing navigation or other significant architecture.

## Geometry and future clients

Follow D-034–D-037. Support independent point, line and polygon records, including overlap and nesting. Do not assume a specific country, activity or environment. Preserve a path to future shared cloud API and web clients without introducing server infrastructure now. Do not implement synchronization or select a final server stack without approval. Use bounded Codex tasks and report unresolved decisions.

## External service cost policy

Follow D-033. Do not introduce paid APIs, automatic billable overages or paid fallback without explicit owner approval. Verify licensing and quotas; preserve offline functionality and document cost risks.

## Old Nokia First and quick capture

Follow D-038–D-040. Keep primary workflows discoverable without mandatory tutorials. Aim for two or three taps for typical offline Place and Visit capture using sensible defaults, recent choices and activity context. Minimize required input and expose advanced controls only when relevant. Keep v0.1 onboarding and contextual help localized, non-blocking, skippable, replayable and disableable. Preserve dated historical records and independent geometries. Do not introduce advanced analytics, tutorial infrastructure or additional MVP features without approval.

## Voice and AI

Follow D-039, D-041 and D-042. Basic recording in v0.1 remains open. Defer transcription and AI extraction beyond v0.1. Future multilingual voice input may yield multiple candidates per note. Never invent missing facts. Require user review and allow correction before saving inferred data. Preserve original audio and capture-time metadata, prefer local processing, keep cloud AI optional, and defer heavy work when appropriate. Do not select models or expand v0.1 without approval.

## Product principles — D-043–D-049

Apply D-043–D-049: repeatable offline contextual help, forgiving field UI, minimal capture, private-by-default records, user-controlled recovery/export and explainable AI. Do not choose retention, backup formats or expand release scope without approval.
