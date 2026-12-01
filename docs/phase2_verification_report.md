# Phase 2 Verification Report: KiCad 10 Hierarchical Schematics & SPICE Analysis

**Project:** `EEG-EEP-8C (v1.0)` — 8-Channel Open Research EEG & DES Electrode Characterization Platform  
**EDA & Simulation Toolchain:** KiCad `10.0.8` (`kicad-cli`), `ngspice-42` (KLU / SPARSE 1.3), `KiCAD-MCP-Server`  
**Target Fabrication / Assembly:** PCBWay Standard 4-Layer Pool (`1.6 mm` FR-4 `TG150`, Green LPI, ENIG `1U"`, Single-Sided Top SMT)

---

## 1. Hierarchical Schematic Architecture (`hardware/`)

The complete v1.0 hardware design is captured in native **KiCad 10 (`version 20260101`)** across five hierarchical sheets plus a project-local custom symbol library (`hardware/libs/EEG-EEP-8C_Custom.kicad_sym`, `version 20251024`) registered via `hardware/sym-lib-table`:

| Sheet Page | File | Paper | Subsystem Scope & Key Components |
| :---: | :--- | :---: | :--- |
| **Page 1** | `hardware/EEG-EEP-8C.kicad_sch` | `A3` | Root architecture interconnect matrix across Zones 1–4, Zone 2 single-point Star-Ground copper net-tie (`NT1`: `AGND <-> DGND`), `3x` reference ground turrets (`TP_AGND1`, `TP_AGND2`, `TP_DGND1`), `3x` `1.0 mm` ENIG optical fiducials (`FID1–FID3`), and `4x` `2.2 mm` M2 breakaway-rail/enclosure tooling holes (`H1–H4`). |
| **Page 2** | `hardware/AFE_Input_Block.kicad_sch` | `A2` | West-edge unshielded `2x10` `2.54 mm` input header (`J_ELEC`: `CH1P/N`–`CH8P/N`, `REF`, `BIAS`, `2x AGND`), **`17x` `56.2 kΩ` (`0.1%` thin-film `0805`, `ERA-6AEB5622V`)** IEC 60601-1 input current-limiting resistors (`44.5 µA` @ `2.5 V`, `< 50 µA` SFC) + **`1x` `100 kΩ` (`0.1%` `0805`, `ERA-6AEB104V`)** `BIAS` protection resistor (`R118`) placed ahead of `D18`, `18x` `BAV199` (`< 5 pA` SOT-23) bipolar rail clamps + **`2x` Semtech `SLVU2.8.TCT` (`SOT-23`)** `2.8 V` EPD snapback rail TVS clamps (`V_BR = 3.0 V`, `V_SB = 2.8 V`, verified `+2.5V`/`-2.5V` polarity), `4x OPA4376AIPWR` (`U2–U5`) + `U6A` (`OPA2376AIDR`) CMOS unity-gain buffers driving on-PCB `GUARD_*` active guard rings, **pre-mux `C0G` differential anti-aliasing filters** (`1.0 kΩ` `0.1%`, `4.7 nF` diff, `100 pF` CM on `SxA` only), `5x TMUX1134PWR` (`U7–U11`) `3 pA` SPDT `IMP_MODE` buffer-**and-AAF** bypass switches, and `100 Ω` probe-isolated buffer monitor taps. |
| **Page 3** | `hardware/ADS1299_Core.kicad_sch` | `A2` | TI `ADS1299IPAG` (`U1`, custom 64-pin explicit TQFP-64 symbol with all `6× AVDD`, `7× AVSS`, `2× DVDD`, `6× DGND` pins wired to `+2.5V`/`-2.5V`/`+3.3V`/`DGND`), bipolar `AVSS`-referenced `VCAP1–4` & `VREFP` (`+2.00 V` wrt `AGND`) capacitor bank, Abracon `2.048 MHz` `±25 ppm` master clock (`Y1`: `ASE-2.048MHz-LC-T`), `SRB1` common-reference routing, Active `BIAS` (DRL) loop (**`1.0 MΩ || 4.7 nF` `C0G` `33.9 Hz` dominant pole** + `10 kΩ` `0.1%` series `R202`, `110 kΩ` total with `R118`), `33 Ω` damped SPI + `/DRDY` lines, `GPIO1–4` hardware trigger latches, and `8x` analog/reference test points. |
| **Page 4** | `hardware/Power_Iso_USBC.kicad_sch` | `A2` | GCT `USB4105-GF-A` USB-C receptacle (`5.1 kΩ` `CC1`/`CC2` `Rd` cleanly separated from `D+`/`D-`), `5 kVrms` reinforced galvanic isolation barrier (`U14` `ISOUSB111DWXR` + `U15` RECOM `R05P205S` `2xMOPP` across `6.0 mm` PCB slot), `U16` `BQ24074RGTR` dynamic power-path charger (`I_chg = 349 mA` via `2.55 kΩ`) + `JST-PH` LiPo + `10 kΩ` NTC + `DW01A`/`FS8205A` cell protection + `U17` `MAX17048G+` `I2C` fuel gauge, high-side zero-drain `SW_PWR` slide switch (`BQ24074 OUT -> VSYS`), `U18` `LM27762DSSR` (`±2.50 V`) + ferrite-pi filters, forced-PWM `U19` `TPS63802DLAR` (`+3.30 V`, verified `560 kΩ`/`100 kΩ` feedback divider & isolated `PG` pull-up), dedicated `U20` `TLV75533PDBVR` (`+3.3V_SD`), and `7x` power test points. |
| **Page 5** | `hardware/nRF52840_Triggers_SD.kicad_sch` | `A2` | Raytac `MDBT50Q-1MV2` (`U12`, Nordic `nRF52840`), Winbond `W25Q64JVSSIQ` (`U13`, `8 MB` QSPI NOR flash for dual-slot BLE OTA DFU), Hirose `DM3AT` push-push microSD socket (`J_SD` on isolated `+3.3V_SD`), `10-pin` `1.27 mm` Cortex SWD header (`J_SWD`), sub-ms optical trigger (`3.5 mm` jack `J_OPT` + `SFH 203 P` + on-board `VBPW34S` + consolidated `U6B` `OPA2376AIDR` TIA + `U22` `MCP4018` `I2C` threshold pot + `U21` `TLV3201` `40 ns` comparator -> `ADS1299_GPIO1`), physical & external TTL trigger (`Omron B3F-1000` + `J_TTL` + `U23` `SN74LVC2G17` dual Schmitt debounce -> **`U25` `SN74LVC1G32DBVR` 2-input OR gate** -> zero-skew `ADS1299_GPIO2`), `6x` static DC `1.5 mA` `0603` status LEDs (`LED1–LED6` with Stealth Mode shutoff), `2x10` `2.54 mm` expansion header (`J_EXP`), and `7x` digital/trigger test points. |

### Custom Symbol Library (`hardware/libs/EEG-EEP-8C_Custom.kicad_sym`)
Contains datasheet-verified pinouts, PCBWay Top-SMT footprints, and MPN metadata for:
- **ICs, Logic, Clamps & Oscillators (`15`)**: `ADS1299IPAG` (full 64-pin explicit power symbol), `TMUX1134PWR`, `ISOUSB111DWX`, `R05P205S`, `TPS63802DLAR`, `TLV75533PDBVR`, `MAX17048G+`, `W25Q64JVSSIQ`, `TLV3201`, `MCP4018`, `SN74LVC1G32DBVR`, `ASE-2.048MHz-LC-T`, `BAV199`, `SLVU2.8.TCT`, `FS8205A`
- **Global Domain Power Symbols (`10`)**: `+2.5V`, `-2.5V`, `+3.3V_SD`, `+5V_ISO`, `VBUS_USB`, `VBAT`, `VSYS`, `AGND`, `DGND`, `GND_USB`

---

## 2. KiCad 10 Electrical Rules Check (`kicad-cli sch erc`)

Command executed:
```bash
kicad-cli sch erc --severity-all --exit-code-violations hardware/EEG-EEP-8C.kicad_sch
```

| Metric | Result |
| :--- | :---: |
| **Total Sheets Checked** | `5` (`/`, `/AFE_Input_Block/`, `/ADS1299_Core/`, `/Power_Iso_USBC/`, `/nRF52840_Triggers_SD/`) |
| **ERC Errors** | **`0`** |
| **ERC Warnings (`--severity-all`)** | **`0`** |
| **Unconnected Pins / Missing `PWR_FLAG`s** | **`0`** |
| **Exit Code** | **`0` (PASS)** |

### Exported Manufacturing & Review Deliverables (`hardware/exports/`)
- **Multi-Page Schematic PDF:** `hardware/exports/EEG-EEP-8C_Schematics_v1.pdf`
- **Turnkey Grouped PCBA BOM CSV:** `hardware/exports/EEG-EEP-8C_BOM_v1.csv` (includes `Item`, `Designator`, `Value`, `Footprint`, `MPN`, `Manufacturer`, `Description`, `Qty`, `DNP`)

---

## 3. SPICE Verification Results (`ngspice-42`)

All three simulation decks in `simulations/` execute cleanly in batch mode (`ngspice -b <deck.cir>`):

### 3.1 Asymmetric Electrode Impedance Mismatch CMRR (`simulations/afe_cmrr_mismatch.cir`)
Evaluates `50 Hz` common-mode-to-differential conversion under a severe `10:1` impedance mismatch between a semi-dry **PEDOT:PSS/Ag + ChCl:Glycerol DES** electrode (`50 kΩ || 10 nF`) on `INP` and an abraded commercial wet **Ag/AgCl** electrode (`5 kΩ || 47 nF`) on `INN`, with the updated **IEC 60601-1 `56.2 kΩ`** input resistors and pre-mux AAF topology:

| Front-End Configuration | Simulated `50 Hz` $\text{CMRR}_{\Delta Z}$ | Verdict |
| :--- | :---: | :---: |
| **Case A:** Unbuffered Passive RC Front-End (`4.99 kΩ` + `1 kΩ` / `1 nF` CM / `4.7 nF` Diff) | `37.28 dB` | Degraded by potential-divider loading |
| **Case B:** `EEG-EEP-8C` `OPA4376` Buffered + On-PCB Active-Guarded AFE (`IMP_MODE = 0`, `R_prot = 56.2 kΩ`, $C_{\text{in,eff}} = 3\text{ pF}$, $R_{\text{in}} = 1\text{ T}\Omega$) | **`87.56 dB`** | **PASS (`+50.28 dB` improvement; `0.00 dB` CMRR penalty from `56.2 kΩ` IEC 60601-1 resistors)** |

---

### 3.2 Active `BIAS` (DRL) Loop Stability & 50/60 Hz Suppression (`simulations/drl_loop_stability.cir`)
Verifies the `ADS1299` Active `BIAS` loop (**`1.0 MΩ || 4.7 nF` `C0G` feedback $\rightarrow f_p = 33.9\text{ Hz}$**, `8-ch` summing $R_{\text{sum}} = 12.5\text{ k}\Omega$, total series **`110 kΩ`** = `10 kΩ R202 + 100 kΩ R118` IEC 60601-1 protection) driving capacitive **PEDOT:PSS/Ag+DES** electrodes + subject body capacitance ($C_{\text{body}} = 200\text{ pF}$):

#### Open-Loop Return Ratio $T(j 2\pi f)$ Stability Across DES Electrode Corners

| Electrode Corner | $Z_{e,\text{BIAS}}$ Model | DC Loop Gain (`1 Hz`) | `50 Hz` Loop Gain | Unity-Gain Crossover $f_u$ | Phase Margin ($\text{PM}$) | Stability Verdict |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **Corner 1 (Hydrated DES)** | `15 kΩ || 100 nF` | `38.05 dB` | `33.02 dB` | `2.54 kHz` | **`71.27°`** | **Unconditionally Stable (`> 60°`)** |
| **Corner 2 (Nominal Semi-Dry DES)** | `50 kΩ || 47 nF` | `38.05 dB` | `33.01 dB` | `2.54 kHz` | **`71.34°`** | **Unconditionally Stable (`> 60°`)** |
| **Corner 3 (Worst-Case Dry / Hair)** | `80 kΩ || 10 nF` | `38.05 dB` | `33.01 dB` | `2.51 kHz` | **`71.78°`** | **Unconditionally Stable (`> 60°`)** |

*(Raising `C201` from `1.5 nF` to `4.7 nF C0G` restored phase margin from `49.5°` back to `> 71°` after increasing total `BIAS` series resistance to `110 kΩ` for IEC 60601-1 single-fault safety.)*

#### Closed-Loop `50/60 Hz` Mains Common-Mode Suppression (`220 Vrms` via `2 pF` Mains Coupling)

| Measurement Metric | Simulated Value | Notes |
| :--- | :---: | :--- |
| Floating Body `50 Hz` Common-Mode Voltage (No `BIAS` Lead) | `2,178.22 mV` | Capacitive divider `2 pF / (200 pF + 2 pF)` |
| Passive Ground Return (`50 kΩ || 47 nF + 110 kΩ` to `AGND`, DRL OFF) | `19.922 mV` | Passive impedance shunting (`40.78 dB`) |
| **Active `ADS1299` `BIAS` Closed Loop (DRL ON)** | **`0.440 mV` (`440.2 µV`)** | **`45.3×` lower than passive ground** |
| **Active DRL Loop Suppression (`1 + T`) at `50 Hz` / `60 Hz`** | **`33.11 dB` / `31.96 dB`** | Matches open-loop $|1 + T(j2\pi f)|$ theory |
| **Total Mains Body-Voltage Suppression (`50 Hz`)** | **`73.89 dB`** | Floating vs. Active `BIAS` closed loop |
| **Combined Buffered AFE + Active `BIAS` System `50 Hz` CMRR** | **`120.67 dB`** | `87.56 dB` (AFE) + `33.11 dB` (Active DRL), exceeding `105 dB` spec |

---

### 3.3 Pre-Mux Anti-Aliasing Filter & `IMP_MODE = 1` AC Lead-Off Shunting (`simulations/afe_aaf_transfer.cir`)
Sweeps `0.01 Hz – 10 MHz` across:
- **Circuits A & B (`IMP_MODE = 0` Recording Mode)**: `OPA4376` (`GBW = 5.5 MHz`, $R_{\text{out}} = 0.5\ \Omega$) $\rightarrow$ **pre-mux differential `C0G` AAF** ($R_{\text{aa}} = 1.0\text{ k}\Omega$, $C_{\text{diff}} = 4.7\text{ nF}$, $C_{\text{cm}} = 100\text{ pF}$) $\rightarrow$ `TMUX1134PWR` ($R_{\text{on}} = 2.0\ \Omega$, $C_{\text{on}} = 12\text{ pF}$) $\rightarrow$ `ADS1299` ($C_{\text{adc}} = 15\text{ pF}$, $R_{\text{in}} = 1\text{ G}\Omega$).
- **Circuit C (`IMP_MODE = 1` AC Lead-Off Mode)**: Differential AC excitation across a `2 × (56.2 kΩ + 50 kΩ || 10 nF)` DES electrode pair comparing the legacy post-mux AAF (`4.7 nF` permanently shunting inputs) against the updated pre-mux switched-out AAF (`~30 pF/pin` parasitic only).

| Parameter | Simulated Value | Target / Comparison | Verdict |
| :--- | :---: | :---: | :---: |
| Passband Gain @ `0.1 Hz` (`IMP_MODE = 0`) | `-0.000009 dB` | `0.00 dB ± 0.05 dB` | **PASS** |
| Passband Gain @ `50 Hz` (`IMP_MODE = 0`) | `-0.000048 dB` | `0.00 dB ± 0.05 dB` | **PASS** |
| Passband Gain @ `500 Hz` (`IMP_MODE = 0`) | `-0.0039 dB` | `0.00 dB ± 0.05 dB` | **PASS** |
| Passband Gain @ `1,000 Hz` (`IMP_MODE = 0`) | `-0.0156 dB` | `0.00 dB ± 0.05 dB` | **PASS (`< 0.016 dB` droop)** |
| Differential `-3 dB` Cutoff (Ideal `2×1.0 kΩ` + `4.7 nF` `C0G`) | **`16.93 kHz`** | `16.9 kHz` | **PASS** |
| Differential `-3 dB` Cutoff (Full Pre-Mux Chain incl. `TMUX1134` + `ADS1299`) | **`16.70 kHz`** | `~16.7–16.9 kHz` | **PASS** |
| Modulator-Rate Stopband Attenuation @ $f_{\text{MOD}} = 1.024\text{ MHz}$ | **`-35.90 dB`** | `> 30 dB` pre-sinc3 | **PASS** |
| Common-Mode `-3 dB` Cutoff ($1.0\text{ k}\Omega$ + `100 pF` + `27 pF`) | **`1.252 MHz`** | `> 1 MHz` (`~75×` $f_{c,\text{diff}}$) | **PASS** |
| **`IMP_MODE = 1` Shunting Error @ `125 Hz`** (Switched-Out vs. Legacy Post-Mux) | **`-0.04%`** | vs. `-25.40%` (post-mux) | **PASS (`660×` reduction)** |
| **`IMP_MODE = 1` Shunting Error @ `1,000 Hz`** (Switched-Out vs. Legacy Post-Mux) | **`-0.28%`** | vs. `-75.42%` (post-mux) | **PASS (`274×` reduction)** |
| **`IMP_MODE = 1` Shunting Error @ `4,000 Hz`** (Switched-Out vs. Legacy Post-Mux) | **`-0.38%`** | vs. `-92.66%` (post-mux) | **PASS (`242×` reduction)** |

### 3.4 `ADS1299` `f_DR/4` AC Lead-Off Square-Wave Harmonic Aliasing Analysis
In `IMP_MODE = 1` with `FLEAD_OFF = 11` (`f_DR/4`), the `ADS1299` drives a square-wave excitation whose 3rd harmonic ($3 f_{\text{DR}}/4$) aliases onto the fundamental bin ($|f_{\text{DR}} - 3 f_{\text{DR}}/4| = f_{\text{DR}}/4$). Evaluating the `ADS1299` internal $\text{sinc}^3$ digital decimation filter:
- Fundamental response: $|H_{\text{sinc}^3}(f_{\text{DR}}/4)| = 0.7298$ (`-2.74 dB`)
- 3rd-harmonic response: $|H_{\text{sinc}^3}(3 f_{\text{DR}}/4)| = 0.02703$ (`-31.36 dB`, **`-28.62 dB`** relative rejection)
- Unweighted square-wave 3rd-harmonic fold-back: $\frac{1}{3} \cdot \frac{0.02703}{0.7298} = 1.23\%$ (`~0.64%–1.06%` magnitude error and `< 0.3°` phase shift on a `50 kΩ || 10 nF` RC load).
- Combined with the `±20%` `ADS1299` `LOFF` current-source tolerance, firmware measurements are defined and reported as **RC-dummy-calibrated AC lead-off impedance $|Z_{\text{LOFF}}(f)|$** (calibrated against `0.1%` / `C0G` precision RC dummy phantoms) rather than uncalibrated single-sine potentiostat EIS.
