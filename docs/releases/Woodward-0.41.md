# Build 0.41 — persistent preferences and system theme

No simulation behavior changed in this release. Parity is unchanged: Woodward **70.50%**, Beckwith **77.25%**.

## Preferences file

The application now keeps per-user preferences at:

`%APPDATA%\PS Site Simulator\settings.json`

It sits outside the install directory so the app stays writable for a standard user, and it is read on launch and written when the window closes. It records the theme choice, main window placement and maximised state, session mode, whether the instructor console was detached, and the console's own placement. Nothing in it changes what the simulation does.

A missing or unreadable file is not an error — the defaults are a valid session. Two details are worth recording because both were live defects caught during the build:

**JSON has no `NaN`.** The first cut used `double.NaN` to mean "never placed", which `JavaScriptSerializer` happily writes and then cannot read back, so every launch would silently reset to defaults. Placement is now tracked with a `MainPlaced` / `ConsolePlaced` flag and real coordinates.

**Computed properties leak into the file.** `ResolvedDark` is derived from the theme choice and the Windows setting, and was being serialised as if it were stored state. It now carries `[ScriptIgnore]`.

Saved placement is validated against the current virtual screen before it is applied, and a rectangle is only recorded if it was on screen when captured. Unplugging the monitor the app was last used on therefore cannot strand it off screen. The verification modes set `UserSettings.SaveDisabled`, so a build never rewrites real preferences.

## Theme follows Windows

The default theme is now **Match Windows**, read from `HKCU\...\Themes\Personalize\AppsUseLightTheme`. `View → Theme` offers Match Windows, Light and Dark; `Ctrl+D` toggles explicitly between light and dark. The choice persists.

Device replicas remain excluded from theming in every mode — the HMI, relay face, easYgen displays and switchgear doors keep their real colours, because those are the hardware a trainee has to recognise.

## Window placement

The main window and the detached instructor console both remember their size and position, and the main window remembers whether it was maximised. A first run with no preferences file opens at the previous default of 1680 × 1040, centred.

## Dark mode text

Theming the app chrome replaced the implicit `TextBlock` style with inherited `TextElement.Foreground` on the window's root grid. The instructor console breaks that inheritance the moment it is detached, because it then lives in its own window, so its labels fell back to black on a dark panel. The instructor panel now carries the theme foreground itself and stays correct docked or detached.

The muted, accent and warning foregrounds were still literal hex chosen for the light palette, so they were unreadable on dark. They are now theme tokens, including a new `WarnFg` that lightens for dark mode. The detached console also keeps its title in step when the site changes.

Executable text in `MainWindow.xaml` was repaired at the same time: a maintenance script rewrote the file without specifying an encoding, which read UTF-8 as ANSI and destroyed nine characters — the `×` in the clock speeds and six `·` separators. The file is UTF-8 without a BOM and must be read and written as such.

## Verification

`--verify-ui` now covers the theme paths, the on-screen placement guard in both directions, and a settings save-and-load round trip. The launch page, trainee mode collapse and instructor console detach/dock checks from 0.40 still run.

Executable: `artifacts/0.41/PS-Site-Simulator.exe`  
SHA-256: `27B945391B3F33615C5AA44123BEC2DBDA644220F58E1AD27F40B92BF7857370`
