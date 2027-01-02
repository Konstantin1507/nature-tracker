# Nature Tracker — v0.1 field-test scope

Target March 31, 2027 for a first field test. This is a development target, not a release commitment. Android-first is accepted for the Android and iOS product.

## Confirmed v0.1 requirements

Initialize the app, show a map and current GPS position, download and view offline maps, create and view Places, and record and review Visits. Display saved Places and GPS position on offline maps. GPS and local capture must work beyond downloaded coverage. Preserve saved records locally across restarts. When connectivity returns, offer a user-confirmed download for missing map coverage around saved Places (D-023).

D-034 extends the baseline to creation, persistence and display of points, lines and polygons, including nested and overlapping polygons. Basic drawing is required; advanced editing is deferred. Exact UX and geometry validation remain open.

Offer brief, skippable onboarding, contextual first-use hints and basic offline help (D-038, D-043). Keep guidance localized, non-blocking, replayable and easy to disable. Advanced tutorials, video guidance and new Event or Observation workflows remain outside v0.1.

Aim for two or three taps for typical offline Place and Visit capture (D-039, D-046). Use sensible defaults, recent selections and activity context, avoid mandatory typing where practical and allow details later. Geometry drawing and permission flows may take more taps.

## Proposed field checks

These checks await review. They describe ways to evaluate the baseline without adding mandatory features.


1. Initialize and launch the app. Display a map and the current GPS location with permission and a fix.
2. Download a map area while online. Disconnect and verify that the downloaded map, current location and saved Places display. The detailed [download workflow](REQUIREMENTS.md#proposed-download-workflow) is proposed.
3. Create and view a Place offline without a Visit or Trip.
4. Record and review multiple Visits at that Place. Confirm that different activities can share it.
5. Restart offline and reopen the downloaded area, Places and Visits. Verify that saved data survives.
6. Leave downloaded coverage and verify that GPS and local capture still work without a base map.
7. Interrupt the app during a field session and reopen it offline. Check previously saved records for loss or corruption. Investigate interrupted writes separately from restoring unsaved work.
8. After saving a Place outside downloaded coverage, restore connectivity and verify that missing coverage can be offered without modifying the Place or downloading without confirmation.
9. On real devices, test location permission grants, denial and changes. Measure battery use during typical outdoor use and document platform differences. No battery threshold has been agreed.

10. Create a point, line and polygon offline; create nested and overlapping polygons, restart and verify that each remains independently accessible and correctly displayed.

## Reliability risks

Provider licensing, download limits and available storage can constrain offline maps. GPS accuracy, permission behavior and power consumption vary across devices. Prototype these risks early. If tracking is selected, assess background restrictions and unfinished recording recovery separately. Future synchronization introduces conflicts and duplicate risks.

## Awaiting product decisions

These are outside the current baseline pending clarification.

- Whether to include route recording, advanced controls, background tracking or GPS profiles.
- Parking and return guidance, weather integration, and media attachments, including photos and video.
- Whether an explicit outing workflow is needed, and how it relates to activity types.
- Timing of heatmaps, advanced spatial analytics, social or group features and sonar integrations.
- Minimum backup, export or recovery expectations.

## Confirmed deferrals

Observations, authentication, cloud synchronization and multi-device support are deferred beyond v0.1. No separate remote backend is planned.

## Proposed later work

- GPX/KML interchange, transcription and AI-assisted analysis.
- Route-corridor downloads, advanced line and polygon editing, historical weather, advanced search, recorded-track return and complex multimode routing.

Scheduling remains open. A full AI assistant, predictive fishing or mushroom recommendations and sophisticated GIS editing remain outside the initial release. See [Requirements](REQUIREMENTS.md) for future capabilities.

## Additional scope guardrails

D-025–D-032 describe future capabilities or technical directions, not automatic release commitments. Weather enrichment, file/media capture, interchange, activity metrics, adaptive motion tracking and full background recording remain scope decisions. Android is the initial test platform; iOS compatibility remains a product requirement. The durable-task mechanism should be implemented only to the extent needed by approved workflows.

## External service budget

No required paid third-party APIs or automatic billable overages in v0.1. Optional enrichment must degrade gracefully (D-033).

## Usability guardrails

Apply D-038–D-040 to the existing baseline: intuitive navigation, minimal required input, and no mandatory training. Review these qualities during field testing. Advanced temporal visualization, predictive analytics and AI are not added to v0.1. Exact UX and required fields remain open.

## Voice and AI scope clarification

D-041 and D-042 are accepted directions, not scope expansion. Basic offline voice recording remains an open v0.1 decision; transcription, structured extraction and AI processing remain deferred beyond v0.1.

## Product principles — D-043–D-049

Apply field usability, minimal capture and privacy principles to the confirmed baseline. Data recovery is an accepted product requirement; minimum v0.1 undo, deleted-record recovery, backup/restore and export scope still needs explicit definition. Existing restart persistence remains mandatory. Advanced analytics and AI remain deferred.
