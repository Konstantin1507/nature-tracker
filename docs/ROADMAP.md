# Nature Tracker — Roadmap

**March 31, 2027** is the development target for a field-testable v0.1. Timing depends on device testing and offline map feasibility. Android-first is accepted. Android and iOS remain product targets.

The milestones and exit criteria below are proposed planning checkpoints. Later release work does not gate initial implementation. The earlier 4–6 month estimate assumed part-time development and learning alongside implementation. It is historical context only.

## 0. Discovery to implementation — current transition

Repository setup, GitHub connection and initial documentation are complete. Review the [scope](MVP_SCOPE.md), outline user journeys and identify questions that affect the first field test.

**Exit criteria** — The initial workflow is understood, open questions are recorded and approval to begin implementation is granted.

## 1. Technical validation

Set up the development environment and workflow. Evaluate the mobile stack, development builds, local persistence and testing approach. Check provider terms before prototyping offline downloads. Validate GPS permissions, offline rendering and restart persistence on devices.

**Exit criteria** — Record architecture choices, prototype results and remaining risks for review.

## 2. Application foundation

Initialize the app and basic screen navigation. Establish shared local storage, map display, current location, area downloads and offline viewing. Introduce linting, formatting, automated tests and continuous integration (CI) incrementally.

**Exit criteria** — A reproducible development build on the initial platform displays location and downloaded maps offline. Basic persistence and automated checks run.

Validate basic point, line and polygon creation/rendering, including nesting and overlap (D-034), during foundation and field workflow work. Review geometry persistence and validation before broad implementation.

## 3. Field workflow

Create and view independent Places. Record and review multiple Visits per Place across activities. Add input validation, error handling and tests for interrupted operations and unavailable connectivity.

**Exit criteria** — A user can save a Place before visiting, review repeat Visits after an offline restart and continue capture beyond map coverage.

Include basic onboarding, contextual help and offline instructions alongside core screens. Evaluate quick Place/Visit capture with minimal required input and realistic outdoor use (D-038–D-039). Defer advanced tutorials and voice-assisted capture.

## 4. Field validation

Run the [proposed field checks](MVP_SCOPE.md#proposed-field-checks) on agreed real devices. Test permissions, battery use, performance and outdoor usability. Investigate data loss, tune performance and fix critical failures.

**Exit criteria** — Review field results and document limitations for the first field-test build. Android is the initial field-test platform; iOS validation remains later.

## 5. Broader release preparation

Validate the core workflow on both Android and iOS. Verify privacy, backup and restore behavior and any supported export formats. Prepare release builds and end-user documentation.

**Exit criteria** — Review both platforms, recovery and export results, known limitations, release builds and user guidance before wider distribution.

## Later capabilities

Revisit [pending and future requirements](REQUIREMENTS.md) before scheduling features. Prototype background GPS before committing to tracking behavior. Evaluate migration and conflict handling before introducing cloud services.

## Architecture-first planning refinement (proposed)

Before broad implementation, review domain entities and relationships, module boundaries and provider adapters, then database schema/migrations and repository structure. Run focused map, GPS, background and SQLite prototypes in parallel to test assumptions. Use Codex for bounded implementation and tests under AGENTS.md; the owner approves significant decisions and scope changes. Do not postpone all implementation until future features are fully designed. Preserve the March 31 target and prioritize the confirmed field workflow, including deferred map download offers.
