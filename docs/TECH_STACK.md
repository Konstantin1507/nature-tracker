# MVP Tracker — Technical Stack

**Status:** Candidate stack, not yet approved  
**Last updated:** 2026-12-30

## Product platforms
- Android
- iOS

## Candidate technologies
The following are initial candidates based on the project's learning goals and existing familiarity. They still need technical evaluation.

| Area | Candidate | Notes |
|---|---|---|
| Mobile app | React Native + Expo | Verify background GPS, native modules, maps, and offline requirements against the selected Expo/RN versions. |
| Language | TypeScript | Shared types and stronger maintainability. |
| Backend | Node.js + Express | Candidate API service. |
| Database | MongoDB | Geospatial queries and document-oriented records are relevant. |
| Cache / jobs | Redis | Optional; introduce only when justified. |
| Containers | Docker | Local development and backend services. |
| Testing | Jest / Supertest; React Native testing tools | Exact tooling to be selected. |
| Geographic interchange | GeoJSON, GPX, KML | Different roles: internal geometry and exchange formats. |

## Architecture principles

1. Prefer local-first capture for field reliability.
2. Keep domain models independent of UI components.
3. Separate geometry from feature properties and observation content.
4. Treat GPS track points as time-series data, not merely a static line.
5. Preserve original media and source data.
6. Make external integrations replaceable behind service interfaces.
7. Avoid adding infrastructure (Redis, queues, cloud services) before there is a clear need.
8. Validate background location and offline maps with prototypes before committing to implementation details.

## Geographic data

GeoJSON is a strong candidate for representing:
- `Point`
- `LineString`
- `Polygon`
- Multi-geometries where needed

MongoDB geospatial indexes and operators may be suitable for spatial searches. The exact schema and indexing strategy must be designed and tested.

## Key technical risks to investigate early

- Background GPS behavior and permissions on Android and iOS.
- Battery consumption and configurable sampling.
- Offline map tile storage, licensing, and provider terms.
- Local database choice and data migration strategy.
- Media storage and backup.
- Synchronization conflicts and duplicate prevention.
- GPS accuracy and compass availability.
- GPX/KML compatibility and metadata preservation.

## Decisions still open

- Expo managed/prebuild/bare approach.
- Map provider and offline map strategy.
- Local database.
- Backend hosting and authentication.
- Cloud media storage.
- Sync protocol and conflict resolution.
- Whether Redis is needed in the first backend version.
