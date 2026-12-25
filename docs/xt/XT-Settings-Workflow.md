# XT saved-settings workflow

These tools inspect and edit real WSET files using their matching SID. They do not run firmware or write to a physical controller. The original WSET remains unchanged; edits require a new output filename.

## Graphical editor

Run `scripts/emulator/settings/start-xt-settings-editor.ps1` to build and open the editor, or open the resulting `artifacts/0.57/XtSettings.Editor.UI.exe`. Browse to the matching controller definition and saved settings, then choose Open settings. Search by parameter number or name, select a field, choose or enter a new value, and apply it to the working copy. Save copy writes a new WSET filename. Unsaved applied changes trigger a discard prompt when closing or opening another settings file.

Logic source and operator choices come from the validated editing path. Scalar and structure fields use SID metadata and the same staging validation as the command-line editor. Delay entry and its current-value display use seconds. Unsupported saved derived entries remain unavailable; this is not a complete Toolkit replacement or a front-panel replica.

For a repeatable check with the matching P2 reference files, supply their paths as `-Sid` and `-Settings`, plus `-VerifyOutput artifacts/0.57/xt-settings-ui-review`. Verification exercises edit/rejection/save-copy paths and renders the form offscreen. It exits without opening a user-facing window and writes a report and PNG. A failed verification produces a failing process exit code.

## Command-line workflow

Run from the repository folder. Set `$sid` and `$settings` to the matching SID and WSET paths, then search by parameter ID or text:

```powershell
$result = ./scripts/emulator/settings/inspect-xt-settings.ps1 -Sid $sid -Settings $settings -Query '.7794 ' | ConvertFrom-Json
$result.Parameters | Format-List
```

Search results include exact saved names, value types and current saved fields. A search can also match derived field entries; unsupported entries are explicitly `Unavailable`. An empty result means no saved name matched. SID/WSET firmware identity must match.

To edit the matching manager's delay, select its parent entry and save a copy:

```powershell
$manager = $result.Parameters | Where-Object Kind -eq 'LogicManager'
./scripts/emulator/settings/edit-xt-settings.ps1 -Sid $sid -Settings $settings -Output $newCopy -ParameterName $manager.Name -Field DelayOn -Value '1.25' -CodeLevel 3
./scripts/emulator/settings/inspect-xt-settings.ps1 -Sid $sid -Settings $newCopy -Query '.7794 '
```

The inspector reports raw delay hundredths: the edited value above reads back as `125`. The editor accepts seconds. CodeLevel is an offline validation input; it is not authentication to a real controller. Existing SID and saved-file access checks still apply.

Supported editor fields are `Value` for scalars; `DelayOn`, `DelayOff`, `InputSelector1`–`InputSelector3`, `UnaryOperator1`–`UnaryOperator3` and `BinaryOperator1`–`BinaryOperator2` for logic managers; and the actual SID field names for structures. Source edits require the matching SID's source label, not a guessed numeric value.

Find valid source labels for a particular manager input using its exact saved name:

```powershell
$sources = ./scripts/emulator/settings/inspect-xt-settings.ps1 -Sid $sid -Settings $settings -Query $manager.Name -SourceInput 1 -SourceFilter 'LM FALSE' | ConvertFrom-Json
$sources.Choices | Format-Table
```

`SourceInput` must be 1, 2 or 3. Omit `SourceFilter` to list all choices for that input. Lookup checks firmware, parameter ID and communication handle before using the SID's input-specific enumeration. The returned `Label` can be passed as the editor's `Value` for `InputSelector1` (or the corresponding other input). Listed choices establish supported configuration values, not live signal availability or permission to write a controller.

The copied file can be supplied to `scripts/emulator/settings/start-xt-snapshot.ps1 -Sid $sid -Settings $newCopy`. This exposes saved values on the local read-only Toolkit service. It does not make edited settings execute, enable protocol writes, or turn the snapshot service into a firmware emulator.

## Local writable working-copy host

For the tested scalar, logic-manager and AnalogManager write/read/save paths, run:

```powershell
./scripts/emulator/settings/start-xt-working-copy.ps1 -Sid $sid -Settings $settings -OutputDirectory $copyFolder
```

For SIDs that declare Accounts security (including the matching P2), Toolkit's login dialog needs a username and password. The host defaults to the usual OEM level pattern: account `CL0N` and password `CL0N00` for `-SimulatorLevel N` (level 5 → `CL05` / `CL0500`). Pass `-Password` only to override that password; the launcher no longer invents a separate `simulator` account. The password reaches the host through standard input rather than a process argument. The default simulator level is 2, the port is 666, and the lifetime is ten minutes; `-SimulatorLevel`, `-Port` and `-DurationSeconds` override those values. Use `-SimulatorLevel 5` for P2 Save Values. The listener accepts IPv4 loopback connections only. Native-client account login/write/read/save is verified. A desktop Toolkit check reached Connected on TCP/IP and displayed the saved application mode; completing its login dialog and verifying desktop writes still requires a manual check. These defaults match the usual factory Toolkit codes as a local convenience; they are not a claim of physical account provisioning, lockout or expiry behavior.

Each successful save command creates a new WSET in the output folder. The host enforces the matching SID's Save Values level and rejects saves when that permission is unresolved. The P2 definition requires level 5; use `-SimulatorLevel 5` for native-client save testing. The default level 2 can edit permitted settings but cannot save them. Settings edits remain in memory across reconnects, but login privilege does not. Restart using a saved copy to restore it. Unsaved edits are lost when the host stops. The initial settings file is never overwritten.

This host uses an explicitly configured simulator credential policy. It does not reproduce verified physical lockout, expiry or credential behavior. Writes cover supported scalar settings, complete logic managers and SID-defined structures, including the tested AnalogManager. Every field must validate before a complete manager or structure update applies. Packed fields use the SID's named enumeration choices and preserve reserved bits; attempted reserved-bit changes are rejected. Reads reflect accepted edits. Unsupported field types or unresolved bounds remain rejected. In the default settings-only mode, no controller logic or firmware executes.

## Optional manager execution

Saved free alarms also use the shared site's alarm-state model: enable condition, pickup delay, retained target and self acknowledgement. Group `88.xx` reports the raw logic manager; group `16.xx` reports the latched free alarm. Unknown inputs make the diagnostic unavailable and cannot clear a retained target. This does not yet apply alarm-class actions to simulated engine or breaker terminals.

Flexible limits execute their saved enable, threshold direction, hysteresis, pickup and fallback settings through the shared model. Group `15.xx` reports the qualified limit signal, separately from its retained alarm target; group `82.xx` remains the source manager. Scenario acknowledgement accepts configured `15.xx` targets as well as `16.xx`. Limits 33–40 require operating context: set `"Conditions":{"IdleMonitoringSuppressed":false}` in a timed event to permit monitoring or true to suppress it. Null removes that context. Unspecified context stays unknown; manager mode does not yet execute the engine's idle-mode state machine.

Both local hosts now terminate short native strings in grouped reads. This prevents following settings from being decoded as part of the preceding text. The installed native client verifies mixed text/numeric batches, including empty and maximum-byte-length strings. Desktop Toolkit bulk export still requires a fresh end-to-end check after this correction.

Timed input events can include `"Acknowledge": ["16.01"]` for an explicit instructor acknowledgement of a configured free alarm. Acknowledgements execute after that tick's inputs and alarm evaluation, so an active or unresolved alarm remains retained. This is a scenario action, not an implemented Toolkit acknowledgement command. Manager dependencies on alarm states observe the previous completed scan; that modeled scheduling has not been compared with physical controller timing.

Relay logic diagnostics in group `99.xx` are available for Ready for operation OFF, relays 2–22 and transistor outputs 1–2 when their matching managers exist in the loaded settings. They report manager results, not simulated contact voltage, output polarity or a verified terminal state. Missing source values produce unavailable readbacks rather than retaining a stale true/false result. Other managers can use these internally calculated signals as inputs.

Scalar text settings use the matching SID's UTF-8 byte limit, rather than a character count. The P2 definition specifies 39 bytes. Empty strings and accented text are supported; oversized text, embedded null characters and invalid Unicode are rejected before changing the settings. Native Toolkit-client writes accept the protocol's short-string terminator without storing it in the WSET. Text editing still requires the setting's declared write privilege.

Alongside the six engine-display values, manager mode serves public SID diagnostics explicitly labeled `82.xx` (flexible-limit source managers), `88.xx` (free-alarm logic managers), `90.xx` (customer-screen managers), `91.xx` (internal AnalogManager values), `96.xx` (logic flags) and `98.xx` (external digital-output logic), when the loaded manager model defines that signal. Numeric and Boolean outputs are separate bindings. Raw free-alarm logic and qualified alarm targets are separate readbacks; flexible-limit source values do not establish threshold/alarm behavior. Other diagnostic groups remain unsupported.

Add `-RunManagers` to run the supported manager model from the startup WSET and expose the six engine-display readbacks through Toolkit. This mode currently requires the matching P2 2.15-0_53419 SID and WSET. Build the main application first: the host uses its existing settings compiler and manager engine. Firmware does not execute. Missing external inputs remain unavailable; constants and supported computations can produce values.

The model advances on one-millisecond ticks up to elapsed host time when a runtime read is requested. Any accepted settings change that alters the document invalidates runtime readbacks; save at the SID-required level, stop and restart with that new WSET to execute the changed configuration. This explicit restart requirement is an implementation limitation, not claimed OEM behavior. Runtime invalidation persists across reconnects and prevents fallback to old snapshot values. The default mode remains settings-only.

Use `-RunManagers -InputScenario path/to/inputs.json` to supply timed simulated inputs. The file is an ordered JSON array; `Analog` maps source codes to finite numbers or null, and `Digital` maps source codes to true, false or null. Null means unavailable. For example, this test scenario supplies speed and then removes that measurement:

```json
[
  {"AtMilliseconds": 0, "Analog": {"11.51": 1234}},
  {"AtMilliseconds": 2000, "Analog": {"11.51": null}}
]
```

These are explicit test inputs, not site settings or observed controller measurements. Only external sources referenced by the loaded configuration are accepted; built-in constants and internally computed signals are protected. Events at time zero apply on the first tick; subsequent events apply at their specified millisecond. Events at the same time execute in file order. Scenarios are loaded once at startup, limited to one megabyte, 10,000 events and one hour. This supports scripted input changes, not yet an interactive instructor console.

Analog and digital codes are separate namespaces. A code must be referenced as an input of the supplied type; a digital-only code cannot receive an analog value. The same numeric code may have different analog and digital meanings.
