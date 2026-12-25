# 06 · Shared-Memory Bus & Shared Peripheral Models

## 1. `XtShmBlock` Byte-Exact Layout (`native/qemu/xt-shm.h` ↔ `src/XtShmLink.cs`)

Magic: `0x4D485354` (`"TSHM"`), Version: `1`. Total mapped size: `4096 + 16 + 524288 = 528,400` bytes.
Compile-time `_Static_assert` checks enforce offsets `64`, `320`, `448`, and `4096`.

| Offset Range | Field / Group | Size | Direction | Notes |
| :--- | :--- | ---: | :--- | :--- |
| `0..11` | `magic`, `version`, `device_kind` | 12 B | Init | `DevP1=1`, `DevP2=2` |
| `12..23` | `host_seq`, `guest_seq`, `control_flags` | 12 B | Bidir | Bits: `PAUSE(0)`, `SHUTDOWN(1)`, `AC(2)`, `DI(3)`, `FB(4)`, `CAN(5)` |
| `24..47` | `host_sim_ms`, `guest_ms`, `guest_ac_frames` | 24 B | Bidir | `uint64_t` monotonic counters |
| `48..63` | `guest_state`, `reserved0[3]` | 16 B | G→H | `BOOTING(0)`, `RUNNING(1)`, `AC_READY(2)`, `STOPPED(3)`, `REBOOTING(4)` |
| `64..79` | `di_energized`, `di_known` | 16 B | H→G | `uint64_t` bitmasks (P1 uses 12 DIs, P2 uses 23 DIs) |
| `80..87` | `key_switches`, `ac_flags` | 8 B | H→G | Keypad matrix (3×6) + AC source presence flags |
| `88..155` | `gen_v_ln[3]`, `gen_i_sec[3]`, `gen_hz`, `gen_pf_angle_rad`, `mains_v_ln[3]`, `mains_hz`, `mains_phase_offset_rad`, `bus_v_ln[3]`, `bus_hz` | 68 B | H→G | RMS engineering inputs synthesized at 10 kHz inside guest host |
| `156..163` | `adc_counts_per_v_rms`, `adc_counts_per_a_sec_rms` | 8 B | Init | Nominal `24.4534707` counts/V RMS, `1503.98978` counts/A sec RMS |
| `164..223` | `ai_ma[4]`, `ai_known_mask`, `mpu_hz`, `ai_counts_per_ma`, `ai_raw[4]`, `ai_raw_mask`, `battery_volts`, `dplus_volts`, `aux_power_flags`, `mains_i_sec`, `mains_pf_angle_rad` | 60 B | H→G | Analog 4–20 mA, raw override, MPU Hz, battery/D+ (`99.45088` counts/V) |
| `320..367` | `gpio_dir[2]`, `gpio_dat[2]`, `exp_iodira/b[6]`, `exp_olata/b[6]`, `exp_init_mask` | 48 B | G→H | Raw MPC5125 GPIO + MCP23S17 shadow registers |
| `368..399` | `ro_bits`, `ro_valid_mask`, `gpt0_mode/counter/pwm`, `ao1_pwm_duty`, `ao2_dac_raw`, `ao_valid_mask` | 32 B | G→H | Decoded relays `R01..R12` + PWM AO1 + SPI DAC AO2 |
| `448..479` | `can_tx_head/tail`, `can_rx_head/tail`, `can_pad[4]` | 32 B | Bidir | SPSC lock-free ring indices (release/acquire ordering) |
| `480..1503` | `can_tx[64]` | 1,024 B | G→H | 16 bytes per `XtShmCanFrame` (`id`, `dlc`, `bus`, `flags`, `data[8]`) |
| `1504..2527` | `can_rx[64]` | 1,024 B | H→G | 16 bytes per `XtShmCanFrame` |
| `4096..4111` | `fb_seq`, `fb_width`, `fb_height`, `fb_format`, `fb_pad` | 16 B | G→H | `fb_format = 0x18310565` (RGB565 big-endian) |
| `4112..528399` | `fb_pixels[524288]` | 512 KiB | G→H | Dirty-tracked framebuffer pixels (320×240 active) |

## 2. 10 kHz AC Waveform Synthesis (`advance_dma_1ms`, L733–L859)

- Waits until guest programs MPC5125 eDMA channels 2 & 3 (`nbytes == 18`, `biter >= 100`, `saddr` = PSC2/PSC3 RX FIFO `0x800112fc` / `0x800113fc`).
- Transitions `guest_state` to `XT_SHM_STATE_AC_READY` once active.
- Generates **10 samples/ms (`dt = 100 µs` / 10 kHz)** using phase-locked rotation recurrence (`cos/sin` update without calling trig inside the inner loop).
- Channel 2 (PSC2 RX) lanes: `[1..3]` Gen V L1-L3, `[4..5]` Bus V L1-L2, `[6..8]` Mains V L1-L3.
- Channel 3 (PSC3 RX) lanes: `[1..3]` Gen I L1-L3, `[4]` Mains I, `[5]` Bus V L3.
- Big-endian 16-bit signed clamped samples written directly into guest DMA buffers; `citer` shadow updated at `0x15000 + ch*0x20 + 0x14`.

## 3. Relay & Analog Output Decoding (`shm_publish_outputs`, L570–L635)

| Output | Hardware Source | Bit / Mask |
| :--- | :--- | :--- |
| `R01..R05` | Expander 1 Port B bits `2..6` (`SetIO 0x0802..0x0806`) | `ro_bits` bits `0..4` |
| `R06..R09` | MPC5125 GPIO0 pins `18..21` (`0x2000 >> i`) | `ro_bits` bits `5..8` |
| `R10` | MPC5125 GPIO0 pin `27` (`0x00000010`) | `ro_bits` bit `9` |
| `R11` | MPC5125 GPIO0 pin `28` (`0x00000008`) | `ro_bits` bit `10` |
| `R12` | MPC5125 GPIO1 pin `14` (`0x00020000`) | `ro_bits` bit `11` |
| `AO1` | GPT0 PWM mode (`(gpt_mode[0] & 7) == 3`) | `ao1_pwm_duty` (`width / count`), `ao_valid_mask` bit `0` |
| `AO2` | PSC5 16-bit SPI select `0x00100000` | `ao2_dac_raw`, `ao_valid_mask` bit `1` |

## 4. Shared MPC5125 PSC Model (`native/qemu/xt-psc.h` & `xt-psc.c`)

Shared verbatim by QEMU LLE and `xt_hle_host.exe` (286 lines):
- `xt_psc_reset(XtPsc *s)` — clears state, sets TX/RX FIFO status `0x80`.
- `xt_psc_write(XtPsc *s, offset, size, value)` — handles `mr1/2`, `csr`, `acr`, `imr`, `ctur/ctlr`, `ccr`, `sicr`, FIFO alarm/imr/isr/size/command/data (`0xbc`).
- `xt_psc_read(XtPsc *s, offset, size, *value)` — reads status/ISR/IMR/count/size and RX FIFO (`0xfc`).
- `xt_psc_transfer(XtPsc *s, XtExchange, opaque)` — supports 8/16/24/32-bit SPI modes (mode 7 = right-aligned 24-bit per MPC5125RM table 25-29), optional `rtc_eof_tracking`.
- `xt_psc_eof_head(s, *eof, *access)` — exposes EOF metadata for head TX byte.
- `xt_result_name(XtResult)` — string formatter for `XT_OK`..`XT_DISABLED`.

## 5. Shared MCP23S17 GPIO Expander (`native/qemu/xt-gpioexp.h`, 52 lines)

- `xt_gpioexp_select(port, gpio)` — maps PSC5 CS lines to expanders `0`, `1`, `4` and PSC0 CS lines to expanders `2`, `3`, `5`.
- `xt_gpioexp_address(s, addr)` — supports both `BANK=0` and `BANK=1` (`IOCON` bit 7).
- `xt_gpioexp_read(s, r)` — computes `GPIOA/GPIOB` (regs `18/19`) using `pins`, `known`, `IPOL`, `IODIR`, and `OLAT`.
- `xt_gpioexp_exchange(s, tx, bits, *rx)` — decodes 32-bit frames with opcodes `0x4E` (write) and `0x4F` (read), auto-initializes `IODIR=0xFF`, respects `SEQOP`.

## 6. Auxiliary ADC Serial Framing (`native/qemu/xt-auxiliary-adc-frame.h`, 23 lines)

- `xt_auxiliary_adc_frame(resolution, sample_available, sample, configuration_available, configuration, trailing_bits, *word)` — packs AD7682/AD7949 14- or 16-bit conversion sample followed by 14-bit readback config and trailing bits. Rejects unavailable inputs or malformed bounds cleanly.
