# MVP Tracker — MVP Scope

**Status:** Draft proposal; requires user approval  
**Last updated:** 2026-12-30

This document separates a realistic first release from the broader product vision. It is not a final commitment.

## Proposed MVP objective

Deliver a reliable Android and iOS app that lets the user save outdoor places and observations, record an optional GPS outing, understand the basic weather context, and find the way back to a saved vehicle location.

## Proposed MVP features

### Must-have candidates
- Create and manage standalone points/observations.
- Create basic activities/trips.
- Capture date, time, coordinates, description, and photos.
- Display saved points on a map.
- Optional GPS track recording with start/pause/resume/stop.
- Add waypoints during track recording.
- Save a vehicle location and show direction/distance back to it.
- Basic current weather context when internet is available.
- Local/offline persistence for core records and GPS recording.
- Basic browsing/history of saved records.
- Android and iOS support.

### Important design provisions, implementation may follow later
- Geometry model capable of points, lines, and polygons.
- Clear separation of Activity, Place/Feature, Observation, Track, Vehicle Point, and Access Point.
- Extensible activity categories.
- Media attachments that can later include audio and video.
- Data model that can accommodate historical weather and AI-generated metadata.

### Proposed post-MVP features
- Polygon and line drawing/editing tools.
- Historical weather for 7–10 days before a visit.
- GPX/KML import and export.
- Voice recording and transcription.
- Advanced search and filters.
- Return navigation along a recorded track.
- Cloud synchronization across devices.
- Video attachments.
- AI extraction, semantic search, and observation comparisons.

## Explicit non-goals for the first release
- Full AI-powered nature assistant.
- Predictive mushroom or fishing recommendations.
- Complex social/community features.
- Full multi-mode routing for vehicles, boats, and snowmobiles.
- Sophisticated GIS editing comparable to dedicated GIS software.

## MVP acceptance principles

The first release should be considered field-testable only when:
1. A user can create and retrieve a standalone observation.
2. A user can save a place and see it on a map.
3. A user can record a route without relying on continuous internet access.
4. A user can add waypoints while recording.
5. A user can save a parking location and navigate back toward it.
6. Core data is not lost when the app is temporarily offline or interrupted.
7. Battery use and location permission behavior have been tested on real devices.

## Scope warning

Background GPS, offline maps, reliable synchronization, and iOS/Android permission differences are substantial engineering tasks. Their feasibility and exact scope should be validated early with small technical prototypes.
