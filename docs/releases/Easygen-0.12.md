# easYgen implementation — build 0.12

This build adds start/stop logic **Off**, where an external controller owns engine starting and stopping. It extends build 0.11; it does not complete easYgen device parity.

## Engine control and operational request

Parameter 3321 now selects a separate Off path. The local fuel/run, starter, preglow, auxiliary-service and stop-solenoid commands are disabled, with no local crank attempts or start-failure sequence. The instructor's **Run external engine independently** input supplies the external drive. **Follow easYgen start request** applies to External mode only; it cannot start an Off-mode engine.

In AUTO, LogicsManager 12120 requests operational mode. A true result permits GCB synchronization after the existing release and protection checks. A false result initiates unloading, then opening at the configured power threshold. The connected machine stays in the electrical model during unloading. The engine continues running until its external drive input is removed; the easYgen cooldown setting does not stop it.

An unknown operational request inhibits new closing and preserves the previous connected state instead of inventing a false stop request. This is an explicit simulator treatment of unresolved inputs; the real device's communications failover depends on its configuration and is not reproduced here.

STOP opens GCB and disables the easYgen regulator loops without removing external engine torque. MAN retains GCB operation through its normal release and synchronizing checks, but the manual engine start/stop keys cannot drive the independent engine. Shutdown alarms retain their GCB trip/unload actions and cannot silently change the independent external drive input. Any separate external PLC/ECU response to shutdown or emergency-stop wiring remains outside this implementation.

## Monitoring and regulation are separate

The configured 12999 result releases delayed monitoring after 3315. False removes that release; an unknown result interrupts qualification and remains unresolved to the protection gates. Monitoring enabled at zero physical speed can therefore time and latch underspeed, rather than being suppressed by an invented engine-running condition. The existing alarm class, acknowledgement and requalification paths remain active.

Frequency and voltage regulation use their own start levels and delays, 5516/5517 and 5616/5617. For Off mode, qualified regulators remain released during rundown until speed falls below the firing level, 3313, or STOP is selected. Removing monitoring feedback alone does not remove their release. The individual regulator enable managers still apply. A zero start delay does not bypass the voltage/frequency threshold.

This follows the timing diagrams in B37580 Fig. 298 and B37581 Fig. 316, which show regulator release persisting after the monitoring-feedback signal falls. The nearby prose refers to a “Release eng.mon.” level while the diagram labels the rundown threshold “Firing speed level.” The implementation uses 3313 for that illustrated threshold; this interpretation requires comparison against the target firmware. Instructor manual bias inputs retain their existing direct override behavior.

## Supplied files and panel use

The supplied P1 files remain Diesel; the supplied P2 example remains External. No original settings or manager equations are rewritten by this build.

The P1 diesel equation for 12999 is `(02.34 OR 02.35) AND 03.28`. Since Off mode does not issue 03.28, changing only 3321 to Off correctly leaves that equation false. An Off-mode installation needs the external feedback equations in its actual controller configuration. The simulator does not manufacture them. The focused Off tests configure isolated operational and speed-feedback inputs explicitly; a separate regression verifies that the untouched diesel equation still prevents release.

The physical menu path is **Parameter → Configuration → Configure application → Configure engine → Configure general engine → Start/Stop mode logic**. At the required code level, the editor accepts Diesel, External and Off. Changing the engine mode requires the simulated engine to be stopped, with no run request and GCB open. This is a simulator configuration guard, not a claim about a firmware interlock. Gas remains unavailable for edits because its sequence is unfinished; imported Gas profiles retain the existing unavailable-sequence indication.

**Setup → Conditions → Generator 1/2 → Controller terminals → External engine controller** contains the independent drive input. It is retained in saved scenarios, as in the earlier External-engine implementation. Controller profile replacements and parameter edits remain session-only.

## Reference and scope

Reference material: the supplied P1/P2 settings and menu metadata; Woodward B37580, section 6.3.13, pages 856–859 in publication 37998; and the supplied B37581 revision N P2 manual, section 6.3.13, pages 904–907. The downloaded P1 publication is later than the site's 2.15 firmware. No physical controller or external PLC was connected.

Still unfinished: Gas, critical/idle sequences, engine relay/ECU circuits, external PLC sequences and communications, counters/service and persistent Last startup, remaining manager sources and fallback/edge behavior, CAN/J1939/module loss and stale data, nonlinear senders, remaining regulator/PID/derating/load-dependent functions, mains/linked breaker control and protection, complete TEST behavior across applications, full panel diagnostics/access and settings persistence. LS6 transfer logic and connected-device ownership retain the limitations of earlier builds.

See **Verification.md** for the executed checks. The setting inventory identifies source references, not a percentage of complete functionality.
