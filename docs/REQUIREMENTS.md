# MVP Tracker — Requirements

**Status:** Initial requirements backlog; priorities are provisional  
**Last updated:** 2026-12-30

Priority labels:
- **MVP candidate:** Strong candidate for the first usable release.
- **Next:** Valuable follow-up after the first release.
- **Future:** Preserve the possibility in the design; implementation can wait.

## 1. Platforms and product goals

- [x] Android and iOS are target platforms.
- [x] Start as a personal tool, with a longer-term path to a multi-user product.
- [ ] Confirm whether a web interface is needed later.
- [ ] Define account, backup, and synchronization expectations.

## 2. Activities and independent records

- [ ] Create, view, edit, and delete an activity/trip. — MVP candidate
- [ ] Support activity categories such as mushroom foraging, fishing, hiking, and general observation. — MVP candidate
- [ ] Record start/end date and time and duration. — MVP candidate
- [ ] Create standalone points and observations without requiring an activity. — MVP candidate
- [ ] Link standalone records to an activity later, if desired. — Next
- [ ] Preserve visit history for a place. — MVP candidate

## 3. Geographic objects and maps

The app should be designed around geographic features rather than points only.

- [ ] Points (GeoJSON `Point`). — MVP candidate
- [ ] Lines (GeoJSON `LineString`). — Next / design for from the start
- [ ] Polygons (GeoJSON `Polygon`). — Next / design for from the start
- [ ] Consider multi-geometries where useful (`MultiPoint`, `MultiLineString`, `MultiPolygon`). — Future
- [ ] Store descriptive properties separately from geometry (feature-style model). — Architecture requirement
- [ ] Support map display and selection of saved objects. — MVP candidate
- [ ] Support spatial searches, such as nearby points and observations within an area. — Next

## 4. GPS track recording

- [ ] Optional recording of a user's own route. — MVP candidate
- [ ] Start, pause, resume, and stop recording. — MVP candidate
- [ ] Save timestamped GPS positions. — MVP candidate
- [ ] Add points/observations while a track is being recorded. — MVP candidate
- [ ] Offer configurable recording profiles, e.g. battery-saving and more accurate. — MVP candidate
- [ ] Continue recording with the screen off / in background, subject to OS permissions and platform limitations. — MVP candidate, technical risk
- [ ] Save locally while offline. — MVP candidate
- [ ] Recover an unfinished recording after an app interruption or device restart where technically feasible. — Next / technical investigation
- [ ] Edit a saved track manually. — Next
- [ ] Show distance and elapsed time. — MVP candidate
- [ ] Consider elevation and other track statistics. — Next

## 5. Parking, access, and return navigation

- [ ] Save a vehicle/parking location independently of the active track. — MVP candidate
- [ ] Show distance and direction back to the saved vehicle point. — MVP candidate
- [ ] Work without internet using device location and compass where available. — MVP candidate, subject to device sensors
- [ ] Warn when GPS accuracy is poor. — MVP candidate
- [ ] Save access points and destination points separately. — Next
- [ ] Support a journey from vehicle point to access point to destination. — Next
- [ ] Allow different access/transport modes to be represented (walking, car, bicycle, boat, snowmobile, etc.). — Future; design consideration only
- [ ] Support return along a recorded track. — Next

## 6. Weather

- [ ] Attach weather conditions to a visit or observation. — MVP candidate
- [ ] Capture temperature, pressure, humidity, wind, and precipitation when available. — MVP candidate
- [ ] Provide historical weather for a configurable period before a visit (initial idea: 7–10 days). — Next
- [ ] Preserve the source and timestamp of weather data. — Architecture requirement
- [ ] Handle missing connectivity and unavailable weather data gracefully. — MVP candidate

## 7. Journal and media

- [ ] Text description/notes. — MVP candidate
- [ ] Attach photos. — MVP candidate
- [ ] Attach videos. — Next
- [ ] Attach audio recordings / voice notes. — Next
- [ ] Keep original audio when transcription is generated. — Architecture requirement
- [ ] Link media to an activity, place, track, or observation. — MVP candidate

## 8. Voice and AI

- [ ] Speech-to-text transcription. — Next
- [ ] Extract keywords and useful fields from a transcript. — Future
- [ ] Categorize observations (e.g. mushroom, fishing, weather, terrain). — Future
- [ ] Search voice transcripts by keyword. — Next
- [ ] Semantic search and AI-assisted comparisons. — Future
- [ ] Clearly distinguish user-provided facts from AI-inferred or generated information. — Architecture requirement

## 9. Import and export

- [ ] Import GPX tracks and waypoints. — Next
- [ ] Export tracks and waypoints to GPX. — Next
- [ ] Consider KML import/export. — Next
- [ ] Preserve timestamps and waypoint metadata where the format supports them. — Requirement for import/export design
- [ ] Consider GeoJSON export for geographic features. — Future

## 10. Search and history

- [ ] Browse records by date and activity type. — MVP candidate
- [ ] Search by keywords. — Next
- [ ] Filter by location, category, and date range. — Next
- [ ] View previous visits and observations for a place. — MVP candidate
- [ ] Compare observations and weather across visits. — Future

## 11. Offline, synchronization, and reliability

- [ ] Core data capture works offline. — MVP candidate
- [ ] Persist new records locally before attempting network sync. — MVP candidate
- [ ] Synchronize when connectivity returns. — MVP candidate, detailed conflict rules TBD
- [ ] Define backup and restore strategy. — Required before public release
- [ ] Define conflict resolution for edits made on multiple devices. — Required before multi-user/multi-device rollout
- [ ] Minimize battery usage and unnecessary background work. — MVP candidate

## 12. Security and privacy

- [ ] Protect user data and credentials.
- [ ] Make location sharing explicit and user-controlled.
- [ ] Do not share precise location by default.
- [ ] Define data deletion and account deletion behavior before public release.
- [ ] Review platform permissions and explain why location/background access is needed.

## 13. Open questions

1. Is a web dashboard required, or are Android and iOS sufficient initially?
2. Should the first release include accounts and cloud synchronization, or begin with local-only storage?
3. Which map provider and offline-map strategy should be evaluated?
4. What level of background GPS accuracy and recording interval is appropriate?
5. Should video be included in the first release or deferred?
6. What are the first supported mushroom/fishing observation fields?
7. What backup/export behavior is essential for the first release?
8. Should the app support multiple users from the first backend release, even if initially used by one person?
