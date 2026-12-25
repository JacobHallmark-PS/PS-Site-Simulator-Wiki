# 0.55 repair record

This release themes the Trends measurement page. No simulation behavior changed. Parity scores are unchanged.

## Findings and corrections

- Site → Trends (Walmart `MeasurementTrends` and Publix `PublixTrends`) painted a white page, slate titles and a `#F6F9FA` plot card regardless of `View → Theme`. In dark mode that left a light rectangle on the chrome. Both views now draw from `PanelBg`, `TextFg`, `MutedFg`, `SubtleBg` and `PanelBorder`, matching the Comms charts. Series colours stay independent of the hardware replicas; dark mode uses a brighter set so 1.5 px traces remain readable.
- `--verify-ui` and Publix verification render the Trends page in both palettes and sample the page fill and first plot card so a hardcoded light page cannot return unnoticed.
- Version is 0.55 in `scripts/build-version.txt`, both parity ledgers (scores unchanged), both pack manifests, README, About, and this record.

## Limits

Device replicas — HMI, relay face, easYgen displays and switchgear doors — still keep their real hardware colours. Publix synchronizing cards remain a follow-on chrome pass.

Distribute the whole `artifacts/0.55` application folder, including `packs`. Copying only the executable omits the site packs.
