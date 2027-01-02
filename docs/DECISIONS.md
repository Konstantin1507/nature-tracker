# Nature Tracker — Decision Log

**Status:** Historical decisions and current amendments

**Last updated:** 2027-01-02

Record confirmed decisions separately from proposals. Add new entries when a decision is made.

## Original decisions

Read these entries with D-012 through D-017 below. Product direction does not imply v0.1 inclusion.

### D-001 — Target platforms
**Decision:** Android and iOS.  
**Date:** 2026-12-30  
**Reason/context:** The app should be available on both major mobile platforms.

### D-002 — Product direction
**Decision:** Start as a personal tool, while keeping a path open for a product for other users.  
**Date:** 2026-12-30  
**Reason/context:** Real-world personal use will validate the product before broader expansion.

### D-003 — Standalone geographic records
**Decision:** Points and observations must be able to exist independently, without being attached to an activity or trip.  
**Date:** 2026-12-30

### D-004 — Geographic geometry
**Decision:** The product must account for points, lines, and polygons in its longer-term geographic model.  
**Date:** 2026-12-30  
**Implementation note:** Full line/polygon editing is not automatically part of MVP; preserve architectural flexibility.

### D-005 — Optional GPS track recording
**Decision:** Users should be able to record their own routes optionally, with points/observations added along the route.  
**Date:** 2026-12-30

### D-006 — GPS recording profiles
**Decision:** Provide at least an energy-saving and a more accurate recording mode, subject to technical validation.  
**Date:** 2026-12-30

### D-007 — Vehicle point and return
**Decision:** Users should be able to save the vehicle/parking location and navigate back toward it.  
**Date:** 2026-12-30

### D-008 — Access points and transport modes
**Decision:** Account for the fact that the vehicle may be far from the destination. Support the concepts of vehicle point, access point, and destination. Consider different access modes in the future.  
**Date:** 2026-12-30

### D-009 — Interchange formats
**Decision:** GPX/KML import/export is considered useful and should be included in the product plan.  
**Date:** 2026-12-30  
**Priority:** To be finalized.

### D-010 — Voice notes and AI
**Decision:** Voice recording, transcription, keyword extraction, and AI-assisted search are desired capabilities.  
**Date:** 2026-12-30  
**Priority:** Most advanced AI capabilities are deferred beyond the initial MVP.

### D-011 — Offline and battery principles
**Decision:** Offline operation and battery-conscious GPS behavior are core product principles.  
**Date:** 2026-12-30

## Amendments and new decisions — 2027-01-01

### D-012 — Identity and milestone
**Accepted.** Nature Tracker is a working name. March 31, 2027 replaces the proposed summer 2027 first field test as a development target only. D-001 and D-002 stand. Android-first sequencing is proposed.

### D-013 — Shared application and data
**Accepted.** One app and a shared data store serve all activity types. Share maps, location, persistence and geographic records. Add specialized forms, fields, filters and analytics incrementally.

### D-014 — Places and Visits
**Accepted.** D-003 remains valid. This amendment changes only the timing of Observation implementation. A Place exists independently of trips and Visits. Each Visit records an actual visit to one Place. A Place supports zero or more Visits with potentially different activity types. Implement Observations after v0.1 with the ability to stand alone. Preserve the possibility of provenance and outings spanning multiple Places and Visits. Entity design remains open.

### D-015 — Local operation and provider independence
**Accepted.** Extends D-004 and D-011. Require offline map downloads and viewing, current GPS location, local capture and restart persistence. Keep map integrations replaceable and user geography independent of provider caches. Respect provider terms. Plan no separate backend for v0.1. Defer authentication, cloud sync and multi-device support. Preserve originals and keep future migration and sync possible.

### D-016 — First field-test boundaries
**Confirmed scope.** The [v0.1 baseline](MVP_SCOPE.md) replaces the initial MVP proposal. It covers app initialization, GPS location, maps including offline downloads and viewing, Places, Visits and local persistence across restarts. D-014 and D-015 identify confirmed deferrals.

**Proposed scheduling.** Consider GPX/KML (D-009), voice, transcription and AI (D-010) after v0.1. Timing remains open. D-005 through D-008 remain product goals with first-release coverage unresolved. D-006 still requires technical validation. Field checks and roadmap milestones are proposals. D-017 records the subsequent mobile stack selection.

### D-017 — Initial mobile stack
**Confirmed in commit `706c8cb`.** Use Expo, React Native, React and TypeScript for the mobile app, with npm as the package manager. The root `.nvmrc` pins Node.js. See [implemented versions](TECH_STACK.md#implemented-mobile-stack). Navigation, local persistence and Expo build workflow remain open.

## Proposals requiring approval

- Android-first sequencing and SQLite (subsequently accepted in D-019/D-020).
- Detailed offline map workflow and file-based media architecture.
- Detailed domain design, including how outings relate to activity types.

## Additional decisions and proposals — 2027-01-01

Entries D-018 through D-037 and the original versions of D-038 and D-039 are dated 2027-01-01. Acceptance of an architectural direction does not imply implementation or inclusion of every related feature in v0.1.

### D-018 — Navigation
**Accepted.** React Navigation, not Expo Router. Align mobile/AGENTS.md before implementation; dependency installation is not yet verified.

### D-019 — Local database
**Accepted.** SQLite. Start experiments with expo-sqlite and raw SQL; evaluate Drizzle later if justified. Schema, migrations and recovery remain open.

### D-020 — Platform sequencing
**Accepted.** Android-first development and initial field testing; retain iOS compatibility. Supersedes earlier Android-first proposals, not D-001.

### D-021 — Native development workflow
**Provisionally accepted.** Expo Development Builds and Continuous Native Generation (Prebuild). Validate on Android; prefer established libraries before custom native modules. Native configuration and iOS validation remain open.

### D-022 — Map engine and providers
**Proposed.** Evaluate MapLibre React Native and OpenFreeMap for offline operation. Verify SDK compatibility, licensing, download limits and device behavior before adoption. Google Maps is a possible future online provider, not a required second engine. Preserve provider independence.

### D-023 — Deferred map downloads
**Accepted.** Capture geography without internet or downloaded maps. On restored connectivity, detect missing coverage around saved records and offer a user-confirmed download. v0.1 covers Places; tracks, polygons and corridor optimization remain future scope. Keep provider cache separate from user records.

### D-024 — Application state management
**Accepted.** Redux Toolkit for shared operational state, React hooks for local UI state, SQLite as source of truth for saved data. No Redux Saga initially. Consider listener middleware and async thunks as needed; defer RTK Query versus TanStack Query. Do not put complete GPS histories in Redux.

### D-025 — Caching strategy
**Proposed.** Use library-managed caches and memoized selectors where useful; add caching only when justified. Separate disposable caches from durable user records and downloaded offline maps. No Redis in v0.1; reconsider only for a future backend if justified.

### D-026 — Deferred weather enrichment
**Accepted product direction; v0.1 inclusion open.** Save original records offline and retrieve historical weather for original event time and location when connectivity permits. Include points, events and future polygons/routes; spatial sampling remains open. Preserve provider, weather timestamp, retrieval timestamp and available resolution/quality information. Distinguish modeled estimates from measurements. Persist retryable work; do not overwrite original user facts. Provider selection and historical availability/latency remain open.

### D-027 — Data interoperability and sharing
**Accepted product direction; implementation scope open.** Extend D-009 with import/export adapters, external routes and device data (including sonar), provenance, validation, duplicate handling and selective user-controlled file sharing without a mandatory backend. GPX, KML/KMZ and GeoJSON are initial candidates; CSV, FIT, GeoTIFF, MBTiles and versioned native JSON/ZIP are possible extensions. Distinguish planned/imported Route from recorded Track; imported recorded tracks may remain Tracks. Verify vendor capabilities and licenses. Exact formats, fields and priorities remain proposals.

### D-028 — Location and GPS architecture
**Proposed.** Evaluate expo-location and expo-task-manager behind a replaceable Location Service. Preserve timestamp, coordinates, accuracy and optional altitude, speed and heading. GPS works independently of maps and internet. Consider walking, stationary fishing, boat, transport, hiking and ice-fishing scenarios; keep activity, environment and GPS profile independent. Background recording, sampling thresholds and recovery require device tests and scope approval.

### D-029 — Motion-aware adaptive tracking
**Proposed.** Use motion signals (pedometer, accelerometer or native activity recognition) to reduce GPS sampling while stationary, resume on movement and retain periodic checks and manual fresh fixes. No steps does not imply no movement (boat or vehicle). Consider battery state and manual overrides. Expo step subscriptions have background limitations; validate native alternatives, wake-up delay, accuracy and actual battery savings. Start with ordinary tracking before adaptive optimization.

### D-030 — Activity metrics and statistics
**Accepted product direction; detailed model and v0.1 scope open.** Support distance, steps, duration, movement/stops and activity-specific counters such as drilled holes, bites, catches, depth and harvest weight. Derive statistics from timestamped source events and measurements where practical; retain provenance, support corrections and filter GPS drift. Consider configurable counters, voice input and aggregation by time/area. Automatic drilling detection is research only.

### D-031 — Connectivity and persistent task queue
**Accepted direction.** NetInfo for connectivity and SQLite-backed durable deferred work. Check on connectivity recovery, launch and foreground resume. Respect metered networks, user consent and battery constraints. Define retry/backoff, idempotency and interrupted-job recovery. OS background scheduling is not guaranteed; implementation mechanism remains open. Avoid a general-purpose queue framework until needed.

### D-032 — File storage and media management
**Proposed.** Use expo-file-system as initial candidate, durable local files for originals and SQLite for metadata/relationships. Separate cache, use relative paths, preserve original audio and separate transcripts. Support future photos, video, audio and documents, backup and selective export. Camera, picker, audio, video, image processing and sharing libraries remain candidates. File lifecycle, consistency and v0.1 media scope remain open.

### D-033 — External services and cost policy
**Accepted.** Free-first: v0.1 and the free tier must not require paid third-party APIs or incur automatic usage charges. Prefer local processing, open data and legally permitted free services. Verify commercial-use rights, attribution, quotas, offline/caching rights and pricing before adoption. Enforce available spending limits and degrade gracefully when quotas are exhausted; do not silently switch to paid providers. Keep providers replaceable and core offline capture independent of external services. Paid APIs may be considered for a future paid tier only after explicit approval, viable unit economics and cost controls. Monetization, pricing and specific providers remain open.

### D-034 — Geometry in v0.1
**Accepted.** Extend D-004, D-016 and D-023: support creation, local persistence and map display of points, lines and polygons in v0.1, including nested and overlapping polygons. Do not impose non-overlap or automatic containment relationships. Advanced GIS editing and automated track recording remain separate scope decisions. Exact drawing UX, validation and offline coverage sampling remain open.

### D-035 — International activity model
**Accepted direction.** Design for worldwide outdoor use, including diving, marine and desert environments. Keep activity type, environment and tracking profile independent and extensible. Specialized sensors, marine navigation and underwater positioning are not MVP commitments.

### D-036 — Future cloud and web architecture
**Accepted direction.** Preserve mobile offline-first operation with SQLite; a future shared cloud API should serve mobile and web clients. Node.js, Express or Fastify, PostgreSQL/PostGIS and an ORM are candidates, not finalized selections. Cloud, web and sync remain deferred beyond v0.1. Define identity, revisions, deletions, conflict handling and retries before implementing sync. Keep domain rules independent of persistence adapters where practical.

### D-037 — Codex collaboration
**Accepted direction.** Use Codex for bounded tasks, reviews, prototypes and tests under AGENTS.md. Owner approves significant architecture and scope changes. Align nested instructions before implementation. Git commits and pushes require explicit approval.

## Product experience decisions — 2027-01-02

### D-038 — Old Nokia First
**Accepted product principle.** Keep the primary interface minimal, intuitive and usable without mandatory training. Prefer short, discoverable field workflows and progressive disclosure of advanced features. Optional contextual hints or short GIF demonstrations may help with genuinely complex actions. Exact navigation and interaction design remain open. This is a usability principle, not a legacy-device compatibility requirement.

**Original decision (2027-01-01) — User onboarding, tutorials and contextual help.** The v0.1 commitment stands. Offer brief, skippable onboarding, contextual first-use hints and basic offline help. Localize guidance and let users skip, disable and replay it without interrupting capture. D-043 extends this approach. Advanced interactive tutorials, video and AI assistance remain deferred. The exact UI and implementation remain open.

### D-039 — Quick capture
**Accepted direction.** Minimize required input for offline capture of Places and their supported geometries. Allow optional details to be added later. Do not require an outing, account, connectivity or optional enrichment to save a Place. Exact fields and editing workflows remain open.

**Original decision (2027-01-01) — Quick capture and voice-assisted data entry.** Aim for two or three taps for typical offline Place or Visit capture. Use sensible defaults, recent selections and activity context. Avoid mandatory text where practical and allow later detail entry. Drawing geometry and granting permissions may take more taps. Apply the same principle to future Events and Observations.

The original decision deferred voice capture and processing beyond v0.1. D-041 reopens only basic offline recording for v0.1. D-041 and D-042 carry forward the voice requirements extending D-010 and D-032.

### D-040 — Spatial and temporal history
**Accepted product direction.** Preserve dated Visits and, in later scope, Observations and environmental changes so users can retrospectively compare the same area over time. Independent overlapping and nested geometries may describe different natural features or resources, such as thyme, mushrooms and wild strawberries. Preserve historical facts rather than replacing them with current conditions. Advanced temporal visualization, predictive analytics and AI remain deferred; no additional v0.1 features are implied.

### D-041 — Voice-Assisted Quick Capture
**Accepted product direction.** Provide voice as an alternative quick-capture method. Save original audio offline with available capture-time and location metadata. Inclusion of basic voice recording in v0.1 remains open.

For future voice-assisted entry, support multilingual voice input and deferred transcription. A single note may yield multiple candidate records to create or enrich. Preserve originals and distinguish inferences from user facts. AI must never invent missing information. Require user review and allow correction of AI-generated structured data before saving it to the journal. This review does not block saving the original audio. Transcription, structured extraction and AI processing remain beyond v0.1.

### D-042 — Local AI First
**Accepted architectural direction.** Prefer on-device AI without per-request fees where feasible. Keep cloud AI optional and subject to D-033, explicit approval and appropriate consent. Defer resource-intensive processing when appropriate to protect battery life. Keep AI providers replaceable and derived outputs separate from original user data. Models, libraries, device feasibility and implementation timing remain open.

### D-043 — Contextual Help & Progressive Disclosure
**Accepted.** Provide optional, repeatable offline tooltips for ordinary functions and short on-demand animations for complex functions and analytics. No mandatory tutorials. Animation format remains open.

### D-044 — Forgiving UI
**Accepted product direction.** Support correction, undo and recovery of accidentally deleted records. Soft deletion is a candidate; retention and permanent deletion rules remain open.

### D-045 — Field First
**Accepted.** Prioritize readable, high-contrast controls, large primary touch targets, one-handed use and minimal typing in outdoor conditions. Validate on devices.

### D-046 — Save Now, Organize Later
**Accepted.** Extend D-039: allow incomplete capture and later organization without unnecessary mandatory fields.

### D-047 — Privacy First
**Accepted.** Keep records private by default. Sharing and external AI processing require explicit user consent.

### D-048 — Data Ownership
**Accepted product requirement.** Provide recovery, backup, restore, migration and export paths independent of mandatory cloud services. Preserve original records and supported attachments. Exact formats, retention, backup destination and minimum v0.1 recovery scope remain open. Recovery after device loss requires an independently stored backup.

### D-049 — Explainable AI
**Accepted future direction.** Explain recommendations using supporting observations, sources and uncertainty; distinguish inference from facts. No predictive AI commitment for v0.1.

## Decision template

### D-XXX — Short title
- **Date:**
- **Status:** Proposed / Accepted / Rejected / Superseded
- **Decision:**
- **Reason/context:**
- **Consequences:**
