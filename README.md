# NAM KENG

> **STATUS: UNTESTED / WORK IN PROGRESS**  
> Schematics, PCB layout, 125B mechanical clearances, and ESP32-P4 firmware are **not yet fabricated, assembled, or bench-verified**. Do not deploy on stage or connect to live PA/amplifiers without full ERC/DRC, power-rail bring-up, and audio safety checks.

Single-channel, 125B-enclosure Neural Amp Modeler (NAM) guitar pedal targeting the **ESP32-P4**, built around **NAM A2-Full** inference at 48 kHz, native I2S audio codecs (`PCM1808` ADC, `PCM5102A` DAC), `OPA1641` analog buffering, 7–24 V DC input protection, and a port of the **CoyoPedal** DSP chain.

## Planned Architecture
- **MCU:** ESP32-P4 (400 MHz, dual-core RISC-V + PIE SIMD)
- **Audio I/O:** PCM1808 (ADC), PCM5102A (DAC, with `XSMT` mute control), OPA1641 buffers
- **Power:** 7–24 V DC input (`AP63205WU-7` buck, `AP2112K-3.3` digital LDO, `LP5907MFX-3.3` analog LDO, ferrite isolation)
- **UI & Control:** Single `EC11` encoder, `OLED`, footswitch (`SW1`), USB-C (`J4`)
- **DSP Chain:** CoyoPedal blocks (`gate`, `comp`, `drive`, `amp` -> `.nam` A2-Full, `mod`, `delay`, `verb`)
- **Storage Model:** Internal **NVS** for live settings/presets; **SD / USB Mass Storage (MSC)** for `.nam` assets and `coyopedal-presets.json` backups/imports (NAM disabled during MSC mode)

## Licensing & Commercial Compliance (GPLv3)
This project is licensed under **GPLv3**. Commercial sales are permitted under GPLv3 terms, provided you comply with source-availability obligations and keep the device user-flashable (no eFuse lock-down).

## Repository Status
- [ ] Schematic capture & ERC (`01_Power_Protection`, `02_Analog_IO`, `03_MCU_ESP32P4`, `04_UI_Mechanical`)
- [ ] 125B `Edge.Cuts` & faceplate (`FP1`) mechanical verification
- [ ] PCB layout & DRC + Gerber/BOM/CPL export
- [ ] ESP32-P4 CoyoPedal port & PIE SIMD A2-Full benchmark on hardware
- [ ] Mass Storage / JSON import-export validation