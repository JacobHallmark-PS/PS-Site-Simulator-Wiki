# Communications scopes

The Comms page opens with physical training models. Each scope has independent timebase, slowed playback, Roll / Trigger: start, Run / Hold, signal-view selection and Model… controls. Logic views and activity-history views remain available. Decoder details follow the displayed capture; Previous / Next and Clear operate on captured bus history.

## Evidence and assumptions

The user requested physical voltage and RF modeling after the logical display was delivered. These are labeled, configurable training models. They do not claim an as-left oscilloscope capture, RF modem reverse engineering, or calibration against installed equipment. Site settings and control logic are not changed by model controls.

CAN timing is initialized from GEN1 parameter 3157 in the active site's compiled settings. Destin's `data/walmart-1362/settings.json` records GEN1/GEN2 CAN2 at 250 kBd, with CAN1 and CAN3 also at 250 kBd; LS6 settings also record 250 kBd. This establishes a 4 µs CAN bit period for the displayed Destin configuration. If unavailable, the physical view asks for a training rate instead of guessing. Manual rate edits affect only the scope model.

The site drawing `references/site/walmart-1362/Review-As Shipped/Drawings/E200V-A0002113 - Wireless Load Shed.pdf`, revision B dated 2020-10-19, identifies RIO900, 900 MHz antennas, DI-ESD-M and DO-ESD-R. The manufacturer RIO900 datasheet specifies the North American 902–928 MHz band, 1 mW–1 W transmit range and 9.6/115.2 kbit/s RF rates. It does not establish the installed channel, selected RF rate, receive power, proprietary modulation, packet format or hop sequence. Those remain unresolved site facts.

## Physical models

- **CAN:** nominal 5 V transceiver: 2.5 V recessive common mode and 3.5 V CAN-H / 1.5 V CAN-L dominant levels. CRC/stuffed frame bits determine transitions. A first-order edge with configurable 10–90% rise time, damped ringing and deterministic common-mode noise produces sampled analog voltages. Defaults: 100 ns assumed rise, zero ringing and zero noise. Idle settles to recessive voltage. These are teaching parameters, not recovered transceiver or cable measurements.
- **Modbus / Ethernet:** a 100BASE-TX training profile transforms captured application bytes through low-nibble-first 4B/5B, an 11-bit scrambler and MLT-3. It shows nominal ±1 V differential levels at 125 MBd with a 1 ns assumed edge time constant and adjustable pair noise. This is a payload segment with a deterministic scrambler seed, not a reconstruction of missing MAC/IP/TCP headers, Ethernet control symbols or the negotiated site PHY. The application-byte decoder remains available.
- **RF envelope:** modeled received bursts into matched 50 Ω. Assumed defaults: 915 MHz channel, 9.6 kbit/s, 0 dBm transmit power, 80 dB path loss, −110 dBm noise. Receiver power is transmit power minus loss; peak voltage is `sqrt(2 × 50 × 0.001 × 10^(dBm/10))`. The noise default does not claim RIO900 noise floor or sensitivity. Weak events add 25 dB training attenuation; retry events add a second burst separated by eight symbol periods. The plot retains its nominal vertical range during weak events so attenuation is visible.
- **RF carrier / IF:** continuous-phase 2-FSK with modulation index 0.5 is an explicit teaching assumption. A sixteen-bit alternating training preamble and eight-bit state/point byte drive the model; these are not RIO900 over-air bytes. Carrier view resolves the selected carrier at 1–8 ns/div and opens inside the burst. IF view mixes down to twice the symbol rate without rescaling physical RF voltage. Deterministic multitone noise provides stable held acquisitions. Envelope view avoids drawing an aliased 900 MHz carrier at a millisecond timebase. No undocumented hopping sequence is invented.

RF Model… permits documented band, transmit-power and rate choices plus explicit path-loss/noise assumptions. Scope RSSI is a model result; site RSSI remains unresolved in the I/O status area. Missed-update events retain their simulator semantics; their cause is not automatically asserted to be attenuation. The visualization models do not feed new faults or measurements into protection, transfer, load sharing, the communications kernel or instructor clock. Kernel timestamps remain at millisecond resolution; waveform time is local to each modeled capture.

## Sources

- [PicoScope CAN decoding](https://www.picotech.com/library/knowledge-bases/oscilloscopes/can-bus-serial-protocol-decoding)
- [TI: What do CAN bus signals look like?](https://www.ti.com/document-viewer/lit/html/SSZTCN3)
- [TI DP83825I: 100BASE-TX transmit path](https://www.ti.com/lit/ds/symlink/dp83825i.pdf)
- [SCADALink RIO900 datasheet, rev. 1.1](https://www.scadalink.com/wp-content/uploads/SCADALink-RIO900-Datasheet_v2.pdf)

## Validation

After building, run `scripts/emulator/tests/test-comms-scope.ps1`. It checks CAN fields, captured Modbus byte round-trip, nominal physical levels, site baud rate, edge response, ringing, MLT-3 levels, dBm conversion, RF bursts/retries, weak attenuation, continuous FSK phase, carrier half-cycle timing, independent controls, animation, hold/resume/clear and timer cleanup. It renders both themes plus RF carrier, IF and contact-state views. Render fixtures are marked test captures and do not establish site evidence.
