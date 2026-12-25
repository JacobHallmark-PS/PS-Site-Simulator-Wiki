# 0.57 repair record

This release stamps the home-library work for internal share. Electrical ratings, protection pickups and transfer timers are unchanged. Parity scores are unchanged.

## Findings and corrections

- Destin exercise name is **LMM Run**. LMM is dispatched from fuel vs electricity prices and other factors; it is not a weekly isolate schedule. The 8 Sep path is still 75 s on the measured 616 kW utility, then Start curtailment. See [Destin telemetry 0.56](Destin-telemetry-0.56.md).
- Publix mounts the shared home screen on a separate `publix-scenario-library.json` (six rows) from [Publix telemetry 0.56](Publix-telemetry-0.56.md). Store numbers stay off trainee chrome and exercise copy.
- Version is 0.57 in `scripts/build-version.txt`, both parity ledgers (scores unchanged), both pack manifests, README, About, and this record.
- Headless generator suites were auto-binding Destin IKD because `EnsureSite` instantiated `WalmartComms` whenever that type lived in the test exe. IKD then wrote SCS Auto onto ExternalRun / AutoStop every tick. The site window still Binds the pack; Destin comms/door suites opt in with `CommsNetwork.AutoBindSite`.

## Limits

Distribute the whole share zip — executable, `.config`, and the `packs` folder. Copying only the executable omits the site packs.
