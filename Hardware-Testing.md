# Hardware testing with your own board

Anyone with an Orange Pi 4 Pro, a microSD card, a stable power supply, and
a USB-to-UART adapter can run the hardware tiers for this port — no access
to the owner's workstation or SD card is required.

- [Hardware test kit release](https://github.com/GrecAndrei/sun60iw2-upstream/releases/tag/hw-test-kit-20261212) — hash-verified proven 7.1.3 control boot set (rollback reference) and the sealed 7.2.9 candidate payload.
- [Hardware testing guide](https://github.com/GrecAndrei/sun60iw2-upstream/blob/wip/a733-powervr-offline/docs/guides/hardware-testing.md) — equipment, official vendor-image bootstrap, control boot, candidate trial, rollback, and evidence requirements.

Tiers:

- **Static (no board):** layout/factory/readiness checks, patch replay, skeleton compiles. State "not tested on hardware" in your PR.
- **Tier A (kernel boot):** vendor-image control boot, proven boot set, candidate boot with UART/watchdog/USB/SDIO checks and rollback verification.
- **Tier B (full runtime):** guarded OTA flow and AIC8800/Wi-Fi runtime checks on the Arch Linux ARM rootfs.

Every hardware claim needs the exact Image/DTB SHA-256 and a captured UART
log for your board; a rebuild does not inherit another payload's evidence.
