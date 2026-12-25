# Original P2 RTC and RTOS resynchronization

The captured P2 application contains both RTC-to-OS and OS-to-RTC correction paths. This is a bounded original-code proof, not an observed branch under the new RTC contract. No controller code, date, guest memory, device behavior or instructor timing was changed for this inquiry.

`scripts/emulator/xt/inspect-p2-rtc-resynchronization.py` verifies the complete captured application and kernel identities, eight selected original application functions, fourteen original linked kernel functions, exact native application relocations/import targets and two original conversion tables. It rereads only 6,174 bytes of the earlier independently hashed 128 MiB RAM snapshot. Nonrelocated application bytes and complete linked kernel bytes must agree; the two declared 255-byte table objects must agree byte for byte. The first and second reports are preserved. The final report is `artifacts/xt-research/qemu/profiles/p2-rtc-resynchronization-source-third/result.json`, SHA-256 `a8b02fb6735b79b2babd48d8cd3b57f7085b0af2e048512ea96f1c1c2f8b8102`.

The application SHA-256 is `baff2fe04b8cf173ea73259c9486389ad08e5d5e05ef3d15af87f25bf4994f13`; the kernel SHA-256 is `2770fbc023cfc6e6e233a084a0474f2dc06a885362980b300cc5239ceb126f3d`. These are source and prior-binding evidence. The snapshot's flag values do not establish a later enabled runtime's direction, task period or calendar freshness.

## Recurring caller and direction

`ttytask`, original text offset `0027e2c4`, native `036eb2e4`, is a recurring service task. The captured application has no other relocation reference to either resynchronization routine. After its application-initialization wait and a requested 4,000 ms delay, the loop at original `0027e408` calls `WGOS_SleepMillisec(400)` at `0027e418`. The same loop also handles control parameters, EE update requests, I/O locking, restart and other maintenance work. Its requested delay is not a fixed 400 ms sampling period: scheduler delays, intervening work and integer tick quantization also contribute.

The complete original `WGOS_SleepMillisec` at `00272aa0` calls the actual kernel `sysClkRateGet` at `002102bc`, multiplies milliseconds by the returned rate, divides the low unsigned 32-bit product by 1,000 and calls `taskDelay` at `0063ed34` with at least one tick. It does not imply a measured tick rate or a shared instructor clock.

At original `0027e490`, the task calls kernel `WGgetTimeSyncState`, native target `00218400`. That getter returns Boolean `(TimeHasBeenChangedBySync == 1)`, reading the original four-byte kernel object at `0068a538`. State 1 selects `resync_rtc_using_systime`; otherwise the task calls `resync_systime_using_rtc`. After OS-to-RTC returns 0, the task calls `WGsetTimeSyncState(0)` at original `0027e5ac`. A nonzero result leaves the direction flag pending for a later loop. The original setter accepts 0 and 1, stores them and returns 0; other arguments return −1. This inquiry does not establish every external producer of that flag.

## Calendar consumed by RTC-to-OS correction

`resync_systime_using_rtc`, original `002a4304`, native `03711324`, calls `DEVICE_RTC_GetTime` with an eight-byte output at its own `SP+08`. That getter converts the cached `readDateTime_buff`; it does not perform a new SPI transfer or report a cached-buffer age/status. The existing independent query and gap-copy chain remains the proof required for fresh input. The getter uses the original `BCDToDecimal` table at native `037dbe80`.

| Returned byte | Original input mask | Use in resynchronization |
| --- | --- | --- |
| 0: hundredths | Full byte | Ignored; target `timespec.tv_nsec` is 0 |
| 1: seconds | `7f` | `tm_sec` |
| 2: minutes | `7f` | `tm_min` |
| 3: hours | `3f` | `tm_hour`; this path performs no separate 12-hour/PM conversion |
| 4: weekday | `07` | `tm_wday = returned weekday − 1` |
| 5: date | `3f` | `tm_mday` |
| 6: month | `1f` | `tm_mon = returned month − 1`; the source century bit is discarded |
| 7: year | Full byte | `tm_year = returned year + 100` |

The application builds the 36-byte `tm` at `SP+18`, sets `tm_isdst=0`, then calls actual kernel `mktime` at `00380d6c`. That kernel normalizes calendar fields with `__tmValidate`, computes epoch seconds with integer day/hour/minute arithmetic, recomputes weekday and year-day, and uses its original timezone configuration. The input weekday does not determine the numeric epoch. No host timezone or UTC policy is inferred here. Calendar dates before 1970 return −1. The application does not check that result or validate the decoded calendar beforehand.

The first `time(NULL)` result is saved in `r30`. Actual kernel `time`, target `00381ba8`, calls `clock_gettime(0, ...)` and returns seconds, or −1 on error. The application checks this first error. It computes a 32-bit difference between `mktime`'s result and those system seconds, calls original `abs` at `0037ea84`, and compares its signed result with `003c` at original `002a43f8`. A difference of **60 seconds or less is left unchanged**. Only a signed absolute difference greater than 60 proceeds. There is no elapsed-rate estimate or gradual adjustment. The original arithmetic has no overflow guard; original `abs(INT32_MIN)` remains `80000000`, which takes the signed less-than-or-equal branch.

Before correction, it calls `time(NULL)` again at `002a440c` and requires the new result to equal the first saved second. A rollover during calculation skips the attempt; a later loop can retry. When equal, it calls `clock_settime(0, SP+10)` at `002a44ac`, passing the converted RTC seconds and zero nanoseconds. The actual target is kernel `0051a168`; its CLOCK_REALTIME path sets the original clock offset/basis. The application **does not inspect the clock-set return** and can print its debug success text regardless of that result. A debug message alone therefore cannot prove that the clock changed.

## OS-to-RTC correction

`resync_rtc_using_systime`, original `002a44ec`, native `0371150c`, calls `time(NULL)` and checks −1. It calls actual `localtime_r` at `00380aa8` into its 36-byte `tm` at `SP+0c`; the returned pointer is not checked. It calls `RTC_SetTimeDate` with hundredths **0**, local seconds/minutes/hours/date, weekday plus one, month plus one and `tm_year` modulo 100. The field arguments are reduced to bytes by the original instructions. This policy does not preserve the fractional phase of the source OS time.

`RTC_SetTimeDate`, original `00241ad4`, packs those eight arguments, calls `DEVICE_RTC_SetTimeDate`, and requests sequence command `0b` with value 1 on `Sequence_PCB1`. The device routine uses the original `DecimalToBCD` object at native `037dbf80` (exact object SHA-256 `210ae3a7000712dbbccb0a426b78326cc0076a3f1b7920e4d90b9856a3ab2cfd`). Its entries 0 through 99 match decimal-to-BCD encoding. It writes eight encoded bytes to the second half of `readDateTime_buff`; the separately proved gap-copy/sequence path constructs the wire frame. There is no input-range check, and each declared conversion object is only 255 bytes: index 255 is outside that object and is not treated as a defined conversion.

The resynchronizer ignores `RTC_SetTimeDate`'s actual return. It reads system time again; −1 returns −2, a changed second returns −1, and an unchanged second returns 0. The initial time error also returns −2. Consequently its 0 means the request path was attempted without the two OS reads crossing a second; it does not establish completed SPI transfer or acknowledged physical calendar writes. `ttytask` clears the direction flag on that 0, even though the request return was ignored.

## Minimal additional native observation

The frozen initial contract-consumption gate remains separate. It observes original boot/application clients receiving a labelled synthetic calendar. The following future read-only checkpoints would establish the recurring policy's actual input, direction and outcome without using PC ownership to route physical responses. Original offsets below are added to the separately verified native text base `0346d020`.

| Original checkpoint, before listed instruction | Exact raw observation |
| --- | --- |
| `0027e494` (`cmpwi r3,1`) | Direction getter `r3`, task `SP`, raw four-byte flag at `0068a538` |
| `002a4308` (after retired `stwu −60`) | RTC-to-OS frame and caller LR; original caller return is `0027e4ac + base` |
| `002a4338` (after GetTime) | Actual decoded eight bytes at owned `SP+08`, raw returned pointer |
| `002a434c` (after first time) | Actual first seconds/error in `r3` |
| `002a43e0` (after mktime) | Actual result in `r3`, normalized 36-byte `tm` at owned `SP+18` |
| `002a43f8` (threshold compare) | Actual `abs` result `r3`, saved first seconds `r30`, converted seconds `r31`, CR7 before/after compare |
| `002a4410` (same-second compare) | Actual second time/error `r3`, first `r30`, target eight-byte timespec at owned `SP+10` |
| `002a44ac`, `002a44b0` (clock call/return) | Actual clock id, timespec pointer/bytes, and unmodified raw return before the ignored-result path |
| `002a44f0` (after retired `stwu −50`) | OS-to-RTC frame and caller LR; original caller return is `0027e598 + base` |
| `002a4510`, `002a4534` | Actual first time/error, actual localtime return and 36-byte `tm` at owned `SP+0c` |
| `002a4594`, `002a4598` | Actual eight register arguments `r3..r10`, actual RTC request return before it is overwritten |
| `002a45a4`, `002a45fc` | Actual second time/error, saved first seconds at owned `SP+08`, raw function result |
| `0027e598`, `0027e5ac` | Actual resync return, taken clear decision and actual flag-clear argument |

Any implementation should validate complete original function anchors/import bindings, retain an exact bounded outer task/call stack, exclude pre-prologue memory retry observations, capture raw returns before overwrites, and explicitly fail incomplete/overflowed owned chains. A small first-iteration cap can establish the normal recurring path; a separate explicit test input is required to establish correction or OS-to-RTC behavior. Reading a prior final RAM flag does not replace observing those decisions.

Instructor pause/reset/calendar binding must account for both original directions and the cached input. The model's monotonic elapsed clock and the controller's original CLOCK_REALTIME correction must be observed together before adding a shared calendar protocol. A process restart, physical RTC fitment, timezone, exact divider phase, RTC disk persistence and site parity remain outside this proof.
