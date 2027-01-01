# Nature Tracker — Technical stack

## Implemented mobile stack

Commit `706c8cb` initialized the mobile app with npm and Node.js 22.21.1, pinned in the root [`.nvmrc`](../.nvmrc). The [manifest](../mobile/package.json) declares the following versions. The [npm lockfile](../mobile/package-lock.json) records the resolved versions.

| Package | Declared | Locked |
|---|---|---|
| Expo | `~58.1.5` | `58.1.5` |
| React | `19.3.0` | `19.3.0` |
| React Native | `0.88.2` | `0.88.2` |
| TypeScript | `~6.0.3` | `6.0.3` |

The entry point `mobile/index.ts` registers `App.tsx` with Expo. TypeScript strict mode is enabled. Navigation remains open between React Navigation and Expo Router. See [development status](DEVELOPMENT_STATUS.md#open-issues) for outstanding validation, audit findings and instruction alignment.

## Confirmed architectural constraints

- Use one mobile app and shared local persistence across activity types. Keep core capture offline and saved data available after restart.
- Keep domain logic independent of map providers. Separate user coordinates, Places, tracks and polygons from provider-specific map storage. Honor licensing, download limits and offline storage rules.
- Require offline downloads and viewing in v0.1. Support future provider changes, base-map switching and optional satellite, terrain and other layers where available.
- Preserve original user data independently of external services wherever practical. Leave room for migration and future sync without building server infrastructure now.
- Separate geometry from descriptive properties and Observation content. Allow points, lines and polygons without requiring editing tools in v0.1.
- Preserve original media and user facts separately from derived content. Leave room for historical weather with source and timestamp and separately identifiable AI-generated metadata.
- Keep GPS use battery-conscious.

## Proposed implementation

| Area | Candidate and evaluation |
|---|---|
| Native integrations | Evaluate native integrations incrementally. Prefer established compatible libraries before custom native modules. |
| Local data | SQLite shared across activities. Validate offline writes and restart persistence. No schema, fields or enumeration strategy selected. |
| Geographic model | Consider GeoJSON Point, LineString and Polygon, with MultiPoint, MultiLineString and MultiPolygon where useful. |
| Future tracking | Preserve time-ordered position samples independently of any rendered line. |
| Integration | Keep domain models independent of UI and isolate replaceable services behind interfaces. |

## Proposed media architecture

If attachments are included, normally keep original photos, videos and audio in file storage. Store metadata and entity relationships in the database instead of media BLOBs. Future cloud object storage is optional. Keep voice recordings and generated transcripts separate. AI must never overwrite originals.

## Server options

No separate backend is planned for v0.1. Defer authentication, cloud sync and multi-device support. PostgreSQL with PostGIS may be evaluated for future geographic queries. Earlier candidates such as Node.js, Express, MongoDB, Redis and Docker are not required as backend infrastructure for v0.1.

## Historical alternatives

The earlier server proposal paired Node.js and Express with MongoDB for document storage and geospatial indexes. Redis was optional for caching or jobs and Docker was considered for local services. Jest, Supertest and React Native testing tools were candidates for automated testing. None is required. Introduce queues, caches or cloud infrastructure only when justified.

## Open technical decisions and risks

### Initial field workflow

- Compare map providers and rendering libraries for permitted downloads, offline storage limits, detail levels and size estimates. Test offline rendering and behavior outside coverage.
- Evaluate Expo workflow options (managed, prebuild or bare), development build configuration, testing infrastructure and device coverage.
- Validate Android and iOS location permissions, GPS accuracy and battery use on devices. Platform sequencing remains open.
- Choose the local persistence library, SQL schema, migration strategy, backup and recovery approach. Test interrupted writes and restart behavior before relying on the storage design.

### Conditional and future investigations

- Before committing to background tracking, prototype screen-off operation, platform permission limits, configurable sampling intervals, accuracy versus power use and recovery after interruption or reboot.
- For return guidance, check compass availability and poor GPS accuracy. For interchange, test GPX/KML compatibility and waypoint metadata preservation.
- Before introducing remote storage, evaluate hosting, authentication, media backup, sync protocol, conflict resolution and duplicate prevention.
