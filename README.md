# Toys

Builds

## Player

Box

- AMD Ryzen 9 9950X3D
- Asus ROG Strix B850-I Gaming (BIOS 1402 AGESA 1.2.7.0)
- Asus TUF Gaming GeForce RTX 5090 32GB (silent BIOS)
- Corsair SF1000
- G.Skill Flare X5 64GB 6000MHz DDR5 CL30
- Jonsbo D32 Pro
- NCase M3 Grater Cosmic Orange
- Noctua NF-A12x15 PWM chromax.black.swap (x3)
- Noctua NF-A12x25 PWM chromax.black.swap (x2)
- Noctua NH-U12A chromax.black
- Samsung 9100 Pro 4TB (PCIe x4 32 GT/s @ x4 32 GT/s)
- Samsung 980 Pro 1TB (PCIe x4 16 GT/s @ x4 16 GT/s)
- [ ] Noctua NF-A12x15 PWM (x3)
- [ ] Noctua NF-A12x25 G2 PWM (x2)
- [ ] Noctua NH-D15 G2
- [ ] ~Asus ROG Strix X870-I Gaming~

Monitors

- Calibrite Display Plus HL
- MSI MPG 321URX

Keyboards

- WOBKEY Rainy 75 Non-flex Cut (Gateron Oil King)
- Wooting 60HE v2 (Lekker Tikken Medium)
- [ ] PMOKEY Wave 75 Pro
- [ ] Shortcut Studio Bridge 75 Plus
- [ ] WOBKEY Rainy 75 V2

Peripherals

- Fnatic x Lamzu Maya X 8K
- Hagibis MC40 / Qwiizlab ES40UR
- Orange Funbox 10
- WD Black SN7100 2TB (USB 3.2 Gen2x2 20 Gbps)
- WisdPi 10G Ethernet Adapter WP-UT9 (Realtek RTL8159)
- [ ] ~UniFi 10G Ethernet Adapter~
- ~UniFi 5G Ethernet Adapter~

Audio

- Edifier MR5
- FiiO FT1
- JCALLY JM20 Max (CS43131 DAC & SGM8262 OP AMP)
- KOSS Porta Pro Wireless
- Kiwi Ears Cadenza
- Schiit Magni Unity
- TRUTHEAR x Crinacle ZERO Red
- [ ] FiiO K13 R2R

Furniture

- DeltaHub Gaming Desk Mat (Black, Large)
- Ergotron LX Pro
- Kanto S6
- ~Kanto SE6~

### Airflow

- CPU cooler rear intake NH-U12A with NF-A12x25 (x2)
- Bottom case fans intake NF-A12x15 (x3)
- GPU fans bottom intake
- Top case fans exhaust NF-A12x25 (x2)

CPU cooler rear exhaust increases the CPU temperature under load by 5-10 °C.

### Firmware settings

- Ai Tweaker
  - Ai Overclock Tuner: EXPO I
  - Precision Boost Overdrive
    - Medium Load Boostit: Enabled
  - Core tunings Configuration for gaming: Level 2
- Advanced
  - SATA Configuration
    - SATA Controller(s): Disabled
  - Onboard Devices Configuration
    - Wi-Fi Controller: Disabled
    - Bluetooth Controller: Disabled
    - LED Lighting
      - When system is in working state: Stealth Mode
  - NB Configuration
    - Integrated Graphics: Disabled
  - AMD CBS
    - SMU Common Options
      - ECO Mode: Enabled
    - Global C-state Control: Enabled
  - AMD Overclocking
    - Precision Boost Overdrive
      - Precision Boost Overdrive: Advanced
      - PBO Limits: Motherboard
      - Precision Boost Overdrive Scalar Ctrl: Manual
      - Precision Boost Overdrive Scalar: 10X
      - CPU Boost Clock Override: Enabled (Positive)
      - Max CPU Boost Clock Override(+): 50
      - Curve Optimizer
        - Curve Optimizer: Per CCD
        - CCD 0 Curve Optimizer Sign: Negative
        - CCD 0 Curve Optimizer Magnitude: 25
        - CCD 1 Curve Optimizer Sign: Negative
        - CCD 1 Curve Optimizer Magnitude: 20
    - SoC/Uncore OC Mode: Enabled
    - ECO Mode: 65W
- Boot
  - Secure Boot
    - Secure Boot Mode: Custom
  - Boot Logo Display: Disabled
  - POST Report: 1 sec
- Tool
  - Full HD Setup: Enabled
  - ASUS MyHotkey
    - Hotkey F3: Boot from UEFI USB
    - Hotkey F4: Disabled
  - Auto Install ASUS Utilities
    - Auto Install ASUS Utilities: Disabled
- Q-Fan
  - CPU Fan
    - Q-Fan Source: CPU Package
    - Step Up: Level 5
    - Step Down: Level 5
    - Curve: 70°C 50%, 80°C 100%
  - Chasis Fan
    - Q-Fan Source: CPU Package
    - Step Up: Level 5
    - Step Down: Level 5
    - Curve: 70°C 50%, 80°C 100%
  - Extra Flow Fan
    - Q-Fan Source: CPU Package
    - Step Up: Level 5
    - Step Down: Level 5
    - Curve: 70°C 50%, 80°C 100%

Settings saved to `player-bios.cmo`, `player-bios.cmos` and `player-bios.txt` files.

Links

- [Motherboard firmware](https://rog.asus.com/motherboards/rog-strix/rog-strix-b850-i-gaming-wifi/helpdesk_bios/)
- [Realtek RTL8159 drivers](https://www.realtek.com/Download/List?cate_id=585)
- [Core tunings Configuration for gaming](https://www.reddit.com/r/Amd/comments/1h8siwi/comment/m0xt2nt/)

### CPU

Temperatures (°C) and benchmarks with Cinebench 2024.1.0 (pts) on Windows 11 24H2 26100.4946

- ~ECO Mode~ disabled: idle 51, gaming 66, benchmark 78, multi core 2405, single core 139
- ECO Mode 105 W: idle 51, gaming 66, benchmark 66, multi core 2236, single core 140
- ECO Mode 65 W: idle 51, gaming 62, benchmark 59, multi core 1768, single core 140

Temperatures (°C)

- idle: memory 40, motherboard 37, chipset 69
- gaming: memory 53, motherboard 44, chipset 80

Links

- [CPU overclocking & undervolting guide](https://skatterbencher.com/2025/03/11/skatterbencher-85-ryzen-9-9950x3d-overclocked-to-5900-mhz/)
- [AM5 Optimization Guide](https://www.techpowerup.com/forums/threads/guide-amd-am5-system-optimization.330322/)

### GPU

*RTX 5090* is undervolted by applying a 1000 MHz positive offset to the core frequency at the desired voltage and flattening the curve from there. Additionally, power limit can be applied.

In Afterburner curve editor, the core frequency was increased by 1000 MHz for the desired voltage. The apply button was hit. All points above the target frequency were selected while holding `Shift`. Any of the selected points was dragged down so that all of them dropped below the target frequency. The apply button was hit again. ~Memory clock was raised by 1000 MHz~.

Profiles, results and benchmarks with 3DMark 2.32.8426 Steel Nomad on Windows 11 24H2 26100.4946 and NVIDIA 581.08 with vertical sync disabled

1. Stock: 2680 MHz, 1005 mV, 600 W, core 74 °C, 14373 pts
2. 2835 Mhz @ 900 mV: 2505 MHz, 895 mV, 520 W, core 69 °C, 14086 pts
3. 2572 Mhz @ 875 mV: 2310 MHz, 870 mV, 445 W, core 65 °C, 13301 pts
4. 2242 Mhz @ 850 mV: 2025 MHz, 845 mV, 365 W, core 58 °C, 11940 pts (applied on startup)

Temperatures (°C)

- idle: core 37, memory 50
- gaming: core 60, memory 72

Links

- [Afterburner 4.6.6 Beta 5 for RTX 5000 series](https://forums.guru3d.com/threads/msi-afterburner-4-6-6-beta-5-for-nvidia-geforce-rtx-5000-series-cards.455155/)
- [5090FE Undervolt guide - better than stock at 450w](https://www.reddit.com/r/nvidia/comments/1jaz2yq/5090fe_undervolt_guide_better_than_stock_at_450w/)
- [RTX 5090 FE undervolt results](https://www.reddit.com/r/nvidia/comments/1isi8ir/rtx_5090_fe_undervolt_results/)
- [TUF Gaming 5090 Undervolt/Overclock Guide/Results](https://www.reddit.com/r/overclocking/comments/1jjlyix/tuf_gaming_5090_undervoltoverclock_guideresults/)

### Disks

- 4 TB
  - 4 GB EFI
  - 256 GB Windows
  - 776 GB
    - 8 GB swap
    - 256 GB `/`
    - 512 GB `/run/media/greg/data`
  - 1 TB Data
  - 1 TB Games
  - 641 GB `/run/media/greg/games`
- 932 GB Backup

Benchmarks with CrystalDiskMark 9.0.1 (MB/s)

- Samsung 9100 Pro 4TB
  - SEQ1M Q8T1: read 14698, write 13453
  - SEQ1M Q1T1: read 9580, write 10340
  - RND4K Q32T1: read 865, write 743
  - RND4K Q1T1: read 82, write 250
- Samsung 980 Pro 1TB
  - SEQ1M Q8T1: read 6876, write 4950
  - SEQ1M Q1T1: read 4184, write 4265
  - RND4K Q32T1: read 877, write 741
  - RND4K Q1T1: read 79, write 272
- WD Black SN7100 2TB
  - SEQ1M Q8T1: read 2146, write 2139
  - SEQ1M Q1T1: read 1699, write 1760
  - RND4K Q32T1: read 417, write 394
  - RND4K Q1T1: read 40, write 74

Temperatures (°C)

- Samsung 9100 Pro 4TB
  - idle: NAND 45, controller 52
  - benchmark: NAND 50, controller 58
- Samsung 980 Pro 1TB
  - idle: NAND 47, controller 55
  - benchmark: NAND 71, controller 87
- WD Black SN7100 2TB *(summer)*
  - idle: NAND 52, controller 67
  - benchmark: NAND 60, controller 82

## Worker

Box

- AMD Ryzen 9 5900X
- Asus TUF Gaming OC GeForce RTX 3080 10GB (silent BIOS)
- Cooler Master NR200P
- Corsair SF750
- G.Skill Trident Z Neo 32GB 3600MHz DDR4 CL16
- Gigabyte B550I Aorus Pro AX 1.0 (BIOS F19 AGESA 1.2.0.B)
- Noctua NF-A12x15 PWM (x2)
- Noctua NF-A12x25 PWM (x2)
- Noctua NH-U12A
- Samsung 980 Pro 1TB (PCIe x4 16 GT/s @ x4 8 GT/s)
- Samsung 990 Pro 2TB (PCIe x4 16 GT/s @ x4 16 GT/s)

Monitors

- LG 27GP950-B
- LG 27UL850-W

Keyboards

- Womier RD75 Pro (Akko V5 Creamy Blue Pro)

Peripherals

- Hitscan Hyperlight
- Logitech C922 Pro Stream Webcam

Audio

- Edifier M60
- Hollyland Lark M2
- JCALLY JM6 Pro (CX31993 DAC)
- Sennheiser HD 58X Jubilee

Furniture

- Glorious GMP 2 Stitched Cloth Gaming Mouse Pad (Black, L Extended)

### Airflow

- CPU cooler rear exhaust NH-U12A with NF-A12x25 (x2)
- Bottom case fans intake NF-A12x15 (x2)
- GPU fans bottom intake
- Top case fans exhaust NF-A12x25 (x2)

### Firmware settings

- Tweaker
  - CPU Clock Ratio: 42.00
  - Advanced CPU Settings
    - SVM Mode: Enabled
    - Global C-state Control: Enabled
  - Extreme Memory Profile(X.M.P.): Profile 1
  - CPU Vcore: 1.028V
- Settings
  - Platform Power
    - Wake on LAN: Disabled
  - IO Ports
    - Above 4G Decoding: Enabled
    - Re-Size BAR Support: Auto
    - APP Center Download & Install Configuration
      - APP Center Download & Install: Disabled
    - SATA Configuration
      - Chipset SATA Port Enable: Disabled
      - Chipset SATA Port Hot Plug: Disabled
  - Miscellaneous
    - LEDs in System Power On State: Off
    - AMD CPU fTPM: Enabled
  - AMD CBS
    - CPU Common Options
      - Global C-state Control: Enabled
  - AMD Overclocking
    - SOC/Uncore OC Mode: Enabled
- Smart Fan 5
  - CPU_FAN
    - Curve: 0°C 0%, 30°C 50%, 40°C 50%, 50°C 50%, 60°C 50%, 80°C 100%
    - CPU_FAN Speed Control: Manual
    - Fan Control Use Temperature Input: CPU
    - Temperature Interval: 3
  - SYS_FAN1
    - Curve: 0°C 0%, 30°C 50%, 40°C 50%, 50°C 50%, 60°C 50%, 80°C 100%
    - SYS_FAN1 Speed Control: Manual
    - Fan Control Use Temperature Input: CPU
    - Temperature Interval: 3
  - SYS_FAN2
    - Curve: 0°C 0%, 30°C 40%, 40°C 40%, 50°C 40%, 60°C 40%, 80°C 100%
    - SYS_FAN2 Speed Control: Manual
    - Fan Control Use Temperature Input: CPU
    - Temperature Interval: 3
- Boot
  - Full Screen LOGO Show: Disabled
  - CSM Support: Disabled
  - Secure Boot
    - System Mode: User
    - Secure Boot: Enabled, Active
    - Secure Boot Mode: Standard

Settings saved to `worker-bios.cmo` file.

[Motherboard firmware](https://www.gigabyte.com/Motherboard/B550I-AORUS-PRO-AX-rev-10/support#Support-Bios)

### CPU

Temperatures (°C): idle 33, gaming 45, benchmark 55

Benchmarks with Cinebench 2024.1.0 (pts) on Windows 11 24H2 26100.4484: multi core 1195, single core 86

### GPU

*RTX 3080* has 1440 MHz base clock and 1710 MHz boost clock. The default frequency curve allows up to 2000 MHz. At stock, when gaming with 60 FPS cap, the clock reaches 1920 MHz at 1056 mV.

In Afterburner, the core clock was set to -290 MHz (2000 - 1710). In curve editor, the frequency was set to 1905 Mhz at 912 mV. The apply button was hit.

Profiles, results and benchmarks with 3DMark 2.31.8385 Steel Nomad on Windows 11 24H2 26100.4351 and NVIDIA 576.40 with vertical sync disabled

1. Stock: 1755 MHz, 906 mV, 340 W, GPU 71 °C, CPU 42 °C, 4368 pts
2. 1905 Mhz @ 912 mV: 1785 MHz, 893 mV, 340 W, GPU 72 °C, CPU 43 °C, 4364 pts (applied on startup)

Temperatures (°C): idle 28, gaming 65

### Disks

- 2 TB
  - 4 GB EFI
  - 128 GB Windows
  - 776 GB
    - 8 GB swap
    - 256 GB `/`
    - 512 GB `/run/media/greg/data`
  - 476 GB Data
  - 476 GB Games
- 1 TB
  - 466 GB Backup
  - 466 GB `/run/media/greg/games`

Benchmarks with CrystalDiskMark 9.0.1 (MB/s)

- Samsung 990 Pro 2TB
  - SEQ1M Q8T1: read 7416, write 6628
  - SEQ1M Q1T1: read 3529, write 5469
  - RND4K Q32T1: read 392, write 275
  - RND4K Q1T1: read 56, write 137
- Samsung 980 Pro 1TB
  - SEQ1M Q8T1: read 3239, write 3167
  - SEQ1M Q1T1: read 2629, write 2810
  - RND4K Q32T1: read 471, write 422
  - RND4K Q1T1: read 77, write 151

Temperatures (°C)

- Samsung 990 Pro 2TB
  - idle: NAND 42, controller 46
  - benchmark: NAND 50, controller 62
- Samsung 980 Pro 1TB
  - idle: NAND 39, controller 46
  - benchmark: NAND 57, controller 72

## Drifter

Dell XPS 13 9310 laptop

- 32GB 2133MHz LPDDR4x
- Intel Core i7-1165G7
- Intel Iris Xe Graphics G7 96EU
- Sharp SHP14FA
- Western Digital PC SN730 1TB (PCIe x4 8 GT/s @ x4 8 GT/s)

### Disks

- 1 TB
  - 4 GB EFI
  - 128 GB Windows
  - 392 GB
    - 8 GB swap
    - 128 GB `/`
    - 256 GB `/run/media/greg/data`
  - 429 GB Data

## Sacrifice

Box

- Asus Dual OC V2 Radeon RX 6650 XT 8GB
- Asus ROG Strix Z370-I Gaming (BIOS 3005)
- Corsair SF600
- Fractal Design Define Nano S
- HyperX Fury Black 16GB 2133MHz DDR4 CL14
- Intel Core i9-9900K
- Noctua NH-U9S
- Samsung 840 Evo 500GB (SATA 6 Gb/s)
- Samsung 970 Evo 1TB (PCIe x4 8 GT/s @ x4 8 GT/s)

### Firmware settings

- Ai Overclock Tuner: XMP
- CPU Core Ratio: Sync All Cores
- 1-Core Ratio Limit: 44
- CPU Core/Cache Voltage: Manual Mode
- CPU Core Voltage Override: 1.200
- Security Device Support: Enabled
- Intel Virtualization Technology: Enabled
- SATA6G_1(Charcoal Black): Disabled
- SATA6G_3(Charcoal Black): Disabled
- SATA6G_4(Charcoal Black): Disabled
- Above 4G Decoding: Enabled
- Re-Size BAR Support: Auto
- Wi-Fi Controller: Disabled
- CPU Fan Profile: Manual
- CPU Upper Temperature: 75
- CPU Fan Max. Duty Cycle (%): 100
- CPU Middle Temperature: 70
- CPU Fan Middle. Duty Cycle (%): 80
- CPU Lower Temperature: 50
- CPU Fan Min. Duty Cycle (%): 60
- Chassis Fan Profile: Manual
- Chassis Fan Upper Temperature: 75
- Chassis Fan Max. Duty Cycle (%): 100
- Chassis Fan Middle Temperature: 70
- Chassis Fan Middle. Duty Cycle (%): 80
- Chassis Fan Lower Temperature: 50
- Chassis Fan Min. Duty Cycle (%): 60
- Boot Logo Display: Disabled
- POST Report: 1 sec
- Profile Name: 4.4GHz@1.2V

Settings saved to `sacrifice-bios.cmo` and `sacrifice-bios.txt` files.

Enabled SGX using [sgx-software-enable](https://github.com/intel/sgx-software-enable).

*Security Device Support* is required for Windows 11 but when it is enabled, `dmesg` reports `tpm_crb MSFT0101:00: [Firmware Bug]: ACPI region does not cover the entire command/response buffer.`

*Above 4G Decoding* causes a black screen when trying to run Reflect or Windows setup.

[Motherboard firmware](https://rog.asus.com/motherboards/rog-strix/rog-strix-z370-i-gaming-model/helpdesk_bios/)

### Disks

- 1 TB
  - 4 GB EFI
  - 128 GB Windows
  - 392 GB
    - 8 GB swap
    - 128 GB `/`
    - 256 GB `/run/media/greg/data`
  - 406 GB Data
- 465 GB Backup

## Monitors

*MSI MPG 321URX* settings

- Gaming
  - Adaptive-Sync: ON (factory)
- Professional
  - Pro Mode: User (vivid) or sRGB (clamped)
- Image
  - Brightness: 34 for 120 cd/m²
  - Contrast: 70 (factory)
  - Color Temperature: RGB 96 99 99
  - DisplayHDR: Peak 1000 cd/m² (when HDR enabled)
- Navi Key
  - Up/Down/Left/Right: Brightness
- Settings
  - Transparency: 0
  - OSD Time out: 5
  - RGB LED: OFF
  - Power LED: OFF
- MSI OLED Care
  - Static Screen Detection: OFF
  - Multi Logo Detection: OFF

*MSI MPG 321URX* was calibrated for *User* Pro Mode at 120 cd/m². Measurement gave Brightness 34 and RGB 96 99 99. Software calibration is stored in the ICC profile `mpg321urx-sdr.icm` for SDR and in `mpg321urx-hdr.icc` for HDR.

> Verified: brightness 106.27 cd/m², contrast inf:1, white point error 0.16 ΔE, average neutral error 0.52 ΔE, max neutral error 1.39 ΔE, white drift 0.30 ΔE.

Working VRR flickering mitigations for *MSI MPG 321URX*

- Decrease refresh rate to 120 Hz and try to lock 120 FPS
- Increase the lower VRR range limit from 48 to 80 Hz using [CRU](https://www.monitortests.com/forum/Thread-Custom-Resolution-Utility-CRU)
- Start frame doubling (LFC) at lowest multiplier using [NVIDIA G-SYNC Tweaks](https://github.com/Orbmu2k/NvidiaGsyncTweaks) (untested)

*LG 27GP950-B* settings

- Game Mode: Gamer 1 (factory)
- Picture Adjust
  - Brightness: 9 for 120 cd/m²
  - Contrast: 70 (factory)
  - Gamma: Mode 2 (factory)
  - R/G/B: 50 49 47
- General
  - Waves MaxxAudio: Off
  - SMART ENERGY SAVING: Off
  - Deep Sleep Mode: Off
  - Automatic Standby: 8H
  - Buzzer: Off

*LG 27GP950-B* was calibrated for *Gamer 1* Profile and *Mode 2* Gamma at 120 cd/m². Measurement gave Brightness 9 and RGB 50 49 47. Software calibration is stored in the ICC profile `27gp950-b.icm`.

> Verified: brightness 120.91 cd/m², contrast 925:1, white point error 0.76 ΔE, average neutral error 0.76 ΔE, max neutral error 1.52 ΔE.

*LG 27UL850-W* settings

- Picture
  - Picture Adjust
    - Brightness: 18 for 120 cd/m²
    - Contrast: 70 (factory)
  - Game Adjust
    - Free Sync: Extended
  - Color Adjust
    - Gamma: Mode 2 (factory)
    - Red: 49
    - Green: 46
    - Blue: 50
- Sound
  - Volume: 0
  - Maxx Audio: Off
- General
  - SMART ENERGY SAVING: Off
  - Automatic Standby: 8H
  - Buzzer: Off
  - OSD Size: Large
  - Deep Sleep Mode: Off

*LG 27UL850-W* was calibrated for *Custom* Profile and *Mode 2* Gamma 120 cd/m². Measurement gave Brightness 18 and RGB 49 46 50. Software calibration is stored in the ICC profile `27ul850-w.icm`.

> Verified: brightness 118.42 cd/m², contrast 783:1, white point error 0.20 ΔE, average neutral error 0.41 ΔE, max neutral error 1.16 ΔE.

*Sharp SHP14FA* was calibrated at 120 cd/m². Measurement gave roughly 40% brightness. Software calibration is stored in the ICC profile `shp14fa.icm`.

> Verified: brightness 113.43 cd/m², contrast 1303:1, white point error 0.14 ΔE, average neutral error 1.15 ΔE, max neutral error 2.64 ΔE.

Links

- [MSI MPG 321URX firmware](https://www.msi.com/Monitor/MPG-321URX-QD-OLED/support#firmware)
- [Wide Gamut](https://www.wide-gamut.com/)

### Calibration

- Darken the room for the calibration irrelevant of the target lighting conditions
- Update monitor firmware and GPU drivers
- Reset the monitor settings and disable any post-processing or OLED care features
- Use monitor factory setting for *Contrast*
- Remove any color profile, disable HDR and night light in Windows
- Let the display warm up for at least 30 minutes before the calibration
- On NVIDIA, ensure *Output Dynamic Range* is set to *Full* in NVIDIA App
- On Intel, ensure *Enhanced Power Saving*, *Panel Self Refresh* and *Lighting Aware Contrast Enhancement* are disabled in Intel Graphics Software

> The Calibrite Display Plus HL's sensor loses accuracy near true black on OLED (reads close to 0 nits), which can show up as a large neutral error spike concentrated at the bottom few percent of the luminance range during verification. This is a known sensor limitation, not a failed calibration - white point, gamma, and overall brightness remain accurate.

Install [displaycal-py3](https://github.com/eoyilmaz/displaycal-py3) and [ArgyllCMS](https://www.argyllcms.com/downloadwin.html). The original [DisplayCAL](https://displaycal.net/) has not been maintained since 2019.

#### Colorimeter correction file

Find the best colorimeter correction file on [Colorimeter Corrections Database](https://colorimetercorrections.displaycal.net/). The `DESCRIPTOR` field should reassemble the monitor model and the `DEVICE` property must match how the monitor appears in DisplayCAL and the operating system.

Only use *Spectral*, never *Matrix*. Prefer finer resolution and i1 Pro 3 or 2 reference instrument, in that priority order.

- *MSI MPG 321URX* - `MPG321UX OLED`
  - `MSI 321URX (i1 Pro 2, CIE 1931 2°).ccss` - spectral, 3.33nm, i1 Pro 2
  - *Spectral: RGB OLED family (Sony PVM-2541, Samsung Galaxy S7, Lenovo LEN4140)*
- *LG 27GP950-B* - `LG ULTRAGEAR+`
  - `LG ULTRAGEAR+ 27gm950b_full white (i1 Pro 2).ccss` - spectral, 3.33nm, i1 Pro 2
  - *Spectral: LCD PFS Phosphor WLED IPS, 99% P3 (MacBook Pro Retina 2016)*
  - *Spectral: LCD PFS Phosphor WLED IPS, 98% Adobe RGB/96% P3 (HP DreamColor Z24x G2)*
- *LG 27UL850-W* - `LG HDR 4K`
  - `LG 27UL850W by 4KM (i1 Pro 2).ccss` - spectral, 3.3nm, i1 Pro 2
  - *Spectral: LCD White LED family (AC, LG, Samsung)*
- *Sharp SHP14FA* - `F40HY-LQ134R1`
  - *Spectral: LCD White LED family (AC, LG, Samsung)*

#### SDR

1. In DisplayCAL, enable Options -> Show advanced options
2. Start from *Office & Web (D65, Gamma 2.2)* settings
3. Setup *Display & instrument* tab
  - Select *i1 DisplayPro* instrument
  - Set *Mode* to *Refresh (generic)* on OLED and *LCD (generic)* on LCD
    > The correction file's `DISPLAY_TYPE_REFRESH` property overrides this choice anyway
  - Enable *White level drift compensation* on OLED and disable on LCD
    > Corrects for OLED ABL/thermal brightness drift during the measurement pass itself
  - Leave *Black level drift compensation* disabled
    > Compensates spectrophotometer thermal drift. Not needed for this temperature-stable colorimeter.
  - Select the *Correction* file established above
4. Setup *Calibration* tab
  - Leave *Interactive display adjustment* enabled
    > Adjusts monitor RGB/brightness by hand against live colorimeter feedback before profiling
  - Set *Whitepoint* to *Color temperature* of *6500 K*
    > D65, the standard reference white point for color-managed content
  - Leave *White level* at *As measured*
    > No specific brightness target. Calibrates to whatever level looks eye-pleasing in the room.
  - Leave *Black level* at *As measured*
    > Native black level for maximum contrast ratio. Not a raised/clamped target.
  - Set *Tone curve* to *Gamma 2.2*
    > Matches most displays' native response shape
  - Leave *Black output offset* at *100 %*
    > Preserves native black level and contrast ratio
  - Leave *Ambient light level adjustment* disabled
    > DisplayCAL developer advised against using it. Causes unexpectedly steep gamma/contrast results even at modest Lux values.
  - Set *Black point correction* to *0 %* on OLED and *Auto* on LCD
    > Near-black chromaticity is unreliable on OLED with this instrument. LCD backlight bleed causes a real, correctable tint.
5. Setup *Profiling* tab
  - Set *Profile type* to *Curves + matrix* (*Black point compensation* should enable automatically) on OLED and *XYZ LUT + matrix* (*Black point compensation* should disable automatically) on LCD
    > *Curves + matrix* avoids the QD-OLED near-black artifact of full 3D LUT profiles. *XYZ LUT + matrix* is the more accurate general default for LCD.
  - Leave *Profile quality* at *High*
    > More patches improve accuracy for the LUT-based LCD profile and the extra time cost is negligible
  - Leave *Test chart* at *Auto-optimized*
6. Run *Calibrate & profile*. During the measurement, adjust the monitor RGB levels until the tool shows green and find an eye-pleasing brightness that works well in the room conditions. The created ICC profile should be used with the resulting hardware settings.

#### HDR

1. Install [Windows HDR Calibration](https://apps.microsoft.com/detail/9n7f2sm5d1lr)
  ```ps1
  winget install "Windows HDR Calibration" --accept-package-agreements
  ```
2. Keep the SDR calibration hardware settings and ICC profile applied
3. Enable HDR in Windows
4. Calibrate using Windows HDR Calibration
5. Retrieve the ICC profile from `C:\Windows\System32\spool\drivers\color\`

## Keyboards

[VIA](https://www.usevia.app/) is used to program the keyboards. [File System Access API](brave://flags/#file-system-access-api) is temporarily enabled to fix saving the settings to JSON files. On Linux, non-root user access to HID devices is granted with `sudo chmod 666 /dev/hidraw*` for the current session.

*WOBKEY Rainy 75 Non-flex Cut* manufacturer provided definitions are in `rainy75-definition.json` and current settings in `rainy75-layout.json`, `rainy75-0.png` and `rainy75-1.png`.

*Womier RD75 Pro* manufacturer provided definitions are in `rd75-definition.json` and current settings in `rd75-layout.json`, `rd75-0.png`, `rd75-1.png` and `rd75-2.png`.

### Switches

- [Akko V5 Creamy Blue Pro](https://kbd.news/switch/Akko-Cream-Blue-Pro-V5-switch-370.html) - tactile, actuation 45 g @ 2 mm, bottom-out 55 g @ 3.3 mm
- [Cherry MX Clear](https://www.cherry.de/en-gb/product/mx-clear) - tactile, bottom-out 65 g
- [Gateron Oil King](https://kbd.news/switch/gateron-oil-king-switch-13.html) - linear, actuation 55g @ 2 mm, bottom-out 65 g @ 4 mm
- [Gateron Zealio V2](https://zealpc.net/products/zealio?variant=6502846147) - tactile, bottom out 78 g
- [MMD Holy Panda V3](https://kbd.news/switch/MMD-Holy-Panda-V3-switch-245.html) - tactile, actuation 45g @ 2.2 mm, bottom-out 60 g @ 3.2 mm
- [Sillyworks x Gateron Type R](https://kbd.news/switch/Sillyworks-x-Gateron-Type-R-switch-223.html) - tactile, actuation 55 g @ 2.2 mm, bottom-out 60 g @ 3 mm
- [Womier Full POM](https://womierkeyboard.com/products/womier-full-pom-switches?variant=41099591942215) - linear, actuation 55g @ 2 mm, bottom-out 65 g @ 3.8 mm
- [Wooting Lekker Tikken Medium](https://wooting.io/product/wooting-lekker-tikken-medium-switch) - linear, actuation 42 g, bottom-out 54 g @ 4 mm
<!-- - [Kailh Cocoa](https://kbd.news/switch/Kailh-Cocoa-switch-183.html) - linear, actuation 45g @ 2 mm, bottom-out 45 g @ 3.6 mm -->

### Keycaps

- [Drop DCX Skiidata](https://drop.com/buy/drop-dcx-skiidata-keycap-set)
- [DYIKEYCAP Double shot PBT Red Samurai](https://diykeycap.com/products/double-shot-pbt-red-samurai)
- [GMK CYL Oblivion V3.1](https://oblotzky.industries/products/gmk-cyl-oblivion-v3-1)
- [PBTFans Bow](https://kbdfans.com/products/pbtfans-bow)
- [PBTFans Twist](https://kbdfans.com/products/pbtfans-doubleshot-twist)
- [Womier Nostalgia Cherry Profile Double Shot PBT](https://womierkeyboard.com/products/nostalgia-keycap-sets?variant=41230524579911)
- [ ] [GMK MTNU 800 OS2.0](https://oblotzky.industries/products/gmk-mtnu-800-os2-0)
<!-- - [Drop MT3 Skiidata](https://drop.com/buy/drop-mt3-skiidata-keycap-set) -->

## Gaming

- Steam Controller
- Steam Deck 1TB OLED
- Trimui Brick

