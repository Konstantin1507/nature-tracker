# Nature Tracker — Requirements

[MVP scope](MVP_SCOPE.md) distinguishes the v0.1 baseline, pending product decisions and deferred work. The following describes intended behavior, including longer-term requirements.

## Confirmed v0.1 requirements

### Core records and reliability

- Initialize one application for all outdoor activities. Share geographic records and persistence across fishing, foraging, hiking and exploration.
- Create and view independent Places offline, including unvisited locations. Allow future source attribution.
- Record actual Visits and view visit history by Place. Allow zero or more Visits per Place and different activity types across Visits.
- Save locally without accounts or a remote backend. Preserve saved records after restart. Keep future data migration and synchronization possible.
- Minimize GPS battery consumption. Explain location permissions, protect user data and keep precise location sharing off by default and under user control.

### Maps and location

Offline area downloading and offline viewing are required. Show current GPS position and saved Places on downloaded maps. GPS and local data collection must work outside downloaded coverage.

Keep provider integration replaceable. Separate user geography from licensed map data and respect provider download and storage restrictions.

## Pending product decisions

### Proposed download workflow

The details below await approval. Offline downloading and viewing are confirmed.

1. Display an online map and select an area.
2. Choose available detail levels and show estimated size where supported.
3. Store permitted map data locally using the provider's supported offline mechanism.
4. Reopen the area without internet access and display current position and saved Places.

### Scope questions

- Which platforms will participate in the first field test? What backup, export and recovery behavior is essential beyond preserving saved records after restart?
- Does v0.1 need an explicit Trip workflow? How should Trips relate to activity types? Which fishing and foraging fields should come first?
- Should route recording, advanced controls, background GPS, recording profiles or parking guidance be included? What accuracy and sampling intervals are practical?
- Should current weather or media attachments be included? Decide separately for photos, video and audio, and identify supported record types.
- When should GPX/KML, voice recording, transcription, AI, heatmaps, advanced spatial analytics, social or group features and sonar integrations be considered?
- Is a web dashboard needed later? Should a future server support multiple users from the outset?

## Future requirements

These descriptions preserve product goals and options outside the approved baseline. They do not settle the questions above or commit features to a release.

### Journal and history

- Keep Places independent of Trips. Allow attribution to a person, external source or personal hypothesis. Support standalone Observations and later linking of independent records to an outing.
- Create, view, edit and delete Trips spanning multiple Places and Visits. Record start and end dates and times, duration and activity type. Allow new categories and specialized forms without splitting the application.
- Support dated, geolocated notes and descriptions. Browse by date and activity type, review a Place's Visits and Observations, and compare observations and weather across visits.
- Search by keyword and filter by location, category and date range. Select saved objects on a map, find nearby points and search for Observations within an area.

### Maps, tracks and return journeys

- Support lines and polygons alongside points, with drawing and editing tools. Consider multi-geometries. Allow provider and base-map switching, optional satellite, terrain and other supported layers, and map downloads along route corridors.
- Start, pause, resume and stop optional offline recording. Store timestamped positions locally, add waypoints and Observations during recording, and display distance and elapsed time.
- Offer configurable energy-saving and accurate profiles subject to validation. Investigate screen-off recording within OS permission limits and recovery of unfinished tracks after interruptions or device restarts. Consider manual track editing, elevation and other statistics.
- Save a vehicle point independently of a track. Show offline distance and direction using location and a compass where available. Warn about poor GPS accuracy.
- Record how the user traveled from vehicle to access point to destination. Consider walking, bicycle, car, boat and snowmobile legs. Allow return toward an access point or vehicle and later along a recorded track.

### Weather, media and analysis

- Attach current conditions to a Visit or Observation. Capture temperature, pressure, humidity, wind and precipitation when available. Preserve source and timestamp. Missing weather or connectivity must never block local capture.
- Support a configurable historical weather window before a visit. The initial suggestion is 7–10 days.
- Link original photos, video and audio to Trips, Places, Tracks or Observations as appropriate. Keep recordings separate from searchable transcripts. See [media storage proposals](TECH_STACK.md#proposed-media-architecture).
- Search transcripts by keyword, extract keywords and structured fields, and consider classifying observations by subject such as mushrooms, fishing, weather or terrain. Support semantic search and AI-assisted comparisons. Keep generated metadata distinguishable from user facts and never overwrite originals.

### Exchange, continuity and privacy

- Import and export GPX tracks and waypoints. Consider KML interchange and GeoJSON feature export. Preserve timestamps and waypoint metadata where supported.
- If sync is introduced, persist locally first and synchronize automatically when connectivity returns. Define conflict handling and duplicate prevention before multi-device rollout.
- Protect credentials when accounts are introduced. Keep sharing explicit and user-controlled. Explain background location permissions if tracking is added.
- Define backup, restore and data deletion behavior before public release, including account deletion if applicable.
