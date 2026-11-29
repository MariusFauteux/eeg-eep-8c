# EEG-EEP-8C — Electroencephalography Electrode Evaluation Platform (8 Channels)

Open research 8-channel `ADS1299` + `nRF52840` biopotential acquisition and 9-frequency ($7.8\text{ Hz–}4\text{ kHz}$) impedance characterization platform designed to evaluate **PEDOT:PSS/Ag + Choline Chloride–Glycerol (1:2 DES) reservoir electrodes** head-to-head against commercial gold-standard electrodes.

## Locked v1.0 Architecture Summary
- **AFE & Inputs**: Unshielded `2x10` $2.54\text{ mm}$ West-edge pin header (`CH1P/N`–`CH8P/N`, `REF`, `BIAS`, `2x AGND`), $4.99\text{ k}\Omega$ ($0.1\%$) + `BAV199` bipolar ESD clamps, `4x OPA4376` + `1x OPA2376` unity-gain CMOS buffers with on-PCB active guard rings ($>1\text{ G}\Omega$ at $50\text{ Hz}$), and `5x TMUX1134` SPDT buffer-bypass switches (`IMP_MODE`) for native `ADS1299` `LOFF` 9-frequency EIS sweeps.
- **MCU & Storage**: Nordic `nRF52840` (`Raytac MDBT50Q-1MV2`) + `8 MB` QSPI NOR flash (`W25Q64JV`) + dedicated-LDO (`TLV75533P`) microSD slot (`32 MHz SPIM3` DMA). Supports BLE 5.0 (2M PHY) streaming & BLE OTA DFU, Isolated USB-C streaming & UF2/DFU, and 10-pin Cortex SWD.
- **Power & Galvanic Isolation**: $5\text{ kV}_{\text{rms}}$ USB-C data + power isolation (`ISOUSB111` + RECOM `R05P205S`) across a $6.0\text{ mm}$ routed PCB slot, `BQ24074` power-path LiPo charger (`1,500 mAh`), `MAX17048` fuel gauge, high-side zero-drain `SW_PWR` switch on `VSYS`, and `LM27762` $\pm 2.50\text{ V}$ low-noise analog rails.
- **Triggers & Diagnostics**: Fast PIN photodiode (`SFH 203 P`) + `OPA2376` TIA + `MCP4018`/`TLV3201` programmable comparator (`ADS1299_GPIO1`), debounced silent tactile button + external TTL (`ADS1299_GPIO2`), static DC status LEDs, $2\times 10$ GPIO/`I2C` breakout header, and 22 diagnostic test points.
- **EDA & Fabrication Target**: **KiCad `10.0.8`** + KiCad MCP Server, 4-layer $80 \times 120\text{ mm}$ single-sided-Top-SMT PCB constrained to **PCBWay standard pool & turnkey PCBA rules** (`0.15 mm` min track/space, `0.30/0.60 mm` vias, Green LPI mask, ENIG `1U"`).

## Repository Layout
- `docs/architecture_v1.md` & `docs/phase2_verification_report.md` — Full v1.0 hardware/firmware/BOM/PCBWay specification and Phase 2 ERC + SPICE verification report.
- `hardware/` — KiCad 10 project (`EEG-EEP-8C.kicad_pro`), hierarchical schematics (`EEG-EEP-8C`, `AFE_Input_Block`, `ADS1299_Core`, `Power_Iso_USBC`, `nRF52840_Triggers_SD`), custom symbols (`libs/EEG-EEP-8C_Custom.kicad_sym`), `EEG-EEP-8C.kicad_dru` PCBWay custom DRC rules, and exported PDF/BOM (`exports/`).
- `simulations/` — `ngspice` analog front-end & DRL verification decks (`afe_cmrr_mismatch.cir`, `drl_loop_stability.cir`, `afe_aaf_transfer.cir`).
- `firmware/` — `nRF52840` embedded firmware (`PPI->SPIM` DMA, 9-point Goertzel EIS, BLE/USB/BDF+ SD logging).
- `software/` — Python host acquisition, `Lab Streaming Layer` (`pylsl`) bridge, and `MNE-Python` / EIS comparison suite.
- `.mcp.json` — KiCad 10 MCP server definitions (`kicad` via `KiCAD-MCP-Server` and `kicad-ipc` via `kicad-mcp-kipy`).
