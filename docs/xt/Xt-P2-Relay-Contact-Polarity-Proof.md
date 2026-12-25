# P2 final relay state and contact activation

The original P2 application and the local P2 manufacturer manual establish the intended relay/contact activation meaning for R04 and R06–R09. They do not establish measured coil voltage, contact feedback, or the electrical role of GPIO31.

The bounded proof is `artifacts/xt-research/qemu/profiles/p2-relay-contact-polarity-proof-first/result.json`, SHA256 `a5e46031e7117e81304c714afc9de86a2c7db17868320acd097c366b5c3482b8`. `scripts/emulator/xt/analysis/audit-p2-relay-contact-polarity.py` verifies the selected complete functions and caller spans against the exact original ELF section11 bytes, with application SHA256 `baff2fe04b8cf173ea73259c9486389ad08e5d5e05ef3d15af87f25bf4994f13`. It reuses the two frozen output-loop proofs and reads no new RAM. Four complete manual pages were extracted, rendered and visually inspected; both text and image hashes are retained.

Original `SetIO`, section11+`0x241c84`, tests instruction `74600100`, `andis. r0,r3,0x100`. That is descriptor mask `0x01000000`, not the low-byte device-class bit `0x0100`. Only when that high descriptor bit is set does the original code use `cntlzw`/shift to swap zero and nonzero truth. All five final relay descriptors omit the inversion bit:

| Final relay state | Original descriptor | Actual raw output route | N.O. / common terminals |
| --- | --- | --- | --- |
| 13.04 / SID10983 / R04 | 00000805 | Expander1 PortB bit5 | 45 / 46 |
| 13.06 / SID10985 / R06 | 00160112 | GPIO18, DATA mask2000 | 50 / 49 |
| 13.07 / SID10986 / R07 | 00170113 | GPIO19, DATA mask1000 | 52 / 51 |
| 13.08 / SID10987 / R08 | 00180114 | GPIO20, DATA mask0800 | 54 / 53 |
| 13.09 / SID10988 / R09 | 00000115 | GPIO21, DATA mask0400 | 56 / 55 |

The upper descriptor values 16/17/18 select pad configuration; they do not set the inversion bit. The original scheduler passes the low byte of the final cached output to `SetIO`. R04's original gather path passes the final byte at `mr_b+b233`. There is no additional Boolean inversion in these final call spans. `GPIOSetPad` ORs the selected MSB-numbered bit into DATA; `GPIOClearPad` clears it with `andc`. The expander staging routines likewise set with OR and clear with `andc`; actual accepted SPI exchange remains the later output-latch boundary. Raw direction and pad state must still accompany a latch report.

The local `references/manuals/woodward-p2-N.pdf`, B37581, copyright2025, supplies generic P2 behavior. Pages120–121 identify PCB1 as identical across the easYgen-3000XT family and list these output contacts as FormA N.O./common pairs. Visual review confirms the common46 cell spans R02/R03/R04. Pages1320–1321 call Group13 the discrete outputs' physical state and define TRUE as an energized relay/transistor. The original captured SID binds the exact 13.04/13.06–13.09 names to the final Boolean states in this table, separately from their raw/timed LogicsManager values.

Together these facts support this functional contract: under functioning output circuitry, a final true/nonzero output requests relay energization and closes the listed normally open contact to its common; false/zero clears that request and releases the contact. This follows the manufacturer output contract and the original software encoding. It is not a GPIO voltage-to-coil measurement or proof that the contact actually moved.

The REV5 CD still defines each site's external circuit and sequence: R04→CR1 start/run, R06→CR2 GCB close, R07→CR3 GCB trip, R08→CR4 MCB close, R09→CR5 MCB trip. The later-document review in `Publix-Later-Commissioning-Evidence.md` remains applicable; this generic manufacturer mapping changes no CD sequence or site settings and is not a later site override. In particular, a breaker-open/close operating setting must not be reapplied as a second inversion after the firmware has produced its final physical-state value.

GPIO31/BoostCounter's physical role, output-supply failure behavior, coil faults, welded/open contacts, operating/release delays and bounce remain unavailable. No value or fault behavior is inferred for them. This investigation changes no model, plant, settings or shipping source.

A bounded next check can correlate actual ordered raw output events with original Toolkit reads of SID10983/10985/10986/10987/10988, retaining accepted direction/pad/expander state and the final source frames. Agreement would validate the emulator's final latch transport and OEM intended activation mapping. It would not establish the missing board electronics or measured physical contact behavior.
