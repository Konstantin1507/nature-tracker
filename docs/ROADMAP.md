# MVP Tracker — Roadmap

**Status:** Indicative roadmap  
**Last updated:** 2026-12-30

The roadmap is milestone-based rather than a fixed delivery promise. The previously discussed summer 2027 field test is an aspiration.

## Phase 0 — Discovery and requirements
- Consolidate product vision and requirements.
- Confirm MVP boundaries.
- Identify open questions and risks.
- Define initial user journeys.

**Exit criteria:** Requirements and MVP scope reviewed and approved.

## Phase 1 — Technical discovery and architecture
- Compare React Native / Expo options and native capabilities needed for background GPS.
- Evaluate map providers and offline-map options.
- Design core data model and local persistence.
- Decide synchronization and backup approach.
- Create repository and development workflow.
- Prototype location capture and background tracking early.

**Exit criteria:** Architecture decision record and small technical proofs for high-risk capabilities.

## Phase 2 — Foundation
- Initialize mobile app and backend (if cloud backend is in MVP).
- Configure environments, linting, formatting, tests, and CI.
- Implement local data storage and core domain models.
- Implement basic navigation and map screen.

**Exit criteria:** App runs on Android and iOS development environments with basic data persistence.

## Phase 3 — Core field workflow
- Standalone points and observations.
- Activities/trips.
- Photo attachments.
- Map display.
- GPS track recording and waypoint creation.
- Vehicle point and return direction/distance.

**Exit criteria:** A complete basic outing can be recorded and reviewed.

## Phase 4 — Reliability and weather
- Offline behavior and recovery.
- Battery/performance tuning.
- Weather integration.
- Error handling and data validation.
- Device testing in real outdoor conditions.

**Exit criteria:** Reliable field test with documented limitations.

## Phase 5 — Field testing and release preparation
- Test on Android and iOS devices.
- Fix critical bugs.
- Verify backup/export and privacy behavior.
- Prepare release builds and user documentation.

**Exit criteria:** First usable field-test release.

## Later roadmap
- GPX/KML import/export.
- Lines and polygons UI.
- Historical weather.
- Voice notes and transcription.
- Search and AI analysis.
- More activity types and access modes.

## Schedule note

A rough 4–6 month estimate was discussed for a first release, assuming part-time development and learning alongside implementation. This is a planning guess, not a commitment. Scope, platform constraints, and available time may change it.
