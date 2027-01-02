# Nature Tracker — Technical stack

## Implemented mobile stack

Commit `706c8cb` initialized the mobile app with npm and Node.js 22.21.1, pinned in the root [`.nvmrc`](../.nvmrc). The [manifest](../mobile/package.json) declares the following versions. The [npm lockfile](../mobile/package-lock.json) records the resolved versions.

| Package | Declared | Locked |
|---|---|---|
| Expo | `~58.1.5` | `58.1.5` |
| React | `19.3.0` | `19.3.0` |
| React Native | `0.88.2` | `0.88.2` |
| TypeScript | `~6.0.3` | `6.0.3` |

The entry point `mobile/index.ts` registers `App.tsx` with Expo. TypeScript strict mode is enabled. React Navigation is accepted (D-018); installation is not verified. See [development status](DEVELOPMENT_STATUS.md#open-issues) for outstanding validation, audit findings and instruction alignment.

## Confirmed architectural constraints

- Use one mobile app and shared local persistence across activity types. Keep core capture offline and saved data available after restart.
- Keep domain logic independent of map providers. Separate user coordinates, Places, tracks and polygons from provider-specific map storage. Honor licensing, download limits and offline storage rules.
- Require offline downloads and viewing in v0.1. Support future provider changes, base-map switching and optional satellite, terrain and other layers where available.
- Preserve original user data independently of external services wherever practical. Leave room for migration and future sync without building server infrastructure now.
- Separate geometry from descriptive properties and Observation content. Support basic creation, persistence and display of points, lines and polygons in v0.1; advanced editing remains deferred (D-034).
- Preserve original media and user facts separately from derived content. Leave room for historical weather with source and timestamp and separately identifiable AI-generated metadata.
- Keep GPS use battery-conscious.

## Proposed implementation

| Area | Candidate and evaluation |
|---|---|
| Native integrations | Evaluate native integrations incrementally. Prefer established compatible libraries before custom native modules. |
| Local data | SQLite accepted; expo-sqlite with raw SQL for initial experiments. Drizzle remains optional. Validate offline writes and restart persistence. No schema, fields or enumeration strategy selected. |
| Geographic model | Consider GeoJSON Point, LineString and Polygon, with MultiPoint, MultiLineString and MultiPolygon where useful. |
| Future tracking | Preserve time-ordered position samples independently of any rendered line. |
| Integration | Keep domain models independent of UI and isolate replaceable services behind interfaces. |

## Proposed media architecture

If attachments are included, normally keep original photos, videos and audio in file storage. Store metadata and entity relationships in the database instead of media BLOBs. Future cloud object storage is optional. Keep voice recordings and generated transcripts separate. AI must never overwrite originals.

## Server options

No separate backend is planned for v0.1. Defer authentication, cloud sync and multi-device support. PostgreSQL with PostGIS may be evaluated for future geographic queries. Earlier candidates such as Node.js, Express, MongoDB, Redis and Docker are not required as backend infrastructure for v0.1.

Future cloud direction (D-036): Node.js with Express or Fastify, PostgreSQL/PostGIS and an ORM are candidates. A shared API should serve mobile and web. Keep mobile SQLite authoritative for offline capture and separate domain rules from local/remote persistence adapters. Sync protocol, identifiers, revisions, tombstones, conflict resolution and retries require design before implementation. Docker and Sonar tooling are not mandated for v0.1.

## Historical alternatives

The earlier server proposal paired Node.js and Express with MongoDB for document storage and geospatial indexes. Redis was optional for caching or jobs and Docker was considered for local services. Jest, Supertest and React Native testing tools were candidates for automated testing. None is required. Introduce queues, caches or cloud infrastructure only when justified.

## Open technical decisions and risks

### Initial field workflow

- Compare map providers and rendering libraries for permitted downloads, offline storage limits, detail levels and size estimates. Test offline rendering and behavior outside coverage.
- Evaluate Expo workflow options (managed, prebuild or bare), development build configuration, testing infrastructure and device coverage.
- Validate Android and iOS location permissions, GPS accuracy and battery use on devices. Android-first sequencing is accepted; iOS remains a product target.
- Validate expo-sqlite; choose SQL schema, migration strategy, backup and recovery approach. Test interrupted writes and restart behavior before relying on the storage design.

### Conditional and future investigations

- Before committing to background tracking, prototype screen-off operation, platform permission limits, configurable sampling intervals, accuracy versus power use and recovery after interruption or reboot.
- For return guidance, check compass availability and poor GPS accuracy. For interchange, test GPX/KML compatibility and waypoint metadata preservation.
- Before introducing remote storage, evaluate hosting, authentication, media backup, sync protocol, conflict resolution and duplicate prevention.

## Stack decisions after initialization

| Area | Decision or candidate | Status |
|---|---|---|
| Navigation | React Navigation | Accepted |
| State | Redux Toolkit + React hooks; no Saga | Accepted |
| Database | SQLite; expo-sqlite / raw SQL first | Accepted direction |
| Native workflow | Expo Development Build + CNG | Provisional |
| Maps | MapLibre React Native / OpenFreeMap | Proposed, validate terms and offline behavior |
| Location | expo-location / expo-task-manager | Proposed |
| Motion | expo-sensors / native activity recognition | Proposed |
| Connectivity | @react-native-community/netinfo | Accepted direction |
| Deferred work | SQLite-backed tasks; scheduling mechanism open | Accepted direction |
| Files | expo-file-system; durable originals and separate cache | Proposed |
| Remote query cache | RTK Query / TanStack Query | Deferred |
| Redis | Not required for v0.1 | Proposed caching strategy; no backend planned |

These choices are not evidence of installed packages. See [D-018–D-032](DECISIONS.md).

## Official references for evaluation

- [React Navigation](https://reactnavigation.org/docs/getting-started/), [Redux Toolkit](https://redux-toolkit.js.org/), [listener middleware](https://redux-toolkit.js.org/api/createListenerMiddleware)
- [Expo SQLite](https://docs.expo.dev/versions/latest/sdk/sqlite/), [development builds](https://docs.expo.dev/develop/development-builds/introduction/), [CNG](https://docs.expo.dev/workflow/continuous-native-generation/)
- [MapLibre React Native](https://maplibre.org/maplibre-react-native/docs/), [OpenFreeMap terms](https://openfreemap.org/tos/)
- [Expo Location](https://docs.expo.dev/versions/latest/sdk/location/), [TaskManager](https://docs.expo.dev/versions/latest/sdk/task-manager/), [Sensors](https://docs.expo.dev/versions/latest/sdk/sensors/), [Android activity transitions](https://developer.android.com/develop/sensors-and-location/location/transitions)
- [NetInfo](https://github.com/react-native-netinfo/react-native-netinfo), [Expo FileSystem](https://docs.expo.dev/versions/latest/sdk/filesystem/), [Expo Audio](https://docs.expo.dev/versions/latest/sdk/audio/)
- [Historical weather candidate](https://open-meteo.com/en/docs/historical-weather-api), [GPX](https://www.topografix.com/gpx.asp), [GeoJSON](https://www.rfc-editor.org/rfc/rfc7946), [KML](https://developers.google.com/kml/documentation/kmlreference)

References are starting points, not a completed compatibility or licensing review.

## External service cost policy

D-033 requires free-first provider selection. Evaluate commercial-use rights, attribution, offline rights, quotas and billing exposure before adoption. Paid providers are future paid-tier candidates only, subject to approval and sustainable economics.

## Local AI direction

D-041 and D-042 favor offline audio capture and on-device transcription and extraction where feasible. Evaluate model licensing, language quality, memory, storage, latency, battery and platform compatibility before selection. Keep optional cloud providers replaceable and subject to D-033 and consent. No model or library is selected.

## Product principles — D-043–D-049

Design for recoverable records, safe migrations and independent backup/restore/export. Soft deletion, undo implementation, backup format and retention are not selected. Validate restore and migration behavior before relying on it.
