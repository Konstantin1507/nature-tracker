# Nature Tracker — Project overview

Nature Tracker is a working name, with commercial branding undecided. The first user is the project owner. Real outdoor use will guide development and a possible wider release.

## One outdoor journal

Use one Android and iOS application for winter and summer fishing, mushroom foraging, hiking, and general nature exploration. All activities share maps, location services, persistence, and geographic records in the same database. Add specialized forms, fields, filters, and analytics as needs emerge.

The activity model is intended for worldwide use, including diving, marine and desert activities. Activity types and environments must be extensible without separate apps. Specialized hardware and underwater positioning remain future investigations (D-035).

## Outdoor scenarios

A friend suggests a lakeshore. Save it as a **Place** before ever going there. Later, record a fishing **Visit** and then a hiking **Visit** at the same Place. The first activity never limits later uses.

On a fishing trip, park away from the lake, walk to a launch and continue by boat. A future Trip could record how each Place was reached. On return, find the launch first, then the parked vehicle. These navigation features remain outside the confirmed baseline.

A forager could later record an optional Track, add Observations along the way and compare finds with earlier Visits and weather. Configurable GPS sampling and background activity would help conserve battery during long outings.

## Domain glossary

- A **Place** is an independent geographic location with zero or more Visits. Allow future provenance for information from people, external sources, or personal hypotheses.
- A **Visit** records an actual visit to a Place. Activity types may differ between Visits.
- An **Activity / Trip** is an outing that may span several Places and Visits. Its relationship to an activity type needs design.
- An **Observation** is a future record of something noticed in nature. Implementation is deferred beyond v0.1.
- A **Track** is a time-ordered sequence of GPS positions recorded during movement.
- A **Vehicle point** marks where a vehicle was parked.
- An **Access point** marks entry to or exit from an area, such as a boat launch.
- A **Destination** is the intended endpoint of a journey, which may differ from both the access point and parking location.

These concepts leave fields, enumerations, and SQL schema open.

Places may use point, line or polygon geometry in v0.1; nested and overlapping polygons remain independent (D-034).

## Field use

Keep the initial experience simple. Download maps before an outing, use GPS and save records offline, and reopen them after a restart. Minimize battery use, preserve original data, and avoid provider dependence wherever practical. Extend common services incrementally.

Longer-term context includes time and duration, weather history, notes, media, and time-ordered GPS tracks. A parked vehicle may be far from the access point where a user enters an area, and both may differ from the destination.

See [MVP scope](MVP_SCOPE.md) for the first field test and [Roadmap](ROADMAP.md) for sequencing.

## Extended domain concepts (design pending)

- **Event:** timestamped occurrence, such as drilling a hole, a bite or a catch; relationships to Activity, Visit and Place remain open.
- **Route:** planned or imported intended path, distinct from a recorded Track. Imported historical recordings can remain Tracks.
- **LocationSample:** timestamped geographic measurement with accuracy and optional sensor metadata.
- **Activity Metric:** measured or derived statistic with provenance, such as distance, steps or hole count.
- **MediaAttachment:** original file and metadata linked to journal records; relationship model remains open.
- **Deferred task:** durable request for missing external data, such as weather; not a user journal event.

Activity type, environment (e.g. ice, shore, open water) and tracking profile should be independently configurable. A winter fishing outing may include walking between holes and stationary fishing. Offline capture precedes optional enrichment; preserve original records and source attribution for imported or derived data. Exact entity boundaries and SQL design remain open.

## Product experience and differentiation

Old Nokia First: rich capabilities behind a minimal, intuitive interface. Quick capture takes priority over optional detail entry. Nature Tracker is a spatial and temporal journal, not merely a GPS tracker: future historical comparisons may reveal changes in habitats, resources and findings across years. Different natural features may occupy overlapping areas. Advanced analysis is progressively disclosed and remains outside the confirmed v0.1 baseline. See D-038–D-040.

## Voice-assisted interaction

Voice is an alternative to manual quick capture. Prefer local AI where feasible, without making intelligent processing a prerequisite for saving original records (D-041, D-042).

## Product principles — D-043–D-049

D-043–D-049 extend Old Nokia First with repeatable contextual help, forgiving field workflows, later organization, privacy, user ownership and explainable analytics.
