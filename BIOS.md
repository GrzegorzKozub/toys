# BIOS

Player motherboard firmware update: Asus ROG Strix B850-I Gaming WiFi from BIOS 1402 (AGESA 1.2.7.0, 2025-12-03) to 1805 (AGESA 1.3.0.1d, 2026-10-16), researched on 2026-12-21.

## Versions

| Version | Date | Status | Notes |
| --- | --- | --- | --- |
| 1402 | 2025-12-03 | stable, installed | AGESA 1.2.7.0, can't roll back below it |
| 1627 | 2026-02-11 | stable | AGESA Pre1.3.0.0 for better security, JEDEC memory compatibility |
| 1644 | 2026-03-23 | stable | AGESA 1.3.0.0a, DDR5 training margin, boot failure and BitLocker recovery prompt fixes |
| 1654 | 2026-04-27 | stable | AGESA 1.3.0.1, 9950X3D2 support, can't roll back below it |
| 1681 | 2026-06-22 | stable | AGESA 1.3.0.1b, EXPO ULL memory profiles |
| 1686 | 2026-07-02 | beta | AGESA 1.3.0.1b Patch A, TSME |
| 1805 | 2026-10-16 | stable, latest | AGESA 1.3.0.1d, memory performance and stability, CXMT memory |
| 1817 | 2026-12-10 | beta | AGESA 1.3.0.1f Patch A, new memory training method |

## Benefits

- Security fixes, none of them remotely exploitable (all need code already running on the PC)
  - fTPM flaws CVE-2026-6726 and CVE-2026-6727 (CVSS 8.5 and 8.3): forged TPM keys and attestation, fixed from AGESA 1.3.0.1b
  - Phoenix DDR5 Rowhammer CVE-2025-6202 (AMD-SB-7048): affects SK hynix DIMMs made 2021-2024, likely this kit; mitigated by the Mixed refresh mode
  - unspecified security vulnerability mitigation in AGESA 1.3.0.1d
  - Transient Scheduler Attacks in SMM (AMD-SB-7072, CVE-2026-18448) are fixed only from AGESA 1.3.0.1e, so only in the 1817 beta
- Memory: better training and stability, including 2x32 GB dual-rank kits and DDR5-6400+ 1:1 (unofficial 1.3.0.1d notes), boot failure fixes for some Ryzen 9000 systems
- CPU: SMU firmware meeting voltage needs better on load changes, improving Curve Optimizer stability at idle and partial load and reducing random restarts from aggressive negative offsets (unofficial 1.3.0.1d notes)
- Support for 9950X3D2 and EXPO Ultra Low Latency profiles (not useful here)
- No gaming performance gain found for AGESA 1.3.0.x; the last one that helped dual CCD Ryzen 9000 was 1.2.0.2 in 2024
- No evidence it helps ACPI.sys DPC latency on AM5 desktops; the Asus ACPI.sys fixes from December 2025 were for ROG laptops

## Risks

- Bank Refresh Mode default changes from Normal to Mixed (from AGESA 1.2.8.0)
  - security change, not a bug, so newer versions don't revert it
  - brings tRFC2 and tRFCsb into play, using the kit's SPD values since refresh settings are on Auto; some kits ship with wrong tRFCsb
  - symptoms: crashes, stutters, memory training failures, hanging on restart
  - fix: Bank Refresh Mode to Normal, giving up the Phoenix mitigation; works for most, one user couldn't boot Windows on Normal
  - performance difference between Mixed and Normal is small and workload dependent; an 8.4% loss claim is a single unbenchmarked post
- 9950X3D on Asus boards crashing after a fixed number of DRAM refreshes (about 6 or 12 hours depending on mode and tREFI) on AGESA 1.3.0.1b Patch A with Mixed mode, same setup stable on MSI; disputed (one faulty stick found), unresolved, not reported fixed in 1.3.0.1d
- Cold boot Memory Instability errors with 64 GB (2x32 GB) G.Skill 6000 EXPO kits on AGESA 1.3.0.0+ (Asus X670E-A, 9800X3D), not fixed by Normal mode, fixed only by going back to AGESA 1.2.7.0, not confirmed fixed later
- Warm restart memory training failures with any manual DRAM VDD or VDDQ on AGESA 1.3.0.0a (Asus X670E-A, 9800X3D, 2x32 GB), fixed by DIMM Fit or Auto voltages
- About 45 s boots on Asus with AGESA 1.3.0.1x, fixed by enabling Memory Context Restore and Power Down Enable in both Ai Tweaker and AMD CBS > UMC Common Options
- Idle and low load freezes on 9950X3D (Asus X870E-H, early 2026 beta), suspected V-Cache power management with deep C-states; also reported with negative Curve Optimizer
- Saved profiles from 16xx and older don't restore properly on 18xx: settings set wrong or blank, instability and hanging on restart
- No rollback to 1402; after updating, the oldest available version is 1654
- AGESA 1.2.8.0 boot failures (MSI, December 2025) from too low tRFC2 or tRFCsb, superseded
- AGESA 1.2.7.0 itself broke EXPO or booting for some (including an Asus ROG Strix X870-I on 1402); already passed here
- 1817 beta (AGESA 1.3.0.1f Patch A): random freezes and failed 6400 1:1 boots on MSI until rolling back to 1.3.0.1b, restart instability during Asus beta testing, BSODs fixed by going back to AGESA 1.2.8.0
- Other reports on 18xx: on a B850M with 1805, holding the power button caused an instant restart and EZ Flash rebooted; SAM reported unsupported after sleep on 1816
- ECC UDIMMs limited to 5200 MT/s from AGESA 1.3.0.0 (not relevant, non-ECC kit)

## Success reports

- Asus X870-I on 1805: "seems to be chugging along nicely"
- Asus X870 on 1.3.0.1d: "all OK, RAM tune carried over no problem"
- 1805 clean after rolling back from 1816
- Asus board going from 1.2.0.3 to 1.2.7.0 with 4x16 GB at 5600 "just worked"
- No 9950X3D or B850-I specific reports either way

## Player settings affected

- Curve Optimizer per CCD (CCD 0 -25, CCD 1 -20), PBO Advanced, +50 MHz boost, scalar 10X, ECO Mode 65W: new SMU firmware may change stability, needs revalidation
- EXPO I DDR5-6000 28-36-36-96 1.40 V, 2x32 GB with Refresh Interval and Refresh Management on Auto: Mixed mode activates by itself
- DRAM VDD and VDDQ 1.40 V: appear to be EXPO values; if set manually, the warm restart training issue applies
- Memory Context Restore Auto and Power Down Enable Disabled: change both if boots get slow
- `player-bios.cmo` and `player-bios.cmos` from 1402: don't load them, enter settings manually from the README
- Secure Boot Mode Custom: reset to Standard with default keys, re-enroll custom keys if used
- Erase fTPM NV for factory reset Enabled: an fTPM reset loses its keys; BitLocker is off, so only the Windows Hello PIN needs setting up again
- Core tunings Configuration for gaming Level 2 and Medium Load Boostit: check they still exist
- Usage: capped at 120 FPS, GPU limited soulslikes and open world games, so no performance reason to update

## Recommendation

Stay on 1402 until there's a reason to update, or a 9950X3D with 2x32 GB on 1805 is reported working. When updating, use 1805, not the 1817 beta:

1. Write down all settings and confirm why Secure Boot is in Custom mode
2. Flash 1805 with EZ Flash from USB
3. Load defaults, enable EXPO I only, leave Bank Refresh Mode on Auto (Mixed)
4. Test several cold boots from fully off, a few warm restarts and an overnight memory test
5. If unstable, set Bank Refresh Mode to Normal and decide whether to accept losing the Phoenix mitigation
6. Enable PBO and Curve Optimizer, test per core with CoreCycler and idle for a few hours
7. Re-enter the remaining settings, then save new `player-bios.cmo`, `player-bios.cmos` and `player-bios.txt`

## Links

Firmware

- [Asus B850-I BIOS list](https://www.asus.com/us/supportonly/rog%20strix%20b850-i%20gaming%20wifi/helpdesk_bios/)
- [AGESA release table](https://en.wikipedia.org/wiki/AGESA)
- [AGESA 1.3.0.1d thread](https://www.techpowerup.com/forums/threads/am5-agesa-agesa-pi-1-3-0-1d-updated.352504/)
- [AGESA 1.3.0.1f Patch A thread](https://www.techpowerup.com/forums/threads/agesa-pi-1-3-0-1f-patch-a-updated.355493/)
- [X670 / X870 resource thread with 1805 notes](https://rog-forum.asus.com/t5/amd-600-series/x670-x870-resource-thread/td-p/901576/page/661)
- [AGESA 1.3.0.1f memory training](https://rog-forum.asus.com/t5/technologies-explained/new-amd-ddr5-memory-training-behaviour-arrives-with-agesa-1-3-0/ba-p/1171204)

Security

- [Asus fTPM BIOS updates](https://rog-forum.asus.com/t5/news-announcements/rog-released-bios-updates-for-am5-motherboards-to-address-recent/ta-p/1158090)
- [Asus expands fTPM fixes](https://www.guru3d.com/story/asus-expands-am4-and-am5-bios-updates-to-fix-amd-ftpm-security-vulnerabilities/)
- [Ryzen TPM vulnerabilities](https://videocardz.com/newz/amd-confirms-ryzen-tpm-vulnerabilities-asus-msi-and-gigabyte-already-have-fixes)
- [CVE-2025-6202 Phoenix](https://cvemon.intruder.io/cves/CVE-2025-6202)
- [AMD-SB-7072 Transient Scheduler Attacks](https://www.amd.com/en/resources/product-security/bulletin/amd-sb-7072.html)

Bank Refresh Mode

- [Asus important info on Bank Refresh Mode](https://rog-forum.asus.com/t5/amd-800-series/important-info-bank-refresh-mode/td-p/1143232)
- [Asus Bank Refresh Mode explained](https://rog-forum.asus.com/t5/technologies-explained/amd-am5-memory-refresh-update-bank-refresh-mode-explained/ba-p/1135076)
- [Refresh modes performance](https://www.noobfeed.com/articles/ddr5-refresh-modes-am5-fgr)
- [Refresh mode by AGESA version](https://www.overclock.net/threads/amd-ddr5-oc-and-24-7-daily-memory-stability-thread.1800926/page-1799)
- [AGESA changed refresh mode, tRFC vs tRFC2](https://www.hwinfo.com/forum/threads/am5-agesa-changed-ram-refresh-mode-memory-timings-trfc-vs-trfc2.11097/)
- [Bank Refresh Mode beta BIOS discussion](https://forums.guru3d.com/threads/asus-am5-beta-bios-adds-agesa-pre-1-3-0-0-bank-refresh-mode.459241/page-2)
- [SPD with wrong tRFCsb](https://x.com/unikoshardware/status/2029464318782390366?lang=en)

Issues

- [9950X3D crashes at a fixed DRAM refresh count](https://rog-forum.asus.com/t5/gaming-motherboards/9950x3d-or-3d2-crashes-at-a-fixed-dram-refresh-count-evidence/td-p/1161990)
- [9950X3D crashes at a fixed DRAM refresh count, original thread](https://rog-forum.asus.com/t5/gaming-desktops/9950x3d-crashes-at-a-fixed-dram-refresh-count-not-a-fixed-time/td-p/1154098)
- [Cold boot memory instability on AGESA 1.3.0.0+](https://rog-forum.asus.com/t5/amd-600-series/cold-boot-memory-instability-memory-instability-error-on-x670e-a/td-p/1149965)
- [Manual DRAM VDD / VDDQ warm restart training failures](https://rog-forum.asus.com/t5/amd-600-series/rog-strix-x670e-a-9800x3d-bios-3603-agesa-1-3-0-0a-any-manual/td-p/1145464)
- [AGESA 1.3.0.0 cold boot instability](https://www.overclock.net/threads/agesa-1-3-0-0.1819247/)
- [Problems with BIOS 1804](https://rog-forum.asus.com/t5/amd-800-series/problems-with-bios-1804/td-p/1172798)
- [9950X3D idle freezes on X870E-H](https://rog-forum.asus.com/t5/amd-800-series/bug-report-system-freezes-at-idle-low-load-asus-x870e-h-ryzen-9/td-p/1141620)
- [9950X3D idle restarts](https://forum.level1techs.com/t/9950x3d-x870e-random-restarts-only-during-idle-completely-stable-while-gaming/249839)
- [9950X3D won't boot after BIOS update](https://evezone.evetech.co.za/build-lab/ryzen-9-9950x3d-build-wont-boot-after-a-bios-update-sa-fix-guide-for-2026)
- [AGESA 1.2.8.0 may prevent BIOS entry](https://www.techpowerup.com/343647/amd-agesa-v1-2-8-0-may-prevent-bios-entry-and-crash-systems)
- [AGESA 1.2.8.0 boot failures](https://www.guru3d.com/story/amd-agesa-1280-bios-update-might-be-causing-boot-failures-on-some-800series-boards/)
- [AGESA 1.2.8.0 boot failures discussion](https://forums.guru3d.com/threads/amd-agesa-1-2-8-0-bios-update-might-be-causing-boot-failures-on-some-800-series-boards.458633/)
- [Avoid AGESA 1.2.7.0](https://www.techpowerup.com/forums/threads/psa-avoid-1-2-7-0-am5-bios.344367/)
- [AGESA 1.3.0.0a targets boot failures](https://www.guru3d.com/story/asrock-am5-beta-bios-with-agesa-1300a-targets-boot-failures/)
- [ROG laptop ACPI.sys deep dive](https://github.com/Zephkek/Asus-ROG-Aml-Deep-Dive)
