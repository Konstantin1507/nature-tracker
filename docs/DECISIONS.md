# Nature Tracker — Decision Log

**Status:** Historical decisions and current amendments

**Last updated:** 2027-01-01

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

- Android-first sequencing and SQLite.
- Detailed offline map workflow and file-based media architecture.
- Detailed domain design, including how outings relate to activity types.

## Decision template

### D-XXX — Short title
- **Date:**
- **Status:** Proposed / Accepted / Rejected / Superseded
- **Decision:**
- **Reason/context:**
- **Consequences:**
