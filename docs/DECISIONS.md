# MVP Tracker — Decision Log

**Status:** Initial log  
**Last updated:** 2026-12-30

Record confirmed decisions separately from proposals. Add new entries when a decision is made.

## Confirmed decisions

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

## Proposals requiring approval

- Proposed domain concepts: Activity, Feature/Place, Observation, Track, Access Point, Vehicle Point.
- Proposed initial MVP scope in `MVP_SCOPE.md`.
- Proposed technical stack in `TECH_STACK.md`.
- Proposed first field-test target: summer 2027.

## Decision template

### D-XXX — Short title
- **Date:**
- **Status:** Proposed / Accepted / Rejected / Superseded
- **Decision:**
- **Reason/context:**
- **Consequences:**
