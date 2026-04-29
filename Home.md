# sun60iw2-upstream Wiki

This wiki mirrors the active A733 / Orange Pi 4 Pro porting notes.

## Current Snapshot

- SD media boots to a BusyBox userspace shell
- Thermal zones are live under `/sys/class/thermal`
- The main repo holds the code; this wiki holds the organized docs
- USB 2.0 Host (EHCI/OHCI) is **working** on hardware
- Ethernet (GMAC0) was **abandoned** due to boot hangs
- Hardware validation is still in progress for eMMC, SDIO, and display

## Pages

- [Status](Status)
- [Hardware](Hardware)
- [Development](Development)
- [Building](Building)
- [Testing](Testing)
- [Upstreaming](Upstreaming)
- [Generators](Generators)
- [Pinmux Generator Design](Pinmux-Generator-Design)

## Notes

- Use the `update-sd-boot.sh` helper from the main repo to refresh the SD boot partition.
- See [Testing](Testing) for the current boot log and validation checklist.
