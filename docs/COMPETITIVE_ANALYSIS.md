# Nature Tracker — Competitive analysis

**Research date: 2 January 2027** · 33 products · Desk research · All recommendations are proposals.

## 1. Executive summary

**Test whether people can return to the right Place faster than they can create a duplicate.** A pin is easy to save. Two seasons later, a user may need to distinguish the pond, a stretch of shoreline and a mushroom patch inside a larger forest. The strongest near-term test is whether they can choose the intended record offline and add a Visit without losing the context of earlier visits.

Three findings narrow the opportunity:

- **Places with histories already exist.** MyMapLog markets wanted destinations and per-place logs [S32](#s32). Field Maps explicitly distinguishes historical inspections from current status [S20](#s20). QField can model repeated child records [S18](#s18).
- **Seasonal recall and personal forecasts already exist.** Mushroom Spots links remembered finds to seasonal reminders [S14](#s14). Psarologio compares forecast conditions with personal history [S11](#s11). Neither listing establishes predictive lift.
- **The promising combination is a private outdoor journal with independently selectable shapes and repeat visits across activities.** Later, it could answer “What changed here since my last spring visit?” using evidence the user retains. No reviewed source demonstrated this entire workflow with offline overlap selection, dated boundary revisions and a portable history. That is an evidence gap, not a uniqueness claim.

Prioritize reliable capture and retrieval under the [approved field scope](MVP_SCOPE.md). Defer investment in forecasts, automation and historical playback until field use shows what people actually record and revisit.

## 2. Research methodology

Reviewed the [project overview](PROJECT_OVERVIEW.md), [requirements](REQUIREMENTS.md), [decision log](DECISIONS.md), [status](DEVELOPMENT_STATUS.md), [roadmap](ROADMAP.md), [stack](TECH_STACK.md), [README](../README.md) and [agent instructions](../AGENTS.md). Current decisions take precedence over older review snapshots.

The sample includes the 19 requested products and 14 additional comparisons. Searches targeted offline recording, unsuccessful outings, linked records, time-enabled maps, repeat photography, personal prediction, privacy, export, pricing and complaints. The sample spans international products and regional examples including Greek/English fishing tools, Central European foraging content and North American hunting maps. Selection favors documented workflows, not market share.

**How to read the evidence.** S01–S33 link each profile and matrix row to its source group in section 13. Support instructions and API references document available operations. Product copy and store descriptions are vendor claims, especially about speed, privacy and prediction. Store reviews and forum comments are individual reports. Watch points, comparative judgments, design proposals and estimates are analyst interpretations. Some evidence came from indexed excerpts. No account creation, installs, payments, runtime tests or legal audits were performed.

Each product was screened for entry flow, offline limits, positioning and power, geometry, relationships, fields and media, analytics, environmental context, change history, predictions, exchange, privacy, tiers and user friction. Evidence depth differs. **Any omitted capability is unverified**, including onboarding quality, notification behavior, exact media support, backup completeness and battery control. No empty cell or omitted platform means unsupported.

## 3. Competitor profiles

### Offline maps and field navigation

**OsmAnd** [S01](#s01) — Hikers and drivers download regions, select a map style and save favorites. Recording intervals allow a power versus detail trade-off. *Watch for:* Complex setup and battery concern [R1].

**Locus Map** [S02](#s02) — Outdoor planners organize points and record by activity profile. Check recording settings before leaving. iOS Lite has separate capabilities. *Watch for:* Feature parity and plan comprehension [R2].

**Gaia GPS** [S03](#s03) — Backpackers tap a map for coordinates, weather and a waypoint, then record tracks with photos. Platform-specific battery guides. *Watch for:* Large libraries and map recovery [R3].

**onX Hunt** [S04](#s04) — Hunters scout parcels before visiting, mark stands and trail cameras, measure areas and log distance. Wind and forecasts help plan returns. *Watch for:* Land boundaries and private journal visibility are different issues.

**Avenza Maps** [S05](#s05) — Field users position a crosshair and add a placemark, photo and description. Layers organize drawings and tracks. *Watch for:* Map imports require preparation.

### Fishing and trip journals

**Fishbrain** [S06](#s06) — Anglers browse catch locations, enter a catch photo and set location visibility. Pro promotes species bite windows and forecasts. *Watch for:* Discoverability of privacy controls [R4].

**Fishing Points** [S07](#s07) — Anglers save spots and catches and reopen catch-time weather, tide and solunar conditions. Forecast horizon varies by tier. *Watch for:* Preloading is risky to assume [R5].

**FishAngler** [S08](#s08) — Social anglers attach many catch attributes, photos and automatic weather. VIP promotes private waypoints and searching other catches. *Watch for:* Many optional fields compete with speed.

**ANGLR** [S09](#s09) — Start a fishing trip and log actions, optionally with connected buttons. Review personal trips with weather context. Listing promotes past-data forecasts. *Watch for:* Check current service and accessory support before benchmarking.

**Anglers’ Log** [S10](#s10) — No-login personal log for anglers. Manage locations, species, catches and bait. A trip with no catches can appear as skunked. Weather, time and bait statistics. *Watch for:* A blank trip might also be unfinished.

**Psarologio** [S11](#s11) — Anglers log trips with numbered points. Hourly sea and weather context feeds a seven-day similarity view filtered by spot and species. Vendor mentions eight trips minimum. *Watch for:* Similarity has no demonstrated predictive accuracy here.

### Fungi, wildlife and botany

**Mushroom Observer** [S12](#s12) — Mycology records searchable through an API by observer, date and geographic bounds. API filtering is a research path, mobile entry UX unverified. *Watch for:* Bounds searches do not prove editable polygons.

**Shroomify** [S13](#s13) — Foragers identify fungi through a field guide without signal. Recognition and lookup take precedence over a longitudinal location workflow in these listings. *Watch for:* Offline guide does not establish offline logging.

**Mushroom Spots: Foraging Map** [S14](#s14) — One-tap GPS saves a find with accuracy, photos, notes and abundance. Offline compass, harvest totals, seasonal reminders and a two-week weather score target return visits. *Watch for:* Central European species focus. Alert quality untested.

**iNaturalist** [S15](#s15) — Naturalists record photos or sounds and seek identification. Community observation pages make sharing central. Users discuss delaying publication. *Watch for:* Obscuring coordinates does not privatize the record [R6].

**eBird** [S16](#s16) — Birders start a checklist at a hotspot or personal location. GPS records effort and duration. Completeness matters when interpreting missing species. *Watch for:* A complete checklist is not proof of absence.

**Pl@ntNet** [S17](#s17) — Plant identification begins with images. An account and advance model download unlock mobile offline identification and optional flora thumbnails. *Watch for:* Model access and map availability are separate.

### Field GIS and structured surveys

**QField** [S18](#s18) — Surveyors load a QGIS project or create field notes. Active layer controls geometry and attributes. Parent and child records allow repeated surveys. Attachments and tracking available. *Watch for:* Schema design moves complexity to setup.

**SW Maps** [S19](#s19) — Survey crews define layers, custom attributes and photos, record tracks and connect GNSS receivers. Measure distance or draw shapes. *Watch for:* Export formats differ in media support.

**ArcGIS Field Maps** [S20](#s20) — Organizations configure assets, forms, attachments and related inspections. Choose history versus latest status. Offline collection, geofence alerts and battery optimization controls. *Watch for:* Requires an authoring workflow and track-sharing policy.

**Epicollect5** [S21](#s21) — Researchers design web forms and download a project. Capture locations, photos, video and audio. Child forms or branches support repeats. *Watch for:* Branch nesting limited. Hosted data control needs review.

### Sport and outdoor exploration

**Strava** [S22](#s22) — Athletes start GPS recording and later filter personal heatmaps by date, with media on web. Separate community heatmaps. Android power guidance. *Watch for:* Rare journeys can be hard to see [R7].

**Komoot** [S23](#s23) — Walkers and cyclists plan routes or start recording spontaneously. Review completed activities. Select a region before offline navigation. *Watch for:* Region boundaries complicate spontaneous trips.

**Garmin Connect** [S24](#s24) — Device owners sync workouts, analyze fitness and design courses. Popularity heatmap informs planning. Connect+ markets personalized insights. *Watch for:* Device recording and phone capability differ.

### Diving and marine activities

**Subsurface** [S25](#s25) — Divers import dive-computer records or previous logs. Review dives and GPS dive sites on mobile or desktop. Site export supports spatial reuse. *Watch for:* Surface site coordinates do not trace underwater movements.

**Navionics Boating** [S26](#s26) — Boaters prepare charts, routes and markers. Downloaded charts retain tides and currents. Other weather needs internet. Transfer data to supported plotters. *Watch for:* Connectivity concerns offshore [R8].

### Environmental change, mapping and personal archives

**Forest Watcher** [S27](#s27) — Forest monitors prepare areas and fire or forest-loss alerts. Navigate to an alert, group nearby alerts and submit field reports. Desktop teams can configure templates. *Watch for:* A satellite signal warrants investigation before interpretation.

**Google Earth** [S28](#s28) — Explore changes in imagery by date and draw project features for context. Historical controls and coverage depend on surface and place. *Watch for:* Imagery dates differ from observation dates.

**ArcGIS Pro** [S29](#s29) — GIS analysts enable archiving and configure time-enabled layers to inspect changes. A time slider filters a defined interval. *Watch for:* History starts when enabled. A time slider alone retains nothing.

**Day One** [S30](#s30) — Diarists map entries and revisit anniversaries with On This Day. Web feature parity varies. Plans include encrypted journaling and print options. *Watch for:* Location proximity may conflate two nearby memories.

**re.photos** [S31](#s31) — History enthusiasts return to a camera viewpoint and slide between aligned historic and modern photographs including coastlines. *Watch for:* A compelling pair cannot measure a boundary by itself.

**MyMapLog** [S32](#s32) — Personal journal users save prospective destinations, organize custom pin groups and append notes and visit logs to the same place. List and map support recall. *Watch for:* Closest direct challenge to the Place and Visit claim.

**Whereday** [S33](#s33) — Travelers open a daily timeline of stops and routes. Select a date range and inspect paths without a street map. *Watch for:* Passive location history can exceed what a user intended to retain.

## 4. Feature comparison matrix

Platforms: **A** Android, **I** iOS, **W** web workflow including companion or administration, **D** desktop. Platform presence does not imply parity. **P** point or geotag, **L** line or planned route, **A** area, **T** recorded path. These describe representations, not necessarily editable objects. A site history may be derived by filtering. “Configured” requires setup. “Saved” means a reusable location or feature is evident, with no verified Visit relationship. **?** means unresolved. The control column reports specific mechanisms, not legal ownership.

| Product | Platforms | Offline evidence | Geography | History | Control or exchange | Access or limit |
|---|---|---|---|---|---|---|
| OsmAnd [S01](#s01) | AI | maps + log | P T | saved | profiles, favorites and tracks via OSF, optional cloud | free limits / paid |
| Locus Map [S02](#s02) | AIW | LoMaps | P T | saved | GPX, web library, private group tracking | Free / Silver / Gold |
| Gaia GPS [S03](#s03) | AIW | paid maps | P T | saved | GPX, KML, GeoJSON export | free recording / paid downloads |
| onX Hunt [S04](#s04) | AIW | paid maps | P L A T | saved | markup exchange and shared folders | regional Premium / wider coverage |
| Avenza Maps [S05](#s05) | AI | local maps | P L A T | saved | export features for external backup | Plus up to 20 custom maps, Pro separate |
| Fishbrain [S06](#s06) | AIW | ? | P | saved | feed and location controls differ | free / Pro |
| Fishing Points [S07](#s07) | AI | partial, maps and forecasts need network | P | saved | GPX, KMZ or coordinates | free / Premium |
| FishAngler [S08](#s08) | AI | cached map tools | P | saved | private waypoint option | free / VIP |
| ANGLR [S09](#s09) | AIW | ? | P | session | vendor claims private spots, hardware links | free app per FAQ, optional gear |
| Anglers’ Log [S10](#s10) | AI | local data, map ? | P | session | local, Drive backup and CSV offered | purchases, limits ? |
| Psarologio [S11](#s11) | A | offline log | P | site history | account sync, local photos | free per listing |
| Mushroom Observer [S12](#s12) | W | ? | bounds query | records | API read access | ? |
| Shroomify [S13](#s13) | AI | guide | ? | ? | ? | UK iOS £6.99 plus purchases |
| Mushroom Spots: Foraging Map [S14](#s14) | I | compass | P | site history | private iCloud and Face ID claimed | free / purchases |
| iNaturalist [S15](#s15) | AIW | drafts reported | P | records | public posts, location controls, CSV | ? |
| eBird [S16](#s16) | AIW | checklists | P T | site history | science sharing and personal download | free |
| Pl@ntNet [S17](#s17) | AIW | model | P | records | account data access and sharing rules | ? |
| QField [S18](#s18) | AIW | project | P L A T | configured | project files, optional QFieldCloud | open source / paid cloud tiers |
| SW Maps [S19](#s19) | AI | tile cache | P L A T | saved | GeoPackage, GeoJSON, KMZ and spreadsheets | free |
| ArcGIS Field Maps [S20](#s20) | AIW | prepared maps | P L A T | configured | organization layers, location sharing | account required for editing, price ? |
| Epicollect5 [S21](#s21) | AIW | forms | P | configured | private or public project, CSV/JSON | free hosted |
| Strava [S22](#s22) | AIW | log, paid routes | T | session | route downloads, visibility needs review | free / subscription |
| Komoot [S23](#s23) | AIW | unlocked regions | L T | session | GPX exchange, privacy zones | one free region / maps / Premium |
| Garmin Connect [S24](#s24) | AIW | device dependent | L T | session | device sync, activity and course export, privacy settings | optional Connect+ |
| Subsurface [S25](#s25) | AI+D | desktop files | P | site history | dive imports, site KML | free open source |
| Navionics Boating [S26](#s26) | AI | prepared charts | P L T | saved | plotter exchange | subscription gates features |
| Forest Watcher [S27](#s27) | AIW | areas and reports | P A | area reports | team workflow | free iPhone listing |
| Google Earth [S28](#s28) | AIW | ? | P L A | imagery | KML and project sharing | ? |
| ArcGIS Pro [S29](#s29) | D | ? | layer geometry | configured history | geodatabase archive | licensed desktop |
| Day One [S30](#s30) | AIW | ? | P | dated entries | export and encryption options | Basic $0, Silver $49.99/year |
| re.photos [S31](#s31) | I | ? | P | paired views | community archive | free iPhone listing |
| MyMapLog [S32](#s32) | A | ? | P | site history | ? | ? |
| Whereday [S33](#s33) | A | log without basemap | P T | timeline | phone-local per listing | in-app purchases |

## 5. UX patterns and lessons

| Moment | Evidence | Proposed field test |
|---|---|---|
| First launch | Avenza uses a crosshair. QField exposes an active layer. [S05](#s05) [S18](#s18) | Skip help, save a point without text, replay a localized hint offline. Count taps separately from permission prompts. |
| Return to a crowded site | MyMapLog groups pins. QField provides a feature list. [S32](#s32) [S18](#s18) | Tap inside two overlapping patches within a larger forest. Offer named candidates with shape cues and highlight the selected geometry before saving. Count wrong links. |
| No downloaded map | Whereday can show paths without streets. Fishing Points distinguishes online services. [S33](#s33) [S07](#s07) | Disable data outside coverage. Verify GPS and capture, restart, reconnect and decline the download offer. Confirm records remain usable. |
| Cold hands and little time | Mushroom Spots markets a one-tap find. ANGLR offers hardware actions. [S14](#s14) [S09](#s09) | Time a normal Visit from an already selected Place. Target two or three taps per D-039. Do not apply this limit to polygon drawing. |
| Long day outdoors | OsmAnd exposes intervals, Locus profiles and Strava power guidance. [S01](#s01) [S02](#s02) [S22](#s22) | Compare screen-on map use and screen-off idle on the same device, trip length and coverage. Record battery change per hour, fix latency and missing fixes. Test route recording only if approved. |

A useful onboarding question is whether a first-time user can explain the difference between saving a location and recording a visit after skipping the tutorial. Avoid teaching that distinction through a mandatory form.

## 6. User complaints and unmet needs

These are examples of friction, not estimates of frequency. Reports may describe earlier releases. The recurring themes across products are confidence offline, discoverability of controls and retrieval from growing archives.

| Report | Signal | Implication to test |
|---|---|---|
| R1 [OsmAnd community](#s01) | A hiker worried about battery life on a long outing and mentioned an aging phone. | Separate hardware condition from GPS settings in tests. |
| R2 [Locus Play review](#s02) | A reviewer questioned subscription changes and clarity of download warnings. | Explain plan and storage limits before a download. |
| R3 [Gaia Apple reviews](#s03) | Separate reports describe difficulty managing tracks and having to download a large map collection again. | Test large archives and interrupted map refresh independently. |
| R4 [Fishbrain Play review and help](#s06) | A personal journal user perceived a social-first product and could not find desired privacy controls. Help documents location controls. | Show exactly who can see the record and coordinates separately. |
| R5 [Fishing Points Apple review](#s07) | A reviewer reported missing wave data. The developer responded that service had resumed. | Make stale or unavailable enrichment visible and non-blocking. |
| R6 [iNaturalist Apple review and forum](#s15) | One reviewer struggled with upload and search after a redesign. A forum participant wanted to identify privately before sharing. | Keep capture and publication separate. |
| R7 [Strava discussion](#s22) | A runner reported weaker visibility of rarely traveled routes. Other participants described different settings. | Test whether a single memorable outing survives aggregation. |
| R8 [Navionics Apple review](#s26) | A boater reported unexpected connectivity demands despite relying on charts offshore. | Test a cold start in airplane mode, not just an already open map. |

## 7. Spatial, temporal and historical comparison

| Question | Closest evidence | What remains unproven |
|---|---|---|
| Can I save a place before going? | MyMapLog explicitly distinguishes intended and visited places. onX supports scouting waypoints. [S32](#s32) [S04](#s04) | Independent line and area histories in a consumer journal. |
| Can the same place support many uses? | Field Maps inspections and QField relations can represent repeated records. Locus profiles adapt to activities. [S20](#s20) [S18](#s18) [S02](#s02) | One field-ready identity spanning hiking, fungi and fishing without GIS configuration. |
| Can a failed outing inform later decisions? | Anglers’ Log developer describes a catchless trip. eBird records effort and checklist completeness. [S10](#s10) [S16](#s16) | Whether the user looked for a particular species and found none, stopped early or omitted data. |
| How do seasons compare? | Mushroom Spots offers anniversary alerts. Strava filters heatmaps by dates. Day One resurfaces entries. [S14](#s14) [S22](#s22) [S30](#s30) | Comparable activity, effort and environmental context across seasons. |
| Can I replay old boundaries? | ArcGIS Pro archives changes and filters time-enabled layers. Google Earth shows dated imagery. Whereday shows travel history. [S29](#s29) [S28](#s28) [S33](#s33) | An old satellite image or path does not recover a user's prior polygon. No verified automatic preservation across these mobile journals. |
| Can the app explain or predict a good day? | Fishing Points displays catch-time conditions. Anglers’ Log analyzes weather. Psarologio compares future conditions against personal trips. Fishbrain markets species peaks. [S07](#s07) [S10](#s10) [S11](#s11) [S06](#s06) | Forecast calibration, bias from missing unsuccessful trips and improvement over a seasonal baseline. |

### What changed in the landscape?

Consider a pond inside woodland, crossed by a trail and partly overlapping a fishing area. In year one the user draws the pond and logs fishing. In year two they hike the same site and see a smaller water surface. A later correction to a misplaced vertex is different from a genuine shoreline change. Keeping only the latest polygon would make the original Visit appear to have happened outside the pond.

- **Deforestation and vegetation growth.** Forest Watcher connects alerts to ground reports [S27](#s27). Compare dated observations at similar seasons before attributing change. A fire alert or leaf-off image alone cannot establish permanent loss.
- **Shorelines and sedimentation.** Pair a repeated camera angle [S31](#s31) with a dated waterline and record water level or tide when available. A receding edge could reflect drought, tide or different image resolution. Sediment accumulation requires independent evidence such as comparable depth measurements.
- **Historical map.** A proposed future comparison would let a user choose two dates, inspect original outlines and view the evidence associated with each. Distinguish when a change was observed from when it was entered. Label uncertain dates. Avoid interpolating unsupported changes between visits.

### Why preserve memories?

A Day One reviewer specifically valued rereading notes from prior years [S30](#s30). re.photos makes returning to a viewpoint an activity in itself [S31](#s31). These are signals for a plausible need, not evidence of willingness to pay. Someone might want the last photograph of a family fishing bank before clearing, even if it never produced a catch. Test whether people prefer returning to an anniversary, a named Place or a before-and-after view. Ask whether sensitive memories should be excluded from reminders and how they would recover the archive after losing a phone.

## 8. Monetization analysis

| Model | Public evidence on research date | Product implication |
|---|---|---|
| Charge for maps or coverage | Gaia reserves offline downloads for paid membership [S03](#s03). Komoot offers a free region [S23](#s23). Avenza Plus permits up to 20 custom map imports [S05](#s05). | Separate map licensing from continued access to user geography. |
| Upgrade for insights | Fishbrain Pro offers bite windows [S06](#s06). Garmin Connect+ adds insights [S24](#s24). Psarologio advertises free personal comparisons [S11](#s11). | Personal forecasts alone offer weak grounds for assuming paid demand. |
| Paid guide or journal | UK Shroomify listing displayed £6.99 plus purchases [S13](#s13). Day One showed Basic at $0 and Silver at $49.99 annually [S30](#s30). | An up-front guide and an ongoing archive serve different needs. Test retention before pricing. |
| Free local tools or funded services | SW Maps and Subsurface are free [S19](#s19) [S25](#s25). QField offers paid cloud capacity [S18](#s18). Epicollect5 offers hosted forms for free [S21](#s21). | Free software, funded hosting and free commercial map rights are separate questions. |

Price examples reflect specific pages and storefronts. Taxes, currencies, promotions and regional terms may differ. No price or business model is proposed for approval. Under D-033, check attribution, caching, redistribution, quotas and hard spending limits before any provider trial. Loss of quota must leave local capture intact.

## 9. Potential competitive advantages

| Hypothesis | Assessment | What could disprove it |
|---|---|---|
| A Place exists before the first Visit | Established pattern [S32](#s32) | Already demonstrated as a marketed capability. |
| One tap, seasonal reminders or personal weather matching | Available in specialist tools [S14](#s14) [S11](#s11) | Compare return workflows rather than counting features. |
| Repeat history on independently overlapping shapes with minimal setup | Plausibly underserved consumer workflow. GIS tools are credible substitutes [S18](#s18) [S20](#s20). | A novice completes the same task offline in a competitor with comparable setup, time and errors. |
| Private, portable history linking changing boundaries, memories and effort across activities | Unverified combination. Several individual pieces exist [S10](#s10) [S29](#s29) [S30](#s30) [S31](#s31). | Existing tool restores these relationships on another device, or users prefer simple photos and pins. |

**No exclusive market gap was established.** The most consequential unresolved issue is demand. A specialist who fishes only one lake may prefer a deep fishing log. A land manager may already have GIS infrastructure. The intended early user is someone revisiting the same landscape for different reasons who wants durable personal records without maintaining a GIS project.

## 10. Product opportunities and recommendations

All rows are proposals. “Now” refers to evaluating UX within approved v0.1 work. “Later” and “Research” carry no release commitment. Complexity is relative engineering effort: low for localized UI choices, medium for coordinated screens or storage behavior, high for durable history, integrations or statistical validation.

| Class | Proposed action and user value | Evidence | Complexity and architectural implication | Priority |
|---|---|---|---|---|
| ADOPT | Keep a quick save and allow detail later. Reduce missed records outdoors. | [S14](#s14) [S32](#s32) | Low. Default recent context, keep optional inputs skippable and help replayable. | Now, D-038/039 |
| ADOPT | Make map readiness visible and maintain capture outside coverage. Reduce uncertainty before departure. | [S03](#s03) [S07](#s07) [S33](#s33) | Medium. Separate cache state from saved records and ask before download. | Now, D-023 |
| COMBINE | Pair a personal Place history with a choice among overlapping features. Reduce duplicate Places and mislinked Visits. | [S32](#s32) [S18](#s18) [S20](#s20) | Medium. Resolve map hits to independent local identities and preview the selected shape. | Now, D-034 UX trial |
| IMPROVE | Distinguish no result, unknown result and no attempt. Make return decisions more credible. | [S10](#s10) [S16](#s16) | Medium. Optional effort and outcome semantics need owner review. Never infer failure from a blank log. | Later |
| COMBINE | Revisit a seasonal memory beside its original conditions. Preserve emotional and ecological context. | [S14](#s14) [S30](#s30) [S07](#s07) | High. Media lifecycle, timestamps, enrichment provenance and reminder consent. | Later |
| IMPROVE | Test restoration of the complete journal, including relationships. Protect years of work. | [S05](#s05) [S10](#s10) [S25](#s25) | High. Validate an export and restore round trip separately from GIS interchange. | Research before promising backup |
| INNOVATE | Compare two dated outlines with evidence and corrections. Keep past Visits intelligible after landscape change. | [S27](#s27) [S29](#s29) [S31](#s31) | High. Explore revision semantics and temporal queries without freezing a schema. | Research after repeat use |
| INNOVATE | Show comparable past outings and missing evidence before suggesting a return date. Avoid false certainty. | [S11](#s11) [S06](#s06) | High. Evaluate effort, local similarity, uncertainty and out-of-sample performance. | Research only |
| AVOID | Avoid mandatory social posting, location exposure or paid dependencies on the save path. Protect sensitive spots. | [S06](#s06) [S15](#s15) [S26](#s26) | Low for current local flow. Future sharing needs explicit field and coordinate selection. | Now as guardrail |
| AVOID | Avoid always-on tracking as the price of recording a Visit. Protect battery and privacy. | [S01](#s01) [S22](#s22) [S33](#s33) | Low for manual capture. Background recovery and adaptive sampling would be high effort. | Now as guardrail |

## 11. Architectural implications

The [decision log](DECISIONS.md) remains authoritative. No library, schema, provider or service is selected here.

- **Durable history.** SQLite owns saved records. Redux represents operational state such as current selection. A style change, tile eviction or loss of provider access must not alter user coordinates. Preserve independent shapes even when one contains another. A spatial intersection alone cannot decide which Place a Visit belongs to.
- **Coverage and consent.** D-023 requires a user-confirmed offer after reconnecting. D-034 includes basic drawing for all three geometries. How to determine missing coverage for large areas remains open. Do not assume centroid coverage means every edge is available. Keep MapLibre and OpenFreeMap at proposal status.
- **Future history.** Prototype a distinction between a corrected drawing and observed landscape change on paper first. Compare referencing an earlier revision with preserving a historical snapshot. References can reduce duplication but complicate deletion. Snapshots simplify replay but can diverge. Neither approach is approved.
- **Weather and analytics.** D-026 concerns original event time and location, with provider, resolution, modeled versus measured status and retrieval time retained. Failed enrichment should leave the original untouched. For future comparisons, report trips and effort alongside catches. Compare similar months and locations, hold out later seasons and benchmark against a simple seasonal average. A catch-only dataset cannot estimate success per outing.
- **Portability and sensitive data.** Test whether an archive retains IDs, relationships, original media and timestamps. Separately test selective exchange for hidden coordinates, photo metadata and traces leading to sensitive sites. A GPX export alone would not demonstrate journal recovery. Cloud and sync remain deferred under D-036.
- **Tracking and voice.** A GPS fix for a Place does not require continuous tracking. D-028/029 remain proposals. Future motion experiments should include drifting boats and stationary fishing. Under D-039 any later voice workflow must preserve original audio and capture context and require review before inferred facts are committed. No voice processing in v0.1.

## 12. Open questions and research limitations

1. Which is the first retrieval task users struggle with: finding a saved prospect, choosing an overlapping shape or recalling a past Visit? Run the same scripted task in MyMapLog, QField and a paper Nature Tracker flow.
2. Does a user want a changed shoreline to remain the same Place? Ask them to classify a correction, a temporary flood and permanent loss before designing revisions.
3. What constitutes an unsuccessful visit across activities? Ask for examples where an empty record was intentional. Never require an answer during quick capture.
4. Which records must survive phone loss? What should be redacted on export? Backup scope and media inclusion require approval.
5. Can the candidate maps meet offline licensing, battery and cost requirements on Android and later iOS? Test real devices and verify terms separately.

**Suggested comparison protocol.** Use synthetic locations. Save an unvisited pond, a shoreline line and two intersecting patches. Disable the network, log two different activities at one Place, reopen after restart and select each overlapping shape. Record setup minutes, taps, failed saves, wrong links, recovery and exposure defaults. In a separate future-scope exercise, compare two years, export and restore on a clean device. Mark untestable tasks separately from failures.

**Limitations.** No prevalence estimates, representative user sample, battery measurements, forecast validation or comprehensive privacy-policy comparison. Public availability of a listing does not establish active service, current regional availability or feature parity. Evidence is especially thin for Mushroom Observer mobile workflows, ANGLR service continuity and full-fidelity archive restoration. Review visibility varies by country. No systematic review sample was available for every product. Geographic overlap, nesting and geometry versioning were not inferred from generic polygon support. The sample cannot establish market size or demand.

## 13. Sources

Research date for all groups: **2 January 2027**. Each group corresponds to the profile and matrix row with the same ID. Official manuals document procedures. Store listings and marketing pages describe advertised behavior. Apple and Play links can contain both developer copy and user reviews. Review signals are identified separately in section 6. Localized pages and older manuals may differ from the installed version.

### S01

**OsmAnd** · [OsmAnd](<https://tile.osmand.net/pl/>) · [iOS Purchases  OsmAnd](<https://tile.osmand.net/docs/user/purchases/ios/>) · [Android Purchases  OsmAnd](<https://docs.osmand.net/docs/user/purchases/android/?current-os=ios>) · [Trip Recording  OsmAnd](<https://www.osmand.net/docs/user/plugins/trip-recording/?current-os=ios>) · [Import / Export  OsmAnd](<https://tile.osmand.net/docs/user/personal/import-export/>) · [discussion](<https://www.reddit.com/r/OsmAnd/comments/17291xy>) · [Purchases & Payments  OsmAnd](<https://osmand.net/docs/user/troubleshooting/purchases_payments/?current-os=ios>)

### S02

**Locus Map** · [Locus Map Lite - Locus Map - mobile outdoor navigation app](<https://www.locusmap.app/ios/>) · [Locus Map Lite works offline](<https://www.locusmap.app/locus-map-lite-works-offline/>) · [Premium - Locus Map - mobile outdoor navigation app](<https://www.locusmap.app/premium/>) · [How Can I Record Track of My Trip? Locus Map 4 - Knowledge Base](<https://docs.locusmap.app/doku.php/manual%3Abasics%3Atrackrecord>) · [Play](<https://play.google.com/store/apps/details?gl=us&id=menion.android.locus>) · [Track Recording Settings Locus Map 4 - Knowledge Base](<https://docs.locusmap.app/doku.php/manual%3Auser_guide%3Atracks%3Arecording%3Asettings>) · [Sharing and export Locus Map 4 - Knowledge Base](<https://docs.locusmap.app/doku.php?id=manual%3Auser_guide%3Awebplanner%3Asharing>)

### S03

**Gaia GPS** · [Membership Options: Free, Premium, and Premium with Outside+ – Gaia ](<https://help.gaiagps.com/hc/en-us/articles/115003524547-Membership-Options-Free-Premium-and-Premium-with-Outside?sort_by=created_at>) · [How to Use Gaia GPS – Gaia GPS](<https://help.gaiagps.com/hc/en-us/articles/9067661557399-How-to-Use-Gaia-GPS>) · [Add or Delete Pictures/Photos on gaiagps.com – Gaia GPS](<https://help.gaiagps.com/hc/en-us/articles/115003640468-Add-or-Delete-Pictures-Photos-on-gaiagps-com>) · [Export Data as GPX, KML, or GeoJSON from gaiagps.com – Gaia GPS](<https://help.gaiagps.com/hc/en-us/articles/115003524687-Export-Data-as-GPX-KML-or-GeoJSON-from-gaiagps-com>) · [Apple](<https://apps.apple.com/gb/app/gaia-gps-mobile-trail-maps/id1201979492?platform=watch>) · [Apple](<https://apps.apple.com/au/app/gaia-gps-mobile-trail-maps/id1201979492?platform=iphone&see-all=reviews>) · [Conserve Battery Life on iOS – Gaia GPS](<https://help.gaiagps.com/hc/en-us/articles/115003639168-Conserve-Battery-Life-on-iOS>) · [Conserve Battery Life on Android – Gaia GPS](<https://help.gaiagps.com/hc/en-us/articles/115003638328-Conserve-Battery-Life-on-Android>)

### S04

**onX Hunt** · [onX Hunt Premium Membership  onX Hunt](<https://www.onxmaps.com/hunt/app/premium>) · [onX Hunt App FAQs  Offline Maps, Property Lines & Hunting Tools](<https://www.onxmaps.com/hunt/app/faq>) · [onX Hunt Price - View Cost and Membership Options  onX Hunt](<https://www.onxmaps.com/hunt/app/pricing>) · [How to import and export Markups – onX Hunt](<https://support.onxmaps.com/hc/en-us/articles/115002196452-How-to-import-and-export-Markups>) · [Log and Organize Your Hunts with Waypoints  onX Hunt](<https://www.onxmaps.com/hunt/app/features/waypoints>)

### S05

**Avenza Maps** · [Adding a placemark – Avenza Maps](<https://support.avenzamaps.com/hc/en-us/articles/5050582145556-Adding-a-placemark>) · [Getting Started – Avenza Maps](<https://support.avenzamaps.com/hc/en-us/articles/4961874698260-Getting-Started>) · [What subscriptions are available in-app? – Avenza Maps](<https://support.avenzamaps.com/hc/en-us/articles/360035551011-What-subscriptions-are-available-in-app?sort_by=votes>) · [How can I load maps with no internet connection? – Avenza Maps](<https://support.avenzamaps.com/hc/en-us/articles/360035193192-How-can-I-load-maps-with-no-internet-connection>) · [Exporting and sharing map features – Avenza Maps](<https://support.avenzamaps.com/hc/en-us/articles/4961670100116-Exporting-and-sharing-map-features?sort_by=votes>) · [Play](<https://play.google.com/store/apps/details?gl=US&hl=en&id=com.Avenza>) · [Apple](<https://apps.apple.com/us/app/avenza-maps-offline-mapping/id388424049?ct=mapstore.avenza.com&pt=384956>)

### S06

**Fishbrain** · [What's the difference between a free account and a Pro membership? –](<https://support.fishbrain.com/hc/en-us/articles/22539058119836-What-s-the-difference-between-a-free-account-and-a-Pro-membership>) · [Fish smarter with Fishbrain Pro](<https://fishbrain.com/pro>) · [Who can see my fishing location? – Fishbrain support](<https://support.fishbrain.com/hc/en-us/articles/22539037050780-Who-can-see-my-fishing-location>) · [How do I log a catch - Android? – Fishbrain support](<https://support.fishbrain.com/hc/en-us/articles/22539074363676-How-do-I-log-a-catch-Android>) · [What operating system does Fishbrain support? – Fishbrain support](<https://support.fishbrain.com/hc/en-us/articles/22539075048092-What-operating-system-does-Fishbrain-support>) · [Play](<https://play.google.com/store/apps/details?gl=br&id=com.fishbrain.app>) · [Fishbrain Pro features that help you fish smarter](<https://fishbrain.com/blog/fishing-news/how-to-fish-smarter-with-fishbrain-pro>) · [How can I access Fishbrain on the web and what functionalities do I ](<https://support.fishbrain.com/hc/en-us/articles/22539022897180-How-can-I-access-Fishbrain-on-the-web-and-what-functionalities-do-I-have-there>)

### S07

**Fishing Points** · [Can I use the app offline? – Fishing Points Help Center](<https://support.fishingpoints.app/hc/en-us/articles/26704186405394-Can-I-use-the-app-offline>) · [Managing saved Catches – Fishing Points Help Center](<https://support.fishingpoints.app/hc/en-us/articles/26679152478482-Managing-saved-Catches>) · [What is Fishing Points? – Fishing Points Help Center](<https://support.fishingpoints.app/hc/en-us/articles/26646581779090-What-is-Fishing-Points>) · [Fishing Points - Free vs. Premium plan – Fishing Points Help Center](<https://support.fishingpoints.app/hc/en-us/articles/26798080270482-Fishing-Points-Free-vs-Premium-plan>) · [Export/Import – Fishing Points Help Center](<https://support.fishingpoints.app/hc/en-us/articles/26677871642130-Export-Import>) · [Play](<https://play.google.com/store/apps/details?gl=gb&hl=en-GB&id=com.gregacucnik.fishingpoints>) · [Apple](<https://apps.apple.com/gb/app/fishing-points-fish-app/id1203032512>) · [Apple](<https://apps.apple.com/gb/app/fishing-points-fish-app/id1203032512?platform=iphone&see-all=reviews>)

### S08

**FishAngler** · [FishAngler VIP - Take Your Fishing Experience to the Next Level!](<https://home.fishangler.com/vip/>) · [FishAngler - Fishing App](<https://www.fishangler.com/?m=getappnow>) · [FishAngler App - Frequently Asked Questions](<https://www.home.fishangler.com/faq/>) · [Introducing Map Modes - FishAngler Blog](<https://blog.fishangler.com/introducing-map-modes/>)

### S09

**ANGLR** · [Frequently Asked Questions](<https://www.anglr.com/frequently-asked-questions>) · [Play](<https://play.google.com/store/apps/details?hl=en&id=com.anglrtech.anglrapp>)

### S10

**Anglers’ Log** · [Anglers' Log - Fishing Journal](<https://anglerslog.ca/>) · [Anglers' Log - Privacy Policy](<https://anglerslog.ca/privacy/2.0/privacy-policy.html>) · [Apple](<https://apps.apple.com/se/app/anglers-log-fishing-journal/id959989008?platform=iphone&see-all=reviews>) · [Play](<https://play.google.com/store/apps/details?gl=us&hl=en&id=com.cohenadair.anglerslog>)

### S11

**Psarologio** · [Play](<https://play.google.com/store/apps/details?id=gr.psarologio.app>)

### S12

**Mushroom Observer** · [Mushroom Observer API](<https://mushroomobserver.org/api-docs/>)

### S13

**Shroomify** · [Apple](<https://apps.apple.com/gb/app/shroomify-mushroom-identifier/id1490594715>) · [Play](<https://play.google.com/store/apps/details?gl=US&hl=en_US&id=com.mushroom.shroomify>)

### S14

**Mushroom Spots: Foraging Map** · [Apple](<https://apps.apple.com/us/app/mushroom-spots-foraging-map/id1437099574>)

### S15

**iNaturalist** · [What is geoprivacy? What does it mean for an observation to be obscu](<https://help.inaturalist.org/en/support/solutions/articles/151000169938-what-is-geoprivacy-what-does-it-mean-for-an-observation-to-be-obscured>) · [How can I download or export my own observation data? : iNaturalist ](<https://help.inaturalist.org/en/support/solutions/articles/151000243566-how-can-i-download-or-export-my-own-observation-data->) · [How to Make an Observation : iNaturalist Help](<https://help.inaturalist.org/en/support/solutions/articles/151000192921>) · [What's the difference between iNaturalist and iNaturalist Classic? :](<https://help.inaturalist.org/en/support/solutions/articles/151000216149-what-s-the-difference-between-inaturalist-and-inaturalist-classic->) · [Play](<https://play.google.com/store/apps/details/iNaturalist?hl=en-US&id=org.inaturalist.android>) · [Save an observation without sharing? - General - iNaturalist Communi](<https://forum.inaturalist.org/t/save-an-observation-without-sharing/14772>) · [What kind of photos or sounds should I attach to observations? : iNa](<https://help.inaturalist.org/en/support/solutions/articles/151000169928-what-kind-of-photos-or-sounds-should-i-attach-to-observations->) · [Apple](<https://apps.apple.com/us/app/inaturalist/id6475737561?platform=iphone&see-all=reviews>)

### S16

**eBird** · [Choose and Manage Locations in eBird : Help Center](<https://support.ebird.org/en/support/solutions/articles/48000850891-how-to-choose-locations-in-ebird>) · [Enter Sightings on eBird Mobile : Help Center](<https://support.ebird.org/en/support/solutions/articles/48000957940-getting-started-with-ebird-mobile->) · [Complete Checklists and Birding as Your Primary Purpose : Help Cente](<https://support.ebird.org/en/support/solutions/articles/48000967748-birding-as-your-primary-purpose-and-complete-checklists>) · [How can your eBird data be used? : Help Center](<https://support.ebird.org/en/support/solutions/articles/48001078113%3E>) · [Play](<https://play.google.com/store/apps/details?id=edu.cornell.birds.ebird>) · [Apple](<https://apps.apple.com/us/app/ebird/id988799279>)

### S17

**Pl@ntNet** · [Install the offline/embedded mode  Pl@ntNet docs](<https://docs.plantnet.org/en/tutorials/install-the-offline-embedded-mode/>) · [Using and sharing data in Pl@ntNet  Pl@ntNet docs](<https://docs.plantnet.org/en/understand/using-and-sharing-data-in-plantnet/>) · [Install Pl@ntNet  Pl@ntNet docs](<https://docs.plantnet.org/en/tutorials/install-plantnet/>)

### S18

**QField** · [Digitize and edit - QField Ecosystem Documentation](<https://docs.qfield.org/fieldwork/data-collection/digitize/>) · [Relation Reference widget - QField生态系统文档](<https://docs.qfield.org/zh/how-to/project-setup/relation-reference-widget/>) · [Create new project in QField - QField Ecosystem Documentation](<https://docs.qfield.org/how-to/project-setup/create-project/>) · [QField - Efficient field work built for QGIS](<https://qfield.org/pricing/>) · [Get started - QField Ecosystem Documentation](<https://docs.qfield.org/get-started/>) · [Play](<https://play.google.com/store/apps/details?hl=en&id=ch.opengis.qfield>) · [Interact with the map - QField Ecosystem Documentation](<https://docs.qfield.org/how-to/qfield-interface/map-styling/>)

### S19

**SW Maps** · [SW Maps](<https://aviyaantech.com/swmaps/index.html>) · [Apple](<https://apps.apple.com/us/app/sw-maps/id6444248083?platform=ipad>) · [Play](<https://play.google.com/store/apps/details?gl=US&hl=en_US&id=np.com.softwel.swmaps>)

### S20

**ArcGIS Field Maps** · [Design an editable layer—ArcGIS Field Maps  Documentation](<https://doc.arcgis.com/en/field-maps/12.1/prepare-maps/design-an-editable-layer.htm>) · [Create a map—ArcGIS Field Maps  Documentation](<https://doc.arcgis.com/en/field-maps/11.0/prepare-maps/>) · [Share location  ArcGIS Field Maps documentation](<https://doc.esri.com/en/arcgis-field-maps/latest/use-maps-ios/track.html>) · [Requirements  ArcGIS Field Maps documentation](<https://doc.esri.com/en/arcgis-field-maps/latest/get-started/requirements.html>) · [ArcGIS Field Maps](<https://storymaps.arcgis.com/stories/440dafd4e21e4121b6d99f009ba44b52>) · [Play](<https://play.google.com/store/apps/details?gl=US&hl=en_US&id=com.esri.fieldmaps&pli=1>) · [Deploy your map—ArcGIS Field Maps  Documentation](<https://doc.arcgis.com/en/field-maps/11.2/prepare-maps/deploy-your-map.htm>)

### S21

**Epicollect5** · [Epicollect5 - Create your project and forms](<https://five.epicollect.net/more-create>) · [Child Forms vs Branches  Epicollect5 User Guide](<https://docs.epicollect.net/common-use-cases/child-forms-vs-branches>) · [What is Epicollect5  Epicollect5 User Guide](<https://docs.epicollect.net/>) · [Intro  Epicollect5 User Guide](<https://docs.epicollect.net/web-application/web-application>) · [Downloading Data  Epicollect5 User Guide](<https://docs.epicollect.net/web-application/downloading-data>)

### S22

**Strava** · [A Guide to Strava Heatmaps  Strava Help Center](<https://support.strava.com/en-us/articles/16046277-a-guide-to-strava-heatmaps>) · [Personal Heatmaps  Strava Help Center](<https://support.strava.com/en-us/articles/15402028-personal-heatmaps>) · [How Do I Use Strava Offline?  Strava Help Center](<https://support.strava.com/en-us/articles/17699138-how-do-i-use-strava-offline>) · [Extending Battery Life on Android  Strava Help Center](<https://support.strava.com/en-us/articles/15402055-extending-battery-life-on-android>) · [discussion](<https://www.reddit.com/r/Strava/comments/1tvq4ka>)

### S23

**Komoot** · [komoot plans: Maps and Premium – komoot](<https://support.komoot.com/hc/en-us/articles/10163258809626-komoot-plans-Maps-and-Premium>) · [Record an activity – komoot](<https://support.komoot.com/hc/en-us/articles/10207928747546-Record-an-activity>) · [Export and import Routes and Activities – komoot](<https://support.komoot.com/hc/en-us/articles/10115477099674-Export-and-import-Routes-and-Activities>) · [Manage your privacy zones – komoot](<https://support.komoot.com/hc/en-us/articles/10193637880986-Manage-your-privacy-zones>) · [Play](<https://play.google.com/store/apps/details?id=de.komoot.android>) · [Apple](<https://apps.apple.com/om/app/komoot-hike-bike-run/id447374873>)

### S24

**Garmin Connect** · [Garmin Connect App Compatibility Requirements  Garmin Support](<https://support.garmin.com/en-MY/?faq=pvL8aWsaLU2iKyvF8VrpP9&t_ctl01_pnlTab=>) · [Garmin Connect](<https://connect.garmin.com/?1=1>) · [How to Share or Export a Course From Garmin Connect  Garmin 客户服务支持中心](<https://support.garmin.com/zh-CN/?faq=HqVNg0t5pG7KFnmqKH0hHA>) · [Adjusting Privacy Settings in Garmin Connect  Garmin  Norge  Support](<https://support.garmin.com/nb-NO/?faq=VlB4wfnKqr2fChZJXF23a5>) · [Garmin Connect Heatmap  Garmin  Nederland  Support](<https://support.garmin.com/nl-NL/?faq=n2UzfNkYOt3iAbXqgl03W7>) · [Welcome to Garmin Connect+  Garmin Connect™  Welcome to Garmin Conne](<https://support.garmin.com/en-US/?faq=awrd4J1Du94fqM3SxQ0biA&productID=73207&sas_source=gcweb&tab=topics>) · [How Do I Export Data Out of Garmin Connect?  Garmin Customer Support](<https://support.garmin.com/en-IN/?=&faq=W1TvTPW8JZ6LfJSfK512Q8>)

### S25

**Subsurface** · [Subsurface](<https://www.subsurface-divelog.org/>) · [Using this manual](<https://updatecheck.subsurface-divelog.org/subsurface-user-manual/>)

### S26

**Navionics Boating** · [Navionics Boating App Features Available Online vs Offline  Navionic](<https://support.garmin.com/en-US/navionics/faq/0R0SeVAcWW8mwCVovSxG7A/>) · [What is the Navionics Boating App?  Garmin Customer Support](<https://support.garmin.com/en-US/?faq=E4Seu3gusY9iS3YktWkfyA>) · [Transferring Routes, Tracks and Markers From Your Navionics Boating ](<https://support.garmin.com/en-US/navionics/faq/o88XgVHnYO2uOBZ1uG9kd8/>) · [Apple](<https://apps.apple.com/us/app/navionics-boating/id744920098?platform=iphone&see-all=reviews>)

### S27

**Forest Watcher** · [Forest Watcher](<https://watcher.globalforestwatch.org/>) · [Monitor alerts and submit a report](<https://content.globalforestwatch.org/wp-content/uploads/2020/09/GFW-User-Guide-English.pdf#page=18>) · [Forest Watcher is a mobile application that lets you bring the fores](<https://content.globalforestwatch.org/wp-content/uploads/2020/09/GFW-User-Guide-English.pdf#page=16>) · [Play](<https://play.google.com/store/apps/details?hl=en_US&id=com.forestwatcher>) · [Apple](<https://apps.apple.com/us/app/forest-watcher/id1277787116?platform=ipad>)

### S28

**Google Earth** · [View a map over time - Google Earth Help](<https://support.google.com/earth/answer/148094?hl=en-CV>) · [Add features to projects    Google Earth    Google for Developers](<https://developers.google.com/maps/documentation/earth/add-features-to-projects>) · [Versions of Google Earth (desktop, web, mobile) - Google Earth Commu](<https://support.google.com/earth/community-guide/256123000/versions-of-google-earth-desktop-web-mobile?hl=en>)

### S29

**ArcGIS Pro** · [Visualize temporal data using the time slider—ArcGIS Pro  Documentat](<https://pro.arcgis.com/en/pro-app/3.2/help/mapping/time/visualize-temporal-data-using-the-time-slider.htm>) · [What is archiving?—ArcGIS Pro  Documentation](<https://pro.arcgis.com/en/pro-app/2.9/help/data/geodatabases/overview/what-is-archiving-.htm>) · [ArcGIS Pro Pricing & Licensing Options](<https://www.esri.com/en-us/arcgis/products/arcgis-pro/buy?rsource=https%3A%2F%2Fwww.esri.com%2Fen-us%2Farcgis%2Fproducts%2Farcgis-pro%2Flevels>)

### S30

**Day One** · [On This Day View](<https://dayoneapp.com/guides/tips-and-tutorials/on-this-day-view/>) · [Journaling Map View lets you explore your journeys](<https://dayoneapp.com/features/map-view/>) · [Day One Plans](<https://dayoneapp.com/plans/>) · [Exporting entries](<https://dayoneapp.com/guides/tips-and-tutorials/exporting-entries/>) · [Apple](<https://apps.apple.com/no/app/day-one/id1055511498?mt=12&platform=mac&see-all=reviews>)

### S31

**re.photos** · [Apple](<https://apps.apple.com/us/app/re-photos/id6761025778?ct=website_homepage>)

### S32

**MyMapLog** · [Play](<https://play.google.com/store/apps/details?id=ahope.bit.mymaplog>)

### S33

**Whereday** · [Play](<https://play.google.com/store/apps/details?id=com.bontecou.whereday>)
