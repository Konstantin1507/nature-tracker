# Nature Tracker — Development status

**Updated 2027-01-01** · Initial mobile implementation.

The repository is connected to GitHub and initial documentation is complete. Commit `706c8cb` initialized the [Expo TypeScript application](TECH_STACK.md#implemented-mobile-stack) in `mobile/`. The starter screen runs on Android. Maps, GPS, Places, Visits and offline persistence remain to be implemented. No separate backend is planned for v0.1.

The first field-testable v0.1 is targeted for **March 31, 2027**. This is a planning target with no release guarantee. Android and iOS remain in scope for the product. Android-first development is proposed. First-test platform coverage remains open.

## Verification at initialization

The project owner reported that Expo Doctor passed 20/20 checks, the TypeScript check passed and Git ignore rules were verified. The initial Android launch succeeded. Field behavior and battery use still require real-device testing.

## Open issues

- Choose React Navigation or Expo Router. Neither is declared in the mobile manifest.
- Align [root instructions](../AGENTS.md) and [mobile instructions](../mobile/AGENTS.md). The mobile file prescribes Expo Router while the project requires approval for unresolved architecture choices.
- Investigate three moderate npm audit findings reported through `@expo/fingerprint` → `minimatch`. Remediation remains open.
- Validate the app at runtime on iOS.

## Next steps

1. Review [v0.1 boundaries](MVP_SCOPE.md), confirm the first field workflow and resolve scope questions that affect it.
2. Review map provider terms and validate map downloads, licensing, location permissions and restart persistence on devices.
3. Record remaining stack choices and refine acceptance checks using prototype results.

Track milestones here. Keep proposed work separate from completed work.

## Review checklist

- [ ] Review the overview and confirm requirements approval, including which acceptance checks remain proposals.
- [ ] Prepare user journeys for map download, saving an unvisited Place and recording repeat Visits offline.
- [ ] Review architecture and technology candidates against prototype evidence before approving implementation choices.
