# Nature Tracker — Development status

**Updated 2027-01-01** · Initial mobile implementation.

The repository is connected to GitHub and initial documentation is complete. Commit `706c8cb` initialized the [Expo TypeScript application](TECH_STACK.md#implemented-mobile-stack) in `mobile/`. The starter screen runs on Android. Maps, GPS, Places, Visits and offline persistence remain to be implemented. No separate backend is planned for v0.1.

The first field-testable v0.1 is targeted for **March 31, 2027**. This is a planning target with no release guarantee. Android and iOS remain in scope for the product. Android-first development is accepted. Android is the initial field-test platform; iOS validation remains later.

## Verification at initialization

The project owner reported that Expo Doctor passed 20/20 checks, the TypeScript check passed and Git ignore rules were verified. The initial Android launch succeeded. Field behavior and battery use still require real-device testing.

## Open issues

- React Navigation is accepted; installation and integration are not yet verified.
- Investigate three moderate npm audit findings reported through `@expo/fingerprint` → `minimatch`. Remediation remains open.
- Validate the app at runtime on iOS.

## Next steps

1. Design the domain model for Places, Visits and geometry while preparing for technical validation of offline maps, GPS and SQLite.
2. Review [v0.1 boundaries](MVP_SCOPE.md), confirm the first field workflow and resolve scope questions that affect it.
3. Review map provider terms and validate map downloads, licensing, location permissions and restart persistence on devices.
4. Record remaining stack choices and refine acceptance checks using prototype results.

Track milestones here. Keep proposed work separate from completed work.

## Review checklist

- [ ] Review the overview and confirm requirements approval, including which acceptance checks remain proposals.
- [ ] Prepare user journeys for map download, saving an unvisited Place and recording repeat Visits offline.
- [ ] Review architecture and technology candidates against prototype evidence before approving implementation choices.

## Architecture discussion update

D-018–D-032 record decisions and proposals from the January 1 discussion. React Navigation, SQLite, Android-first, Redux Toolkit and NetInfo/durable-task direction are accepted. Expo development builds are provisional. MapLibre/OpenFreeMap, location and motion adapters, caching and media storage require validation or approval as recorded in the decision log. No package installation, code changes, builds, Git operations or device tests were performed in this documentation update.

Codex completed the initial architecture review on 2027-01-01. The [mobile instructions](../mobile/AGENTS.md) now align with the [root instructions](../AGENTS.md) and the accepted project architecture. The Expo Router requirement was replaced with React Navigation under [D-018](DECISIONS.md#d-018--navigation). The Expo Agent CLI managed block remained unchanged. This resolved the instruction conflict only. Navigation implementation is still pending.

The planned design review covers the domain model, module boundaries and database design, with focused technical prototypes planned in parallel. Keep the March 31 baseline separate from future functionality.

## Geometry, international scope and collaboration update

D-034–D-037 record the latest approved directions: basic point/line/polygon support in v0.1, international activity extensibility, deferred shared cloud/web architecture and bounded Codex collaboration. No code, package, build or Git changes were performed. Geometry UX, sync design and final server stack remain open.

## External service policy update

D-033 accepted: free-first external services. Provider licensing, quotas and billing controls remain to be validated; monetization is not decided.
