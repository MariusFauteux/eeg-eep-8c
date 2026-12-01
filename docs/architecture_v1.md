# Project Proposal: EEG-EEP-8C (v1.0) — Open Research EEG & Electrode Characterization Platform

## 1. Executive Summary & Electrochemical Motivation

Evaluating **PEDOT:PSS/Ag electrodes with a Choline Chloride–Glycerol (ChCl:Gly, 1:2 reline/glyceline) Deep Eutectic Solvent (DES) reservoir** head-to-head against commercial gold-standard electrodes (wet $\text{Ag/AgCl}$ gel or plated $\text{Au}$ cup electrodes) imposes three instrumentation demands that generic hobbyist ADS1299 boards fail to address:

1. **Asymmetric Electrode–Skin Impedance ($\Delta Z_e$)**: While abraded wet $\text{Ag/AgCl}$ electrodes sit at $2\text{–}10\text{ k}\Omega$, semi-dry or reservoir-fed PEDOT:PSS/DES electrodes—particularly during initial stratum corneum wetting or through hair—can exhibit $15\text{–}80\text{ k}\Omega$ with a distinct mixed ionic–electronic capacitive phase angle. Any shunt capacitance or filter loading at the amplifier input converts $50/60\text{ Hz}$ common-mode body voltage directly into differential interference via the potential-divider effect.
2. **Dissimilar Half-Cell DC Offsets ($\Delta E_{hc}$)**: Recording PEDOT:PSS/Ag+DES channels alongside commercial $\text{Ag/AgCl}$ or $\text{Au}$ channels on the same scalp (especially against a shared `REF` electrode) produces large DC electrochemical offsets ($\pm 100\text{ to }\pm 350\text{ mV}$) and slow equilibration drift. The front-end must remain strictly DC-coupled (since AC-coupling RC networks ruin low-frequency CMRR under impedance mismatch) without saturating the ADC.
3. **In-Situ Hydration & Stability Tracking**: A primary advantage of ChCl:Glycerol DES over aqueous hydrogels is its negligible vapor pressure and multi-day stability, whereas commercial wet gels dehydrate over $2\text{–}6\text{ hours}$. The instrument must quantify **both** electrophysiological fidelity (SNR, coherence, ERP/SSVEP timing) **and** multi-frequency electrode–skin impedance ($|Z(f)|$) over time without disconnecting leads.

**EEG-EEP-8C (v1.0)** is a purpose-built, $80 \times 120\text{ mm}$, battery-powered and galvanically isolated 8-channel research instrument engineered in **KiCad 10** specifically around **PCBWay standard 4-layer fabrication & turnkey PCBA** limits.

### Locked v1.0 Specifications Matrix

| Requirement | Locked v1.0 Implementation | Expected Performance |
| :--- | :--- | :--- |
| **Core ADC** | TI `ADS1299IPAG` (8-ch, 24-bit synchronous $\Delta\Sigma$, bipolar $\pm 2.50\text{ V}$ analog rails, external $2.048\text{ MHz}$ $\pm 25\text{ ppm}$ clock) | Programmable gain $G \in \{1,2,4,6,8,12,24\}$; up to $\pm 1.125\text{ V}$ DC offset headroom at $G=4$ |
| **Electrode Input (v1.0)** | Standard **$2.54\text{ mm}$ pitch unshielded pin headers** (`2x10` West-edge header for `1P–8N`, `REF`, `BIAS`, `2x AGND`) | Directly accepts $2.54\text{ mm}$ Dupont-to-$1.5\text{ mm}$ DIN touch-proof leads (commercial cups) and $2.54\text{ mm}$ clip/snap leads (DES prototypes) |
| **Impedance-Mismatch Input** | Switchable per-pin `OPA4376`/`OPA2376` unity-gain CMOS buffers + **On-PCB Active Guard Rings** + **IEC 60601-1 `56.2 kΩ` / `100 kΩ` input limiters** | Board $Z_{\text{in}}(50\text{ Hz}) > 1.0\text{ G}\Omega$; isolates electrodes from AAF loading; `< 45 µA` single-fault patient current @ `2.5 V` (`< 50 µA` SFC); $0.36\ \mu\text{V}_{\text{rms}}$ diff input-resistor thermal noise (`70 Hz`) |
| **Channel Architecture** | $8\times$ True Differential (`IN1P/N`–`IN8P/N`) + `REF` (`SRB1`) + Active `BIAS` (DRL, `110 kΩ` total + `4.7 nF` `C0G` `33.9 Hz` pole) | Supports Common-Reference (`SRB1`), True Bipolar, and Split-Reference (DES-ref vs. $\text{Ag/AgCl}$-ref) montages; `> 71°` DRL phase margin across DES corners |
| **Variable Sampling Rate** | Hardware-selectable `250`, `500`, `1k`, `2k`, `4k`, `8k`, `16k SPS` | `250–2k SPS` over BLE 5 (2M PHY); full `250–16k SPS` over Isolated USB-C & microSD |
| **Impedance Measurement** | `TMUX1134` ultra-low-leakage ($3\text{ pA}$) buffer **& AAF bypass** + ADS1299 `LOFF` current engine (RC-dummy calibrated) | **RC-calibrated 9-frequency AC lead-off impedance** $|Z_{\text{LOFF}}(f)|$: DC, $7.8, 31.2, 62.5, 125, 250, 500, 1000, 2000, 4000\text{ Hz}$ (`4.7 nF` AAF switched out in `IMP_MODE = 1`) |
| **Selected MCU & Radio** | **Nordic `nRF52840`** (`Raytac MDBT50Q-1MV2` module) + `8 MB` QSPI Flash (`W25Q64JV`) | $< 6\text{ mA}$ peak BLE TX current ($50\times$ quieter than ESP32 RF bursts); native USB 2.0 & hardware `PPI->SPIM` DMA |
| **USB-C & Battery Power** | Galvanically isolated USB-C (`ISOUSB111` + `R05P205S`, $5\text{ kV}_{\text{rms}}$) + `BQ24074` power-path charger + `1500 mAh` LiPo | Safe human recording while charging/streaming from a mains laptop OR external USB-C power bank; zero $50/60\text{ Hz}$ USB ground loops |
| **Zero-Drain Power Switch** | High-side mechanical slide switch `SW_PWR` on `BQ24074` `OUT` | $0\text{ mA}$ system draw when `OFF` ($< 5\ \mu\text{A}$ cell sleep); battery still charges via USB-C while `OFF` |
| **Local Storage** | Push-push microSD (`32 MHz` DMA SPI) with dedicated isolated $3.3\text{ V}$ LDO | Zero rail-droop artifacts during SD flash page erases; `BDF+` / lossless binary logging |
| **Visual & Physical Triggers** | Fast `SFH 203 P` PIN photodiode + TIA/comparator probe + debounced tactile button **OR'd (`SN74LVC1G32`)** with external TTL input | Sub-ms optical latency; hardware-latched directly into `ADS1299_GPIO[1:2]` status word ($0$-sample skew for both button & external stimulus TTL) |
| **Flashing / Programming** | USB-C UF2 / `MCUboot` DFU, Wireless BLE OTA DFU, and 10-pin SWD debug header | Field-upgradable wirelessly via smartphone/PC or single-cable USB-C |
| **EDA & Manufacturing** | **KiCad 10 (`10.0.8`) + KiCad IPC MCP Server**, $80 \times 120\text{ mm}$ 4-layer single-sided-SMT PCB designed to **PCBWay standard DFM/PCBA rules** | `0.15 mm` (`6 mil`) min track/space, `0.30/0.60 mm` standard vias (zero fab surcharges), single-side Top SMT assembly |

---

## 2. System Architecture (v1.0)

```mermaid
flowchart LR
    subgraph Z1["Zone 1: Analog Front-End (±2.5V, Unshielded 2.54mm Input)"]
        ELEC["2x10 2.54mm Header: 8x P/N + REF + BIAS"] --> PROT["56.2k/100k 0.1% IEC 60601-1 + BAV199 + SLVU2.8.TCT"]
        PROT --> BUF["4x OPA4376 + 1/2 OPA2376 Buffers + PCB Guard Rings"]
        BUF --> AAF["Pre-Mux Diff C0G AAF (1k / 4.7nF / 100pF, fc = 16.7 kHz)"]
        AAF --> MUX["5x TMUX1134 SPDT Switches (Rec vs Imp Mode)"]
        PROT -. "Direct LOFF Path (4.7nF Switched Out in Imp Mode)" .-> MUX
        MUX --> ADC["TI ADS1299 8-Ch 24-Bit AFE"]
        ADC --> DRL["Active BIAS Loop (33.9 Hz Pole, 110k Total) -> BIAS Pin"]
    end

    subgraph Z2["Zone 2: Clock, Star-GND & Analog Power"]
        CLK["2.048 MHz ±25ppm XO"] --> ADC
        PMIC_A["LM27762 Charge-Pump + Dual LDO (±2.50V)"] --> ADC
        PMIC_A --> BUF
        PMIC_A --> MUX
    end

    subgraph Z3["Zone 3: Digital, Storage, Triggers & RF (+3.3V)"]
        OPT["PIN Photodiode + 1/2 OPA2376 TIA + MCP4018 Comp"] -->|"GPIO1"| ADC
        BTN["Tactile Button + Ext TTL -> Schmitt + SN74LVC1G32 OR"] -->|"GPIO2"| ADC
        OPT --> MCU["Nordic nRF52840 (MDBT50Q-1MV2) + 8MB QSPI"]
        BTN --> MCU
        ADC <-->|"SPI + DRDY (33 Ohm Damped)"| MCU
        MCU -->|"IMP_MODE"| MUX
        MCU <-->|"32 MHz SPIM3"| SD["microSD Slot (Dedicated 3.3V LDO)"]
        MCU --> LED["Static DC Status LEDs + Stealth Toggle"]
        MCU <--> HDR["2x10 2.54mm GPIO / I2C / SPI / ADC Breakout"]
        MCU <--> BLE["BLE 5.0 2M PHY (Stream + OTA DFU)"]
    end

    subgraph Z4["Zone 4: Power Path & 5kVrms Isolated USB-C"]
        USBC["USB-C Port (5.1k CC1/CC2)"] --> ISO_D["ISOUSB111 12Mbps USB Isolator"]
        USBC --> ISO_P["R05P205S 2W 5kVrms Isolated 5V DC/DC"]
        ISO_D <-->|"Native USB (Stream + DFU)"| MCU
        ISO_P --> CHG["BQ24074 Power-Path Charger"]
        BAT["1S LiPo 1500mAh + MAX17048 Gauge"] <--> CHG
        CHG --> SW["Hard Power Slide Switch (SW_PWR)"]
        SW --> BUCK["TPS63802 +3.3V Buck-Boost"]
        SW --> PMIC_A
        BUCK --> MCU
    end
```

---

## 3. Analog Front-End (AFE): Unshielded $2.54\text{ mm}$ Inputs, IEC 60601-1 Safety & Calibrated AC Lead-Off Impedance

### 3.1 Handling Impedance Mismatch ($\Delta Z_e$) with Unshielded Electrode Leads
With **unshielded electrode leads on a $2.54\text{ mm}$ header** in v1.0, two physical mechanisms govern $50/60\text{ Hz}$ interference under electrode impedance mismatch ($\Delta Z_e$ between PEDOT:PSS/DES and wet $\text{Ag/AgCl}$):

1. **Amplifier Input Loading (Potential-Divider Effect)**:
   $$\text{CMRR}_{\Delta Z}(f) = 20 \log_{10}\left(\frac{|Z_{\text{in,cm}}(f)|}{|\Delta Z_e(f)|}\right)$$
   - If electrodes feed a passive RC filter directly (`ADS1299` without buffers), common-mode filter capacitors ($C_{\text{cm}} \sim 1\text{–}4.7\text{ nF}$) lower $|Z_{\text{in,cm}}(50\text{ Hz})|$ to $\sim 0.7\text{–}3\text{ M}\Omega$, degrading $\text{CMRR}_{\Delta Z}$ to **$30\text{–}37\text{ dB}$** when $\Delta Z_e = 45\text{ k}\Omega$.
   - By placing **`OPA4376` / `OPA2376` unity-gain CMOS buffers** ($I_B = 0.2\text{ pA}$, $R_{\text{in}} > 1\text{ T}\Omega$, $C_{\text{in}} \approx 3\text{ pF}$) right behind the IEC 60601-1 input resistor and surrounding each high-$Z$ PCB node with an **on-PCB active copper guard ring** tied directly to the buffer output ($0$ extra parts), PCB pad-to-ground capacitance and surface leakage are bootstrapped out:
     $$|Z_{\text{in,board}}(50\text{ Hz})| \approx \frac{1}{2\pi \cdot 50\text{ Hz} \cdot 3\text{ pF}} \approx 1.06\text{ G}\Omega$$
     Even with $\Delta Z_e = 45\text{ k}\Omega$ and $R_{\text{prot}} = 56.2\text{ k}\Omega$, the board input stage preserves **$87.56\text{ dB}$** rejection *before* the Active Bias (DRL) loop and **$120.7\text{ dB}$** *with* Active Bias—while the `56.2 kΩ` input resistors add only $0.255\ \mu\text{V}_{\text{rms}}$ single-ended ($0.361\ \mu\text{V}_{\text{rms}}$ differential) thermal noise over $70\text{ Hz}$.
   - *Bonus of unshielded leads during AC Impedance sweeps*: Unlike unguarded coaxial cables ($100\text{–}150\text{ pF/m}$), unshielded $2.54\text{ mm}$ ribbon/twisted leads have very low stray capacitance ($\sim 10\text{–}20\text{ pF/m}$), so $7.8\text{ Hz–}4\text{ kHz}$ lead-off sweeps remain unaffected by cable shunting without needing external shield drivers.
2. **Capacitive & Inductive Pickup on Unshielded Wires (Practical Lab Tip)**:
   - Because the leads themselves are unshielded, gently **twisting each channel's `P`/`N` wires together** (bipolar montage) or **twisting/braiding the `CH1–8` leads along with the `REF` and `BIAS` leads** (referential montage) equalizes ambient $E$-field coupling across leads and collapses magnetic loop area so the `ADS1299` + Active `BIAS` loop rejects mains pickup cleanly.

> [!IMPORTANT]
> **Pre-Mux Switched-Out Anti-Aliasing Filter (`TMUX1134`) for Accurate AC Lead-Off Impedance**
> Because `ADS1299` injects its `LOFF` excitation current directly out of `INxP`/`INxN`, placing a $4.7\text{ nF}$ differential filter capacitor *after* the bypass mux ($X_C \approx 270\text{ k}\Omega$ at `125 Hz`, $34\text{ k}\Omega$ at `1 kHz`, $8.5\text{ k}\Omega$ at `4 kHz`) would shunt up to **`92.7%`** of the excitation current away from `15–80 kΩ` electrodes. Instead, the `C0G` anti-aliasing network (`R_aa = 1.0 kΩ`, `C_diff = 4.7 nF`, `C_cm = 100 pF`) sits **before** the five quad **`TMUX1134PWR` SPDT switches** (`±2.5 V`, `3 pA` leakage, `2 Ω` `R_on`) exclusively on the `SxA` recording branch:
> - **Recording Mode (`IMP_MODE = 0`, `SxA -> D`)**: Routes low-impedance `OPA4376` buffer output through the `16.70 kHz` differential `C0G` AAF (`-35.90 dB` @ `1.024 MHz`) to `ADS1299` (`> 1 GΩ` input impedance; RC tolerances have zero impact on CMRR).
> - **Impedance Mode (`IMP_MODE = 1`, `SxB -> D`)**: Physically disconnects both the buffer **and** the `4.7 nF`/`100 pF` AAF capacitors, connecting `ADS1299` straight to the `56.2 kΩ` protection node (`~30 pF/pin` parasitic only $\rightarrow$ `4 kHz` capacitive shunting error drops from **`-92.7%` to `-0.38%`**).

### 3.2 Per-Channel Signal Chain, IEC 60601-1 Patient Current Protection & Smart Op-Amp Consolidation
1. **Unshielded $2.54\text{ mm}$ Input Header (`J_ELEC`)**: Standard `2x10` $2.54\text{ mm}$ vertical/right-angle pin header on the West $80\text{ mm}$ edge:
   - Row A (Odd pins `1..19`): `CH1P`–`CH8P`, `REF`, `AGND`
   - Row B (Even pins `2..20`): `CH1N`–`CH8N`, `BIAS`, `AGND`
   - Adjacent `P`/`N` pin pairing lets $2\text{ pin}$ $2.54\text{ mm}$ housings plug directly into any differential channel.
2. **IEC 60601-1 Current Limiting, ESD Clamps & `±2.5 V` Rail Protection**:
   - **Input Channels (`R101–R117`, `CH1P/N`–`CH8P/N`, `REF`)**: **`56.2 kΩ` `0.1%`** thin-film `0805` (Panasonic `ERA-6AEB5622V`). Under a single-fault op-amp or ESD diode short to either `±2.50 V` supply rail, worst-case patient auxiliary current is $2.50\text{ V} / 56.2\text{ k}\Omega = 44.5\ \mu\text{A}$ ($45.4\ \mu\text{A}$ at `+2%` rail tolerance)—maintaining `~10%` safety headroom below the **IEC 60601-1 $50\ \mu\text{A}$ DC single-fault limit** (normal-condition DC current is `< 1 nA` via `0.2 pA` CMOS buffers, vs. $10\ \mu\text{A}$ NC limit). The known `0.1%` resistance (`112.4 kΩ` differential pair) is subtracted directly in firmware during impedance extraction.
   - **Active `BIAS` / DRL Path (`R118` + `R202`)**: **`100 kΩ` `0.1%`** thin-film `0805` (`R118`, Panasonic `ERA-6AEB104V`) placed at `J1` *before* `D18` (`BAV199`) in series with `R202 = 10 kΩ` (`0603 0.1%`) at `ADS1299 BIASOUT` (`110 kΩ` total). Worst-case fault current is **$22.7\ \mu\text{A}$** if `BIASOUT` saturates to `±2.50 V`, **$25.0\ \mu\text{A}$** even if `D18` shorts directly to a supply rail, and $45.5\ \mu\text{A} < 50\ \mu\text{A}$ even across the full `5.0 V` rail-to-rail span.
   - **Per-Pin Clamps (`D1–D18`) & `±2.5 V` Rail Clamps (`D19–D20`)**: `BAV199` ultra-low-leakage (`< 5 pA`) dual series diodes clamp each input to `+2.5V`/`-2.5V`. Because a `5 V` TVS (`SMAJ5.0A`, `V_BR = 6.4 V`, `V_C = 9.2 V`) cannot protect the `ADS1299` `5.5 V` absolute maximum `AVDD–AVSS` rating, `D19` and `D20` use **Semtech `SLVU2.8.TCT`** (`SOT-23`) low-voltage EPD snapback TVS diodes (`V_RWM = 2.8 V`, `I_R < 1 µA` [`0.01 µA` typ] at `2.8 V`, `V_BR = 3.0 V` min, `V_SB = 2.8 V` min > `2.50 V` guaranteeing zero latch-up, `V_C <= 3.9 V @ 1 A` and `~3.0 V` at `~160 mA` ESD surges). Polarity is explicitly oriented with Pin `3` (`K`) at higher potential and tied Pins `1 & 2` (`A1/A2`) at lower potential: `D19` (`+2.5V`: Pin `3 -> +2.5V`, Pins `1&2 -> AGND`) and `D20` (`-2.5V`: Pin `3 -> AGND`, Pins `1&2 -> -2.5V`).
3. **Consolidated Buffer Stage (18 Op-Amps Total, Zero Wasted Packages)**:
   - **`4x OPA4376AIPWR` (`U2–U5`, 16 op-amps)**: Buffer `CH1P–CH8P` and `CH1N–CH8N`, driving local PCB guard rings on `L1`/`L2` cutout edges.
   - **`1x OPA2376AIDR` (`U6`, 2 op-amps)**: `U6A` buffers `REF` (`SRB1`); `U6B` serves as the low-noise Transimpedance Amplifier for the Optical Trigger photodiode—eliminating a separate TIA IC.
4. **Pre-Mux Differential Anti-Aliasing Filter & Mode Switch**: `GUARD_*` $\rightarrow$ $R_{\text{aa}} = 1.0\text{ k}\Omega$ (`0.1%`), $C_{\text{diff}} = 4.7\text{ nF}$ (`C0G` `0603`, $f_{c,\text{diff}} = 16.70\text{ kHz}$), $C_{\text{cm}} = 100\text{ pF}$ (`C0G` to `AGND`) $\rightarrow$ `5x TMUX1134PWR` (`SxA` = `AAF_*`, `SxB` = `*_HI_Z`, `D` = `ADS1299 INxP/N` / `SRB1`; `17` switches used, `3` spare switches tied to `AGND`).
5. **Active `BIAS` (DRL) & `REF` (`SRB1`)**:
   - `REF` feeds `ADS1299` `SRB1` (software-switchable via `MISC1.SRB1` between common-reference montage and 8 independent differential/split-reference pairs).
   - `BIAS` uses the internal `ADS1299` BIAS op-amp centered at `0.0 V` (`AGND`) with $R_{\text{fb}} = 1\text{ M}\Omega \parallel C_{\text{fb}} = 4.7\text{ nF}$ (`C0G`, **`33.9 Hz` pole**, reusing the `GCM1885C1H472JA16D` AAF capacitor) and `110 kΩ` total series resistance (`R202 = 10 kΩ` + `R118 = 100 kΩ`), guaranteeing **`71.3°–71.8°` phase margin** across `15–80 kΩ` / `10–100 nF` DES electrode corners while maintaining `33.1 dB` active `50 Hz` DRL suppression (`120.7 dB` combined system CMRR).

### 3.3 RC-Dummy-Calibrated Multi-Frequency AC Lead-Off Impedance ($7.8\text{ Hz}$ – $4\text{ kHz}$)
Stepping `ADS1299` `FLEAD_OFF` and data rate `DR` (`250 SPS` $\rightarrow$ `16 kSPS`) with `IMP_MODE = 1` (AAF capacitors physically disconnected) provides an automated **5-second, 9-frequency AC lead-off impedance sweep** across **DC, $7.8, 31.2, 62.5, 125, 250, 500, 1000, 2000,\text{ and }4000\text{ Hz}$** ($f_{\text{AC}} = f_{\text{DR}}/4$) via on-MCU Goertzel demodulation, plus optional out-of-band ($125\text{ Hz}$ at `500 SPS`) continuous tracking.

> [!NOTE]
> **Measurement Scope & Calibration Caveat (AC Lead-Off $|Z_{\text{LOFF}}(f)|$ vs. True Single-Sine EIS)**
> The `ADS1299` `FLEAD_OFF = 11` (`f_DR/4`) excitation is a **square wave**, not a pure sinusoid, and the internal `LOFF` current source carries a **$\pm 20\%$ factory tolerance**. Because the square wave's 3rd harmonic at $3 f_{\text{DR}}/4$ aliases directly onto the fundamental bin ($|f_{\text{DR}} - 3 f_{\text{DR}}/4| = f_{\text{DR}}/4$), raw uncalibrated readings are not pure single-frequency EIS. Fortunately, the `ADS1299` internal $\text{sinc}^3$ digital filter attenuates $3 f_{\text{DR}}/4$ by **`-28.62 dB`** relative to $f_{\text{DR}}/4$ (`H(f_DR/4) = 0.7298`, `H(3 f_DR/4) = 0.02703`), limiting unweighted 3rd-harmonic fold-back to **`1.23%`** (`~0.64%–1.06%` magnitude error and `< 0.3°` phase perturbation on a `50 kΩ || 10 nF` RC electrode load). All reported curves MUST therefore be framed as **RC-dummy-calibrated AC lead-off impedance $|Z_{\text{LOFF}}(f)|$** calibrated against precision `0.1%` / `C0G` known RC dummy phantoms (which simultaneously removes the `±20%` `LOFF` current-source tolerance, `2 × 56.2 kΩ` protection resistance, and residual `~30 pF/pin` switch/ADC parasitic), rather than uncalibrated potentiostat EIS.

---

## 4. Selected MCU (`nRF52840`), Variable Sampling Rates & OTA Flashing

### 4.1 Locked MCU Architecture: Nordic `nRF52840` (`Raytac MDBT50Q-1MV2`)
* **Ultra-Clean Analog Coexistence**: Peak BLE 5.0 2M PHY radio TX current is only $\sim 5.5\text{ mA}$ (with internal DC/DC enabled)—nearly $50\times$ lower $di/dt$ supply disturbance than `ESP32-S3` Wi-Fi/BLE bursts, eliminating packet-rate artifacts in $\mu\text{V}$ EEG traces.
* **Zero-Jitter Hardware Acquisition (`GPIOTE -> PPI -> SPIM`)**: Falling edges on `ADS1299 /DRDY` trigger `SPIM2` DMA transfers in hardware via Nordic's Programmable Peripheral Interconnect (`PPI`), decoupling sample timing completely from BLE stack interrupts.
* **Storage & Dual-Bank Flashing**: Dedicated `32 MHz SPIM3` drives the microSD card; an external `8 MB` QSPI flash (`W25Q64JV`) provides dual-slot `MCUboot` rollback storage for **wireless BLE OTA DFU** (`nRF Connect Device Manager` / `mcumgr`) alongside **USB-C UF2 / CDC DFU** and a **10-pin Cortex SWD header**.

### 4.2 Variable Sampling Rate & Transport Matrix (`32 B` Framed Sample)

| ADS1299 Rate | Raw Data Rate | BLE 5.0 (2M PHY) | Isolated USB-C (12 Mbps FS) | On-Board microSD (`SPIM3` DMA) | Primary Research Use Case |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **250 SPS** | $64\text{ kbps}$ ($8\text{ kB/s}$) | Yes (24-bit) | Yes | Yes | Long-term ($8\text{–}24\text{ h}$) DES vs. gel stability & resting Alpha |
| **500 SPS** | $128\text{ kbps}$ ($16\text{ kB/s}$) | Yes (24-bit) | Yes | Yes | Standard ERP, VEP, SSVEP, and $125\text{ Hz}$ live impedance |
| **1,000 SPS** | $256\text{ kbps}$ ($32\text{ kB/s}$) | Yes (24-bit) | Yes | Yes | Sub-ms optical trigger timing, EMG/gamma separation |
| **2,000 SPS** | $512\text{ kbps}$ ($64\text{ kB/s}$) | Yes (2M PHY) | Yes | Yes | Fast transient response & $500\text{ Hz}$ AC impedance |
| **4k / 8k / 16k SPS** | $1.0\text{–}4.1\text{ Mbps}$ | Decimated preview | **Yes** (packed 28B) | **Yes** (`32 kB` ping-pong DMA) | Bench step-response, $1\text{–}4\text{ kHz}$ calibrated AC lead-off sweeps |

---

## 5. Power Architecture, USB-C Galvanic Isolation & Zero-Drain Switching

1. **USB-C Port (`USB4105-GF-A`, 16-pin USB 2.0 SMT)**: $5.1\text{ k}\Omega$ `Rd` pull-downs on `CC1`/`CC2` support both USB-C laptops and external **USB-C battery packs** (with an optional firmware-controlled $60\text{ mA}$/$40\text{ ms}$ USB-side keep-alive pulse so consumer power banks do not auto-sleep).
2. **On-Board $5\text{ kV}_{\text{rms}}$ Galvanic Isolation**: TI `ISOUSB111DWX` ($12\text{ Mbps}$ isolated USB data) + RECOM `R05P205S` ($2\text{ W}$ $5\text{ V}\rightarrow 5\text{ V}$ medical $2\times\text{MOPP}$ DC/DC, $< 5\text{ pF}$ coupling capacitance) across a $6.0\text{ mm}$ routed PCB slot—eliminating $50/60\text{ Hz}$ laptop ground loops and ensuring subject safety during wired streaming/charging.
3. **Charger, Fuel Gauge & Zero-Drain Power Switch (`SW_PWR`)**:
   - TI `BQ24074RGTR` Dynamic Power-Path charger ($I_{\text{chg}} = 350\text{ mA}$) + `1,500 mAh` `1S` LiPo (`JST-PH` + `10k` NTC) + `MAX17048` `I2C` fuel gauge.
   - Mechanical slide switch **`SW_PWR`** sits on `BQ24074 OUT` $\rightarrow$ `VSYS`: switching `OFF` physically disconnects all system regulators ($0.0\text{ mA}$ load; $< 0.3\%$ battery self-drain/month) while **still allowing USB-C battery charging when switched `OFF`**.
4. **Low-Noise Regulators**:
   - **Analog `±2.50 V` (`AVDD` / `AVSS`)**: TI `LM27762DSSR` ($2\text{ MHz}$ inductorless charge pump + dual integrated positive/negative low-noise LDOs, $\sim 22\text{–}26\ \mu\text{V}_{\text{rms}}$) + ferrite-pi filters + `SLVU2.8.TCT` EPD snapback rail clamps (`V_BR = 3.0 V`).
   - **Digital `+3.3 V` & Isolated SD `+3.3 V_SD`**: TI `TPS63802` buck-boost + dedicated TI `TLV75533P` LDO for the microSD slot.

---

## 6. Triggers, $80 \times 120\text{ mm}$ Layout & PCBWay DFM / Turnkey PCBA Rules

### 6.1 Hardware-Locked Triggers & Static DC Status LEDs
* **Visual Trigger**: $3.5\text{ mm}$ TRS jack for an external monitor-clip **`SFH 203 P` PIN Photodiode** (plus selectable on-board `VBPW34S`) $\rightarrow$ `U6B` (`OPA2376`) TIA $\rightarrow$ MCU ADC (live threshold calibration) + `TLV3201` comparator with `MCP4018` `I2C` digital threshold pot $\rightarrow$ latched into `ADS1299_GPIO1`.
* **Physical & External TTL Trigger**: Silent tactile button (`Omron B3F-1000`) + $2.54\text{ mm}$/`3.5 mm` external TTL trigger $\rightarrow$ `U23` (`SN74LVC2G17`) dual Schmitt debounce (routed separately to MCU `P0.08`/`P0.07` for source identification) $\rightarrow$ hardware-combined via **`U25` (`SN74LVC1G32DBVR` 2-input OR gate)** $\rightarrow$ zero-skew latch into **`ADS1299_GPIO2`** (`ADS1299_GPIO3` logs `IMP_MODE`).
* **Status LEDs**: Discrete `1.5 mA` static DC SMD `0603` LEDs (`CHG`, `PGOOD`, `BLE`, `SD_REC`, `TRIG`, `WARN`)—zero PWM switching noise, with `"Stealth Mode"` software shutoff.

### 6.2 $80 \times 120\text{ mm}$ Single-Sided-SMT Floorplan
All SMT components are placed exclusively on **`L1 (Top)`** (leaving `L4 (Bottom)` completely flat for a Velcro-mounted `1,500 mAh` LiPo pouch or slide-in **Hammond `1455K1201`** aluminum Faraday enclosure), cutting PCBWay turnkey PCBA stencil and reflow setup costs significantly.

```text
+----------------------------------------------------------------------------------+  y = 80 mm
| [FID1]          |  PCB Guard     |         |  [2x10 GPIO/I2C]  [SWD]  [MDBT50Q   |
| [2x10 2.54mm    |  Rings +       | LM27762 |                           nRF52840  |
|  Unshielded     |  4x OPA4376 +  | ±2.50V  |  [microSD + LDO]          BLE Ant]  |
|  Input Header   |  1x OPA2376    | SLVU2.8 |                                     |
|  1P-8N,REF,BIAS]|  Pre-Mux AAF   | 2.048M  |  [JST-PH LiPo + MAX17048]           |  80 mm
|                 |  5x TMUX1134   | XO      |                        || 6mm Slot  |
|  BAV199 + 56.2k |  Imp/AAF Bypass|   *     |  [BQ24074] [TPS63802]  || ISOUSB111 |
|  & 100k 0805 TF |                |  Star   |                        || R05P205S  |
| [FID2]          |  [ADS1299IPAG] |  GND    |  [Opt][Trig][LEDs][SW_PWR][USBC][F3]|
+----------------------------------------------------------------------------------+  y = 0 mm
x = 0 mm                    x = 52 mm   x = 70 mm                         x = 120 mm
  <---- ZONE 1: ANALOG ----> <-ZONE 2-> <----- ZONE 3 & 4: DIGITAL + ISO USB ----->
```

### 6.3 PCBWay 4-Layer Fabrication & Turnkey PCBA Design Rules (`.kicad_dru`)
To guarantee **zero fine-line, micro-drill, or special-process surcharges** and seamless first-pass SMT assembly at **PCBWay**, the KiCad 10 project is constrained to the following verified rules:

| Parameter | PCBWay Hard Min | **Locked EEG-EEP-8C KiCad 10 Rule** | Engineering / Cost Rationale |
| :--- | :--- | :--- | :--- |
| **Stackup & Finish** | 4-Layer `0.4–3.2 mm` | **`1.6 mm` FR-4 (`TG150`), `1 oz` outer / `0.5 oz` inner, ENIG (`1U"`)** | Standard 4-layer pool; flat ENIG pads ensure reliable `0.5 mm`-pitch `ADS1299 TQFP-64` & `LM27762 WSON-12` soldering |
| **Solder Mask Color** | Green (`0.08 mm` web); Others (`0.12 mm` web) | **Green LPI Solder Mask**, `0.05 mm` mask expansion | **Critical for `TQFP-64` (`0.50 mm` pitch)**: Green LPI preserves intact `0.10 mm` solder-mask bridges between pins, preventing PCBA solder bridging |
| **Track Width / Spacing** | `0.10 mm / 0.10 mm` (`4/4 mil` std) | **`0.15 mm` (`6 mil`) min track & clearance** (`0.20 mm` default sig, `0.60 mm` power) | Follows PCBWay's cost-saving recommendation (`≥ 6 mil`); cleanly fans out `0.5 mm`-pitch `TQFP-64` & `0.65 mm`-pitch `TSSOP` |
| **Standard Via Size** | `0.20 mm` drill (`< 0.30 mm` extra fee!) | **`0.30 mm` drill / `0.60 mm` pad (`0.15 mm` / `6 mil` annular ring)** | Hits PCBWay's exact `≥ 0.30 mm` zero-surcharge CNC drill threshold and `≥ 0.15 mm` annular ring limit; all vias tented, no via-in-pad |
| **Hole-to-Hole / Via-to-Track** | `0.25 mm` / `0.15 mm` | **`0.30 mm` drill-to-drill, `0.20 mm` via-to-track** | Prevents inner-layer CAF and drill wander |
| **Edge & Slot Clearance** | `0.30 mm` (`12 mil`) | **`0.40 mm` copper-to-edge; `6.0 mm` wide routed USB isolation slot** | PCBWay min routed internal slot is `0.80 mm`; `6.0 mm` gives reinforced $> 5\text{ kV}_{\text{rms}}$ creepage |
| **Passive Package Floor** | `0201` PCBA capable | **`0603` standard passives (`0805` for `0.1%` IEC 60601-1 input $R_{\text{prot}}$ & bulk caps)** | Zero tombstoning risk, easy hand rework/probing during lab characterization |
| **PCBA Fiducials** | $3\times$ `1.0 mm` bare Cu, `≥ 2R` mask open | **$3\times$ `1.0 mm` ENIG circles (`3.0 mm` mask/Cu keep-out), $\ge 5\text{ mm}$ from edge** | Asymmetric L-pattern (`FID1–FID3`) for automated SPI & AOI machine vision |
| **Conveyor / Breakaway Rails** | `≥ 5 mm` rails if parts `< 3 mm` to edge | **$2\times 5.0\text{ mm}$ V-score/mouse-bite rails on $y=0, 80\text{ mm}$ edges + $4\times 2.0\text{ mm}$ tooling holes** | Allows `USB-C`, `SW_PWR`, and `MDBT50Q` edge antenna to sit flush on the $80\times 120\text{ mm}$ edge during PCBWay SMT conveyor transport |
| **Silkscreen & Fab Layer** | `0.15 mm` width, `0.80 mm` height | **`0.15 mm` stroke, `1.0 mm` text height**, IPC-A-610 Pin-1 dots on `F.SilkS` & `F.Fab` | Eliminates orientation ambiguity during PCBWay turnkey DFM review |

### 6.4 GPIO Breakout (`J_EXP`, $2\times 10$ $2.54\text{ mm}$) & 22 Diagnostic Test Points
* **GPIO Breakout (`J_EXP`)**: Exposes `I2C` (`SCL`, `SDA` — ready for an `SHT40` ambient temp/humidity sensor to log `RH%` alongside ChCl:Glycerol DES impedance), `UART`, `SPI`, `4x` unused `nRF52840` GPIOs, `2x` `AIN` channels, `ADS1299_GPIO4`, `EXT_SYNC_OUT`, `+3.3V`, and `4x GND`.
* **Diagnostic Test Points (`1.0 mm` SMD pads/loops + $3\times$ `GND`/`AGND` turrets)**: `TP_VBUS_ISO`, `TP_VBAT`, `TP_VSYS`, `TP_3V3_DIG`, `TP_3V3_SD`, `TP_AVDD (+2.50V)`, `TP_AVSS (-2.50V)`, `TP_VREFP (+2.00V wrt AGND)`, `TP_VCAP1`, `TP_SRB1`, `TP_BIASOUT`, `TP_BIASIN`, `TP_CH1_BUF`, `TP_CH2_BUF`, `TP_CLK`, `TP_DRDY`, `TP_SCLK`, `TP_MISO`, `TP_MOSI`, `TP_IMP_MODE`, `TP_OPT_ANA`, `TP_TRIG_DIG`.

---

## 7. Consolidated Bill of Materials (BOM) & Prototype Cost Estimate

| Subsystem | Ref | Part Number | Description | Qty | Est. Unit Cost (USD) |
| :--- | :--- | :--- | :--- | :---: | :---: |
| **8-Ch EEG ADC** | `U1` | `ADS1299IPAG` | TI 8-Ch 24-Bit Low-Noise Biopotential AFE, TQFP-64 (`0.5 mm`) | 1 | \$58.00 |
| **Ch 1–8 Buffers** | `U2–U5` | `OPA4376AIPWR` | TI Precision Low-Noise CMOS Quad Op-Amp ($0.2\text{ pA}$, $7.5\text{ nV}/\sqrt{\text{Hz}}$), TSSOP-14 | 4 | \$19.60 (\$4.90 ea) |
| **REF Buf + Opt TIA**| `U6` | `OPA2376AIDR` | TI Precision Dual CMOS Op-Amp (`U6A` = `REF` buffer, `U6B` = Optical TIA), SOIC-8 | 1 | \$3.40 |
| **Impedance/AAF Mux** | `U7–U11` | `TMUX1134PWR` | TI $\pm 2.5\text{ V}$ $3\text{ pA}$-Leakage Quad SPDT Switch, TSSOP-20 | 5 | \$19.00 (\$3.80 ea) |
| **ESD & Rail Clamps** | `D1–D18`, `D19–D20` | `BAV199` + `SLVU2.8.TCT` | `18×` Low-Leakage (`< 5 pA`) Dual Diode + `2×` Semtech `2.8 V` EPD Snapback Rail TVS (`SOT-23`) | 18+2 | \$4.80 |
| **MCU + BLE 5** | `U12` | `MDBT50Q-1MV2` | Raytac Nordic `nRF52840` Module (FCC/CE, PCB Antenna, USB, `1 MB` Flash) | 1 | \$9.80 |
| **OTA / Buf Flash**| `U13` | `W25Q64JVSSIQ` | Winbond `8 MB` QSPI NOR Flash (BLE OTA Dual-Slot + SD Shock Buffer), SOIC-8 | 1 | \$1.20 |
| **Master Clock** | `Y1` | `ASE-2.048MHz-LC-T` | Abracon $2.048\text{ MHz}$ $\pm 25\text{ ppm}$ Low-Jitter CMOS Oscillator | 1 | \$1.90 |
| **USB Isolator** | `U14` | `ISOUSB111DWXR` | TI $5\text{ kV}_{\text{rms}}$ Isolated Full-Speed USB 2.0 Repeater, SOIC-16 | 1 | \$9.50 |
| **Iso 5V DC/DC** | `U15` | `R05P205S` | RECOM $2\text{ W}$ $5\text{ kV}_{\text{rms}}$ $2\times\text{MOPP}$ Low-Capacitance Isolated DC/DC | 1 | \$11.50 |
| **Charger & Gauge**| `U16, U17`| `BQ24074RGTR` + `MAX17048G+` | TI Power-Path Li-Ion Charger + ADI `I2C` Fuel Gauge | 1+1 | \$4.80 |
| **Bipolar Supply** | `U18` | `LM27762DSSR` | TI $\pm 2.50\text{ V}$ Low-Noise Charge Pump + Dual LDOs, WSON-12 | 1 | \$3.90 |
| **3.3V Regulators**| `U19, U20`| `TPS63802DLAR` + `TLV75533PDBVR`| Digital Buck-Boost ($3.3\text{ V}$) + Dedicated SD Card LDO ($3.3\text{ V}$) | 1+1 | \$3.40 |
| **Triggers & Logic**| `U21–U23, U25` | `SFH 203 P` + `TLV3201` + `MCP4018` + `SN74LVC2G17` + `SN74LVC1G32` | Photodiode + Comparator + `I2C` Pot + Dual Schmitt Trigger + 2-Input OR Gate | Set | \$4.40 |
| **Headers, Passives & LiPo** | — | $2\times 10$ `2.54 mm` Headers + `0805` `56.2k`/`100k` `0.1%` + `0603` `C0G` + `1500 mAh` LiPo | No `DB25` or custom shielded harness needed in v1.0 | 1 | \$18.00 |
| **Total Component BOM** | | | **Single Unit Component Cost (excluding PCBWay fab/assembly fee)** | | **~\$173.20** |

---

## 8. Software Stack & Electrode Characterization Protocol

* **Firmware (`nRF52840` — Zephyr / PlatformIO)**: Hardware `PPI->SPIM` acquisition, 9-point RC-calibrated Goertzel AC lead-off impedance sweep (`7.8 Hz – 4 kHz`, subtracting `2 × 56.2 kΩ` and applying RC dummy gain/phase calibration), concurrent BLE 5.0 2M PHY streaming + Isolated USB-C CDC + FatFs `BDF+` SD logging, and BLE/USB OTA DFU.
* **Host Python Suite (`eeg-eep-studio`)**: `Lab Streaming Layer` (`pylsl`) outlet + `MNE-Python` automated pipeline comparing `CH1–4` (PEDOT:PSS/Ag+DES) vs. `CH5–8` (Commercial Gold Standard) across:
  1. **Bench Unbalanced RC Phantom & Impedance Calibration**: $5\text{ k}\Omega \parallel 47\text{ nF}$ vs. $50\text{ k}\Omega \parallel 10\text{ nF}$ $50/60\text{ Hz}$ rejection check plus `0.1%` / `C0G` RC dummy calibration curve for $|Z_{\text{LOFF}}(f)|$.
  2. **$0\text{–}8\text{ h}$ Hydration & Drift Tracking**: Automated 15-minute 9-frequency calibrated AC lead-off $|Z_{\text{LOFF}}(f)|$ + DC half-cell offset logging alongside ambient `T/RH%`.
  3. **Simultaneous Scalp Benchmarks**: Eyes-Closed/Eyes-Open Occipital Alpha ($8\text{–}12\text{ Hz}$) SNR & correlation, plus photodiode-locked VEP/SSVEP phase coherence (`1,000 SPS`).

---

## 9. Phased Execution Roadmap (KiCad 10 + MCP + PCBWay)

1. **Phase 1 — Cloud Environment & Repo Setup (Current Step)**: Install & persist **KiCad `10.0.8`**, **KiCad 10 IPC API MCP Server (`kicad-mcp-kipy` & `KiCAD-MCP-Server`)**, `ngspice-42`, `gcc-arm-none-eabi` / `west` / `platformio`, and Python EEG/EIS packages in `/home/antigravity/env-setup.sh`.
2. **Phase 2 — KiCad 10 Hierarchical Schematics & SPICE**: Capture `EEG-EEP-8C.kicad_pro` (`AFE_Input_Block`, `ADS1299_Core`, `Power_Iso_USBC`, `nRF52840_Triggers_SD`), run `kicad-cli sch erc`, and verify CMRR, DRL phase margin, and switched-AAF lead-off accuracy in `ngspice`.
3. **Phase 3 — KiCad 10 4-Layer PCB Layout & PCBWay Turnkey Package**: Apply `PCBWay_4L_Standard.kicad_dru` (`6 mil` track/space, `0.30/0.60 mm` vias, Green LPI, Top-only SMT, $5\text{ mm}$ breakaway rails + $3\times$ fiducials), utilize KiCad 10 **PCB Design Blocks** for matched $8\times$ AFE channel routing, pass zero-error `kicad-cli pcb drc`, and export PCBWay Gerbers, Excellon drills, Centroid PnP CSV, and Turnkey BOM CSV.
4. **Phase 4 — `nRF52840` Firmware & Python Characterization Suite**: Implement DMA acquisition, 9-point RC-calibrated AC lead-off sweep, BLE/USB/SD transports, and `MNE-Python` analysis scripts.
5. **Phase 5 — PCBWay PCBA Bring-Up & DES vs. Commercial Trials**: Validate the 22 test points, run internal `ADS1299` square-wave self-test, calibrate `LOFF` against precision RC dummy loads, and execute comparative scalp recordings.
