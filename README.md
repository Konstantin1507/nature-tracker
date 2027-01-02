# Nature Tracker

Nature Tracker is the working name for a personal outdoor journal and mapping app for Android and iOS. One app supports fishing, mushroom foraging, hiking, and general nature exploration. Personal field use will guide any wider release.

## First field test

The project is moving from discovery into initial implementation. The Git repository is connected to GitHub and initial documentation is in place. Android-first development is accepted. **March 31, 2027** is the target for a field-testable v0.1, with no guaranteed release date.

Download a map area before leaving, locate yourself offline, save promising Places even before visiting, and record actual Visits. Local records must survive restarts. When connectivity returns, offer downloads for missing map coverage around saved Places. No remote backend is planned for v0.1.

Longer-term goals include GPS routes, parking return guidance, observations, media, and weather context. See the MVP scope for open decisions.

v0.1 includes basic point, line and polygon capture and display, including nested and overlapping polygons. The product is intended for international outdoor activities. Future cloud sync and a web client are planned directions, not v0.1 requirements.

## Project structure

- `mobile/` — initialized mobile application
- `backend/` — reserved for possible future server work
- `docs/` — product and technical documentation

## Documentation

- [Project Overview](docs/PROJECT_OVERVIEW.md)
- [Requirements](docs/REQUIREMENTS.md)
- [MVP Scope](docs/MVP_SCOPE.md)
- [Decision Log](docs/DECISIONS.md)
- [Development Status](docs/DEVELOPMENT_STATUS.md)
- [Roadmap](docs/ROADMAP.md)
- [Technical Stack](docs/TECH_STACK.md)

## Principles

- Work offline and use GPS efficiently.
- Preserve original user data and keep it independent of providers wherever practical.
- Keep the first experience simple.
- Build incrementally and leave room for extension without speculative infrastructure.

- Old Nokia First: intuitive, minimal field workflows without mandatory training; reveal complexity only when needed.
- Quick capture first; preserve spatial and temporal history for future retrospective analysis.

## Voice and intelligence

Voice is a planned alternative to manual capture. Basic offline recording in v0.1 remains open. Future processing should preserve originals, prefer local AI where feasible and keep cloud AI optional (D-041, D-042).

## Product principles — D-043–D-049

- Provide repeatable contextual help, forgiving field workflows, private-by-default records and user-controlled recovery. Explain future AI recommendations.
