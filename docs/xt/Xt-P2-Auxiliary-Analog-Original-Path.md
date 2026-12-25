# Original P2 auxiliary analog acquisition

The original P2 software has auxiliary acquisition through PSC indices 5 and 0 in addition to the existing 18-word AC path on PSC indices 2 and 3. That is a concrete missing acquisition family. A physical AI3 or fuel mapper is still unavailable: the current linked input object, executing board variant and converter response timing have not been observed under the accepted owned transport. No additional MMIO endpoint or engineering conversion has been enabled.

The exact source is the captured `HD1/Woodward/Applications/EG3500XTP2.out`, SHA-256 `baff2fe04b8cf173ea73259c9486389ad08e5d5e05ef3d15af87f25bf4994f13`, under `secure/artifacts/xt-research/8440-2088-p2-ftp-20260927/files`. Kernel identity remains `OS/System/vxWorks`, `2770fbc023cfc6e6e233a084a0474f2dc06a885362980b300cc5239ceb126f3d`. The bounded tools inherit those complete identities from the frozen original AC-path proof and retain every newly read original span and its hash. They do not rescan the whole application or RAM, launch a guest, write settings or publish plant time.

## Preserve the configured alias

The selected `data/publix/208-ltp.json` comes from `8440-2088-J 208V REV11 Publix  ( STANDARD )2-15.wset`. Parameter 8897, `AM Engine fuel level`, selects `06.03 Analog input 3`, then `10.02 ONE`, two `02.01 LM FALSE` inputs, offset 0, filter 5 and Pass through. In that same export AI3 is named Mains Real Power, uses Linear and 0–20mA, and has sender endpoints 4/20 with display endpoints 114.4/−1064.2 kW. These values are preserved as evidence of a configured alias/conflict; they do not justify assigning another fuel channel or changing the CD-defined wiring.

The original service also returned this fuel structure exactly. `p2-guest-managers-first/result.json`, SHA-256 `7332d011cdeb854dbda4b7c42b8434471472318fed0d732c88ae4e4bc7d235b7`, returns the saved fourteen bytes `025b03ea00c900c9000000000500`. The separate complete read-only reboot survey, `p2-sync-trace-complete-readonly-settings/result.json`, SHA-256 `e040e64dd4e6b55dfb8676cc7ae2101f809f719c369668622c8966444e5ca5b1`, matches this structure, the AI3 description and the stated scalar endpoints with exact original SDK payload bytes. These are historical observations from their recorded runtime and private saved image, rather than a new observation from the QMP cleanup/cache candidate.

## Original descriptor ownership

The original `_R10_TASK_64` reads a fourteen-byte length and payload pointer from `StructData` offsets `0x6f8` and `0x6fc`. Its pointer relocation resolves to the original payload `025b03ea00c900c9000000000500`. `Buffer2AnalogmanType` is exactly `mr r3,r4; blr`: it returns that raw payload pointer and creates no scratch descriptor. The task retains the returned pointer in `r29`, reads its first big-endian halfword, and calls `AnalogInput` against `AnalogListANALOGLIST_ANALOGLIST1`.

That first logical handle is `0x025b`, decimal 603. The original `AnalogInput` arithmetic selects group 6, remainder 3 and row 497, byte offset `0x1f10`, of a sixteen-byte list. The original stored row is at section 20 offset 282508; its output pointer relocates to `mr_r + 0x6ce0`. This logical list handle is distinct from the hardware group handles accepted by `DEVICE_AI_GetRaw`. The list output has selectable intermediary producers in the original application, so its relationship to a hardware raw handle must be traced rather than assumed.

## Original SPI requests and accepted responses

The complete original `PscModules` table has ten sixteen-byte rows. The AI1 configuration callbacks select row 5 (`0x80011500`, TX FIFO `0x80011580`, RX FIFO `0x800115c0`); AI2 selects row 0 (`0x80011000`, `0x80011080`, `0x800110c0`). `Device_AI_1` and `Device_AI_2` retain original configuration/read callback pointers. Request words come from the stored `frame_for_channel` or `frame_for_channel_ADS816x` tables according to the executing `PCB1_ADS816x_in_use`/`PCB2_ADS816x_in_use` flags. Their original initialization is zero; their current values are not established here.

Each receive callback requests four bytes from the selected PSC, checks the read result and response tag, derives the response-owned channel, and stages a sample. The following table records the original consumer's acceptance/extraction, not a fitted converter model or an assumed correspondence between the current request and response:

| Consumer | PSC index | Required masked tag | Channel expression | Sample expression | Staging destination |
| --- | --- | --- | --- | --- | --- |
| AI1 original legacy | 5 | `(word & 0xf1fc) == 0xf1c0` | `(word >> 9) & 3` | `word >> 16` | auxiliary base + `0x60 + 2*channel` |
| AI2 original legacy | 0 | `(word & 0x3c7f0) == 0x3c700` | `(word >> 11) & 7` | `word >> 18` | base + `0x50 + 2*channel` |
| AI1 ADS816x | 5 | `(word & 0xc700) == 0x4100` | `(word >> 12) & 3` | `word >> 16` | base + `0x60 + 2*channel` |
| AI2 ADS816x | 0 | `(word & 0x8700) == 0x100` | `(word >> 12) & 7` | `word >> 18` | base + `0x50 + 2*channel` |

`DEVICE_AI_MoveDataGapSequence` copies eight bytes from staging `+0x60` to raw group `0x100`, and sixteen bytes from `+0x50` to group `0x200`. `DEVICE_AI_GetRaw` admits group `0x100` channels 0–3 and group `0x200` channels 0–7. Original input processing selects formula/mode tables and uses the original calibration fields. This proves the software buffer path; it does not prove that configured logical AI3 currently uses raw handle `0x0102`, or establish a terminal-to-current conversion.

## Evidence and next observation

All paths below are within `artifacts/xt-research/qemu/profiles`; the adjacent disassembly files retain complete original bytes and relocation targets for the stated bounded spans.

| Record | SHA-256 |
| --- | --- |
| `p2-auxiliary-analog-original-path-agent-first/result.json` | `dce2d11ef632ed54c7f4390e139fc51ccd1e106f69357040d5509809a853a88a` |
| `p2-auxiliary-analog-device-path-agent-first/result.json` | `44a1d7c014d02512e3c78a9dbcca8e1d45355f665783f9ef5527bec936424248` |
| `p2-auxiliary-analog-configured-path-agent-first/result.json` | `9d1167baef695a5d7b87235a6f6d5870028f445dba4c4b5ec274ef4c9b5fcf80` |
| `p2-auxiliary-analog-endpoint-path-agent-first/result.json` | `1852677519f4173bf5ae1962ed0a466ece3b95175ca53d530532aaf555ecf81a` |
| `p2-auxiliary-analog-response-protocol-agent-first/result.json` | `f222588044dc5b7941e728a22af8d951582bae827abfb3274ddd79b3767c06dd` |

The next diagnostic should verify current APP anchors under one owned guest lifetime, derive linked data/BSS/COMMON addresses from exact original relocation pairs, and read the board flags, sequence descriptors, input object mode/handle, list output ownership and raw/staging buffers at stopped boundaries. A bounded PSC0/PSC5 transfer trace must then retain TX/RX order and cadence to establish the actual response pipeline. Fitted converter identity, terminal/card/channel/polarity, reference/front-end transfer and calibration remain explicit evidence gaps. No gain fitting or convenient reuse of the 18 AC words fills them.
