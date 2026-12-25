# 0.61 repair record

27 September 2026. Scores unchanged: Woodward 70.50, Beckwith 77.25.

Each easYgen now boots the captured OS that matches its application, and the open device's settings file is kept with that pair.

- Publix `EG3500XTP2 2.15-0_53419` uses OS 1.10-5 build 48186 from the 8440-2088 filesystem capture and `EG3500XTP2.out` from the same capture.
- Walmart 1362 and 5809 easYgen `EG3500XTP1 2.15-0_53422` use OS 1.10-4 build 43344 from the 8440-2085 capture. That file is unchanged across the bench update from application 1.16-0_42732 to 2.17-0_54725. The 2.15 USB package contains `EG3500XTP1.out` and no `vxWorks` image, so the application comes from that package and the OS comes from the P1 capture.
- LS-6 `LS612XTP1 2.11-0_51650`, Beckwith, and Publix Old G30 firmware 5.90 stay without an easYgen kernel.
- The captured P1 boot ROM in `artifacts/xt-research/bootloaders/P1-43344/boot-package.zip` is executed for every P1 OS with hash `b8262749…`. The captured P2 boot ROM in `artifacts/xt-research/bootloaders/P2-48186/boot-package.zip` is executed for the P2 OS with hash `2770fbc0…`. Each image's own instructions place it at `0x01000000`, enter at `0x01000100`, and set the stack to `0x30008000`. The 0.62-exp startup test continues past that entry: the DMA status bit is cleared, the captured NVRAM boot line is copied, and the ROM then waits on a serial-port register that reads zero. The matching vxWorks image is resident at its ELF address and is not reached. The application is not placed. The settings file is hashed with the boot and is not applied inside the CPU. Scores stay 70.50 and 77.25: a boot trace is not a comparison against the physical controller, and the controller has not finished starting.

The running window and diagnostics console do not describe this path. Protection pickups and transfer timers are unchanged.

Version is 0.61 in `scripts/build-version.txt`, both parity ledgers, the three pack manifests, README, About, and the handoff.
