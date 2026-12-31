# STM32 Blue Pill Pro (V2.0) — Manufacturing-Ready 2-Layer PCB

A pin-for-pin compatible, **manufacturing-ready hardware redesign** of the classic **STM32F103C8T6 Blue Pill** development board in **KiCad 10**, preserving the exact standard **40-pin Blue Pill header pinout and mechanical footprint** (`22.86 × 53.34 mm`, `15.240 mm / 0.600"` row pitch) on a cost-effective **2-layer, 1.6 mm FR-4** stackup with **100% single-sided Top (`F.Cu`) SMD assembly**.

> **Carrier Board Orientation Warning:** While the 40-pin `J4` / `J5` pinout matches the Original Blue Pill pin-for-pin, the **USB-C connector (`J1`) sits at the `VBAT (+3V3) / +5V` end — rotated 180° opposite to the Micro-USB end of legacy Blue Pill boards**. Always align third-party carrier sockets using the silkscreen pin labels (`+5V`, `GND`, `+3V3`, `PC13`, `PB12`), **not** by connector end.

| Isometric 3D View | Top View (`F.Cu` — All SMD + USB-C + SWD) | Bottom View (`B.Cu` — GND Pour & THT Headers) |
| :---: | :---: | :---: |
| ![Isometric 3D](manufacturing/PCB%20Iso%203D.png) | ![Top 3D](manufacturing/PCB%20Top%203D.png) | ![Bottom 3D](manufacturing/PCB%20Bottom%203D.png) |

> **Verification Status (`KiCad 10.0.7 CLI`):** `0 ERC Electrical Errors` · `0 DRC Errors` · `0 Non-Library Warnings` · `0 Unconnected Items` · `0 Schematic Parity Mismatches`  
> **Hardware Status:** **Design Verified Only — Physical Fabrication & Hardware Bring-Up Pending** *(see [Validation Status](#9-validation-status--hardware-bring-up-checklist))*  
> **Documents:** [Schematic PDF](manufacturing/STM32%20BluePill%20Pro%20V2.0%20Schematic.pdf) · [Design Changes Report](reports/Design%20Changes%20Report.md) · [BOM Verification](reports/BOM%20Verification%20Report.md) · [Footprint Audit](reports/Footprint%20Audit%20Report.md) · [Manufacturing Guide](manufacturing/Manufacturing%20README.md) · [Brand Logo Footprint](Logo.pretty/Sefeldin%20Logo.kicad_mod)

---

## 1. Project Overview

Legacy third-party STM32 Blue Pill clones suffer from fragile Micro-USB connectors, high-dropout `AMS1117` LDOs, missing USB/power protection, incorrect USB `D+` pull-up resistors (`10 kΩ` instead of `1.5 kΩ`), noisy `VDDA` routing, and bulky bootloader headers. **STM32 Blue Pill Pro V2.0** addresses these flaws with verified JLCPCB/PCBWay sourcing, single-sided PCBA, and clean `0`-via HSE clock routing:

| Feature | Legacy STM32 Blue Pill | STM32 Blue Pill Pro (V2.0) |
|---|---|---|
| **40-Pin Pinout & Orientation** | Micro-USB @ `PB12` end, `J4`/`J5` pinout | **40-pin Blue Pill pin-for-pin compatible** (`J4`/`J5` identical), **USB-C @ `VBAT/+5V` end** (180° opposite Micro-USB — align by silkscreen labels) |
| **USB Interface** | Micro-USB 2.0 (often unshielded) | **16-pin USB-C** (`TYPE-C-31-M-12`, `C165948`) with dual `5.1 kΩ` `CC1/CC2` pull-down resistors (`R2, R3`) |
| **Power & ESD Protection** | None | **`500 mA` Hold / `1.0 A` Trip 1206 PTC** (`F1`), **`40 V / 1 A` Schottky** (`D1`), **`USBLC6-2SC6`** ESD array (`U3`) |
| **3.3 V LDO Regulator** | `AMS1117-3.3` (~`1.1–1.3 V` dropout, ~`5 mA` $I_Q$) | **`AP2112K-3.3TRG1`** (~`250 mV` dropout, `55 µA` $I_Q$, `600 mA` peak / `~350–400 mA` cont. thermal limit) |
| **USB D+ Enumeration** | Often wrong (`10 kΩ` / `4.7 kΩ`) | Exact **`1.5 kΩ`** pull-up (`R4`) on `/PA12` to `+3V3` |
| **Analog Filtering (`VDDA`)** | Tied directly to noisy `+3V3` | **`600 Ω @ 100 MHz` `0603` Ferrite Bead (`FB1`)** + `1 µF` (`C6`) + `100 nF` (`C1`, `4.06 mm` pad-to-pad from `U1.9`) |
| **VDD Decoupling (`Pin 36`)** | Shared/distant bypass | Dedicated `100 nF` (`C4`) at **`3.27 mm` pad-to-pad** from `U1.36 (VDD)` with local GND via |
| **HSE / LSE Oscillators** | Unmatched crystal load capacitance | **ST AN2867-verified:** `8 MHz` 3225-4P (`C7/C8 = 30 pF`, `0` vias → `GM ≈ 49.5×`) + **`6 pF` `32.768 kHz`** (`C9/C10 = 6.8 pF` → `GM ≈ 7.9×`) |
| **SWD Debug Header (`J3`)** | `1x04` (`3V3, DIO, CLK, GND`) | **`1x05` right-angle header** (`3V3, SWDIO, SWCLK, GND, NRST` — CST `C18213727`) |
| **Boot / Reset Control** | 2×3 header jumpers | Top-mounted tactile **`RESET` (`SW1`)** & **`BOOT0` (`SW2`)** buttons (`Omron B3U-1000P`) + `1 kΩ` protection (`R9`) |
| **PCBA / Assembly Strategy** | Mixed / unverified BOM | **Single-Sided Top SMT (`F.Cu`)** (`36` SMD parts + `3` fiducials) with **isolated THT BOM** (`J3, J4, J5`) |
| **Back Silkscreen Branding** | Generic / none | Custom vectorized Arabic logo (**سيف الدين الصادق**, `B.Silkscreen`, reusable [`Logo.pretty/Sefeldin Logo.kicad_mod`](Logo.pretty/Sefeldin%20Logo.kicad_mod)) |

---

## 2. Hardware Architecture & Pinout

- **MCU Orientation:** `U1` (`STM32F103C8T6`, `LQFP-48`) is rotated `-45°` (`315°` in CPL) to minimize cross-board signal swaps between left (`J4`) and right (`J5`) headers while keeping decoupling caps (`C1–C5, COUT1`) close to all `VDD`/`VDDA` pins.
- **Boot & Reset Circuitry:**
  - `NRST` (`U1.7`): `10 kΩ` pull-up (`R5`), `100 nF` filter capacitor (`C11`), tactile switch `SW1`, routed to `J3.5 (NRST)` & `J4.17`.
  - `BOOT0` (`U1.44`): `10 kΩ` pull-down (`R6`); pressing `SW2` drives `BOOT0` HIGH through `R9 (1 kΩ)` series resistor. Hold `BOOT0`, press/release `RESET`, release `BOOT0` to enter the UART1 System Bootloader (`PA9/PA10`).
  - `PB2 / BOOT1` (`U1.20`): `10 kΩ` pull-down (`R7`) keeps `BOOT1 = 0`.
- **Indicator LEDs:** `D2` Red Power LED on `+3V3` (`R1 = 1 kΩ`); `D3` Blue User LED on **`PC13`** (Active-LOW sink via `R8 = 680 Ω`).

### Pinout Tables (`Top View` — `USB-C` at TOP Edge, `SWD` at BOTTOM Edge)

#### Dual 20-Pin Breadboard Headers (`J4` Left / `J5` Right — `15.240 mm` Row Pitch)

| Pin | `J4` (Left Header, Top → Bottom) | `J5` (Right Header, Top → Bottom) | Pin *(from J5 Bottom)* |
| :---: | :--- | :--- | :---: |
| **1** | `+3V3` *(VBAT slot, tied to 3.3 V)* | `+3V3` | **20** |
| **2** | `PC13` *(Onboard Blue LED `D3`, active-LOW)* | `GND` | **19** |
| **3** | `PC14` *(OSC32_IN / LSE Crystal)* | `+5V` *(Schottky-protected from `VBUS`)* | **18** |
| **4** | `PC15` *(OSC32_OUT / LSE Crystal)* | `PB9` | **17** |
| **5** | `PA0` | `PB8` | **16** |
| **6** | `PA1` | `PB7` *(I2C1_SDA)* | **15** |
| **7** | `PA2` | `PB6` *(I2C1_SCL)* | **14** |
| **8** | `PA3` | `PB5` | **13** |
| **9** | `PA4` | `PB4` | **12** |
| **10** | `PA5` | `PB3` | **11** |
| **11** | `PA6` | `PA15` | **10** |
| **12** | `PA7` | `PA12` *(USB D+ + `1.5 kΩ` pull-up)* | **9** |
| **13** | `PB0` | `PA11` *(USB D-)* | **8** |
| **14** | `PB1` | `PA10` *(UART1_RX)* | **7** |
| **15** | `PB10` | `PA9` *(UART1_TX)* | **6** |
| **16** | `PB11` | `PA8` | **5** |
| **17** | `NRST` | `PB15` | **4** |
| **18** | `+3V3` | `PB14` | **3** |
| **19** | `GND` | `PB13` | **2** |
| **20** | `GND` | `PB12` | **1** |

*(Rotating the board 180° brings `J5.1 (PB12)` to Top-Left and `J4.20 (GND)` to Bottom-Right — exact 40-pin electrical & mechanical match to a legacy Blue Pill carrier socket, with `USB-C` on the bottom end.)*

#### SWD Debug Interface (`J3` Bottom Edge — `1x05` `2.54 mm` Right-Angle Header)

| Pin | Signal | Silkscreen Label | Connection |
| :---: | :--- | :--- | :--- |
| **1** | `+3V3` | `3V3` | Main `3.3 V` Target Reference (`VTref`) |
| **2** | `SWDIO` | `DIO` | `U1.34 (PA13)` |
| **3** | `SWCLK` | `CLK` | `U1.37 (PA14)` |
| **4** | `GND` | `G` | Ground Reference |
| **5** | `NRST` | `RST` | `U1.7 (NRST)` Hardware Reset |

---

## 3. Main Components (Verified V2.0 BOM Summary)

Separated CSVs: [`BOM SMT JLCPCB.csv`](manufacturing/BOM%20SMT%20JLCPCB.csv) (`36` SMT parts) · [`BOM THT Optional.csv`](manufacturing/BOM%20THT%20Optional.csv) (`3` THT headers) · [`BOM Full V2.0.csv`](manufacturing/BOM%20Full%20V2.0.csv) (`39` total parts).

| Ref(s) | Function | Manufacturer | Verified MPN | LCSC | Package | Assembly |
|---|---|---|---|---|---|---|
| `U1` | ARM Cortex-M3 MCU (`64 KB` Flash) | STMicroelectronics | `STM32F103C8T6` | `C8734` | LQFP-48 | SMT (Top) |
| `U2` | Low-Dropout `3.3 V` LDO | Diodes Inc. | `AP2112K-3.3TRG1` | `C51118` | SOT-23-5 | SMT (Top) |
| `U3` | USB ESD Protection Array | STMicroelectronics | `USBLC6-2SC6` | `C7519` | SOT-23-6 | SMT (Top) |
| `J1` | USB 2.0 Type-C 16-Pin | HRO Electronics | `TYPE-C-31-M-12` | `C165948` | USB-C 16P | SMT (Top) |
| `F1` | Resettable PTC (`500 mA` Hold / `1 A` Trip) | Jinrui | `JK-nSMD050-30` | `C720075` | `1206` | SMT (Top) |
| `D1` | Schottky Blocking Diode (`40 V / 1 A`) | JSCJ | `B5819W SL` | `C8598` | `SOD-123` | SMT (Top) |
| `FB1` | Analog Ferrite Bead (`600 Ω @ 100 MHz`) | Sunlord | `GZ1608D601TF` | `C1002` | `0603` | SMT (Top) |
| `HSE1` | `8.000 MHz` HSE Crystal (`20 pF`, `±10 ppm`) | YXC | `X32258MSB4SI` | `C2682774` | `3225-4P` | SMT (Top) |
| `LSE1` | `32.768 kHz` RTC Crystal (`6 pF`) | Seiko Epson | `Q13FC13500049` | `C95361` | `3215-2P` | SMT (Top) |
| `SW1, SW2` | Reset & Boot Tactile Switches | Omron | `B3U-1000P` | `C231329` | `3.0×2.5 mm` | SMT (Top) |
| `D2, D3` | Red PWR & Blue `PC13` LEDs | Hubei Kento | `KT-0603R` / `KT-0603B` | `C2286` / `C2288` | `0603` | SMT (Top) |
| `C7, C8` | HSE Load Capacitors (`30 pF` C0G) | Fenghua | `0603CG300J500NT` | `C1658` | `0603` | SMT (Top) |
| `C9, C10` | LSE Load Capacitors (`6.8 pF` C0G) | Fenghua | `0603CG6R8C500NT` | `C1679` | `0603` | SMT (Top) |
| `J3` | SWD 5-Pin Right-Angle Header | CST | `CS-1110-1X5(L10.8)PA6T` | `C18213727` | `1x05` R/A THT | THT (Optional) |
| `J4, J5` | GPIO 20-Pin Vertical Headers | BOOMELE | `2.54-1*20P` | `C50981` | `1x20` Vert THT | THT (Optional) |

---

## 4. Power Architecture & Thermal Budget

```
USB-C VBUS (5.0 V typ) ─► F1 (JK-nSMD050-30 PTC) ─► D1 (B5819W SL Schottky) ─► +5V Rail (J5.18 / CIN1 10 µF)
                                                                                     │
                                                                                     ▼
                                               U2 (AP2112K-3.3TRG1) ──► +3V3 Rail (COUT2 10 µF + COUT1 100 nF)
                                                                                     │
                                                         ┌───────────────────────────┴───────────────────────┐
                                                         ▼                                                   ▼
                                            Digital VDD & GPIOs                                 FB1 (600 Ω @ 100 MHz)
                                         (C2–C4 100 nF, C5 4.7 µF)                              ──► VDDA (C6 1 µF + C1 100 nF)
```

- **Voltage Drop & Headroom:** At `5.0 V` USB `VBUS` (`350–500 mA` draw), `F1` (`0.15 Ω` min) and `D1` (`Vf ≈ 0.45 V`) drop $V_{\text{IN}} \approx 4.3\text{–}4.45\text{ V}$. `AP2112K-3.3` (`250 mV` typ dropout) maintains regulated `3.3 V` down to `VBUS ≈ 4.3 V`. External `5 V` on `J5.18 (+5V)` bypasses `F1` and is blocked by `D1` from back-feeding `VBUS`.
- **Thermal Operating Ceiling (SOT-23-5, $\theta_{JA} = 184^\circ\text{C/W}$):** At $T_A = 25^\circ\text{C}$ and $V_{\text{IN}} \approx 4.4\text{ V}$ ($\Delta V = 1.1\text{ V}$), capping $T_J \le 100^\circ\text{C}$ limits dissipation to $P_{\max} \approx 0.41\text{ W}$, i.e., **`~350–400 mA` continuous `3.3 V` draw** (`600 mA` applies to peak transients or lower $\Delta V$ only).
- **IPC-2152 Copper Widths (`1 oz` Cu, $\Delta T = 10^\circ\text{C}$):**

| Power Net | Measured Widths | Length-Weighted Avg | Total Length | Via Count | Notes |
|---|---|:---:|---:|:---:|---|
| `/VBUS` | `0.25–0.35 mm` | `0.316 mm` | `18.45 mm` | `2` | `0.35 mm` main trunk; `0.25 mm` branch to `U3.5` |
| `Net-(D1-A)` | **`0.40 mm`** | `0.400 mm` | `2.84 mm` | `0` | Exceeds `0.36 mm` min @ `1.0 A` PTC trip |
| `+5V` | **`0.40 mm`** | `0.400 mm` | `21.84 mm` | `0` | Exceeds `0.36 mm` min @ `1.0 A` PTC trip |
| `+3V3` | `0.20–0.30 mm` | `0.258 mm` | `176.90 mm` | `19` | `37` segs @ `0.30 mm`, `274` @ `0.25 mm`, `4` fine pad taps @ `0.20–0.22 mm`; **ZERO `0.15 mm` segs** |
| `/VDDA` | **`0.28 mm`** | `0.280 mm` | `15.12 mm` | `2` | Filtered analog supply (`< 5 mA` load) |

---

## 5. PCB Design Details (Measured Final V2.0 Layout)

All metrics below are **directly measured** from the committed [`STM32 Deve. Board.kicad_pcb`](STM32%20Deve.%20Board.kicad_pcb) via KiCad `10.0.7`:

- **Ground Pour Continuity (2-Layer Reality):**
  - **Bottom Layer (`B.Cu`):** Filled GND copper covers **`734.23 mm²` (`59.65%` of `1230.80 mm²` bbox)** across `5` islands, dominated by a **`700.66 mm²` (`56.93%`)** main pour (`406.74 mm` or `42.40%` of non-GND routing crosses `B.Cu` — honest 2-layer pour, not an unbroken 4-layer plane).
  - **Top Layer (`F.Cu`):** Filled GND copper covers **`553.19 mm²` (`44.95%`)**, carrying **`552.57 mm` (`57.60%`)** of non-GND signal routing.
  - **Ground Stitching:** **`45` GND stitching vias** (`0.55 / 0.30 mm` & `0.60 / 0.30 mm`) tie top and bottom ground pours tightly around USB-C, ESD, LDO, MCU (`U1.35`, `C4.2`), crystals, and SWD.
- **Decoupling & Analog `VDDA/VSSA`:**
  - `C4 (100 nF)` placed directly beside `U1.36 (VDD)` at **`3.27 mm` pad-to-pad** (`4.57 mm` routed, down from `7.27 mm` in Rev 2.1) with a dedicated local `GND` stitching via (`0.90 mm` from `C4.2`).
  - `C1 (100 nF)` sits beside `U1.8/U1.9` (`4.06 mm` `C1.1↔U1.9`, `3.31 mm` `C1.2↔U1.8` pad-to-pad); `C6 (1 µF)` = `7.24 mm` pad-to-pad.
- **Oscillator Routing & Unified ST AN2867 Margin (`C0=5 pF` HSE / `C0=1.3 pF` LSE):**
  - **`HSE1` (`8 MHz`, `3225-4P`):** Placed directly beside `U1.5/U1.6` (`5.78 mm` avg pad distance), with `C7`/`C8` un-crossed (`C7` right, `C8` left). **BOTH legs route strictly on `F.Cu` with `0` vias:**
    - `/PD0`: `C7.1 ↔ HSE1.3 = 2.02 mm` (`0` vias), `HSE1.3 ↔ U1.5 = 7.18 mm` (`0` vias); total net `9.38 mm`.
    - `/PD1`: `C8.1 ↔ HSE1.1 = 3.41 mm` (`0` vias, down from `13.2 mm` / `2` vias in Rev 2.1), `HSE1.1 ↔ U1.6 = 5.78 mm` (`0` vias); total net `10.12 mm`.
    - Startup margin: $g_{m,\text{crit}} \approx 0.505\text{ mA/V}$ vs. $25\text{ mA/V}$ → **`GM ≈ 49.5×`**.
  - **`LSE1` (`32.768 kHz`, `6 pF`):** Placed in the upper-left clock zone above `HSE1` with un-crossed `C9`/`C10` load caps:
    - `/PC15`: `C9.1 ↔ LSE1.1 = 1.56 mm` (`0` vias), `LSE1.1 ↔ U1.4 = 12.83 mm` (**`0` vias**), `J4.4` tap = `6.07 mm` (`0` vias — **`0` total vias on `/PC15`**!).
    - `/PC14`: `C10.1 ↔ LSE1.2 = 1.72 mm` (`0` vias), `LSE1.2 ↔ U1.3 = 15.66 mm` (`2` vias), `J4.3` tap = `6.78 mm` (`2` vias). Cap-to-crystal branch delta = **`0.16 mm`**.
    - Startup margin: $g_{m,\text{crit}} \approx 0.632\ \mu\text{A/V}$ vs. $5\ \mu\text{A/V}$ → **`GM ≈ 7.9×`**.
- **USB Full-Speed (`12 Mbps`) Routing:**
  - `J1 → U3` (ESD): `/D+ = 5.01 mm` (`0` vias), `/D- = 8.92 mm` (`0` vias) on `F.Cu`.
  - `U3 → U1` (MCU): `/PA12 (D+) = 20.95 mm` (`2` vias), `/PA11 (D-) = 21.55 mm` (`4` vias) → **`ΔL = 0.60 mm`** between `U3` and `U1` (plus `J5.8/J5.9` Blue Pill header taps and relocated `1.5 kΩ` `R4` pull-up branch).
  - **2-Layer Signal Integrity Note:** `1.6 mm` FR-4 2-layer stackup cannot achieve controlled `90 Ω` differential impedance (`~130–145 Ω` typ); acceptable at USB Full-Speed (`12 Mbps`, `83.3 ns` bit period).
- **Single-Sided SMT Assembly:** All **`36` SMD components, `J1`, `J3`, and `3` optical fiducials (`FID1–FID3`)** sit on `F.Cu` (`40 / 42` footprints); ONLY optional THT headers `J4, J5` enter from `B.Cu`.

---

## 6. Manufacturing Specifications (JLCPCB & PCBWay)

- **Stackup & Outline:** `22.86 × 53.34 mm` *(nominal centerline; `23.01 × 53.49 mm` stroke bbox)*, `2`-Layer FR-4, `1.6 mm`, `1 oz` Cu, Lead-Free HASL or ENIG.
- **Design Rules & Annular Ring:** Min track `0.150 mm`, min clearance `0.150 mm` (`Power` `0.160 mm`), vias `0.55 / 0.30 mm` (`148` total vias) → **`0.125 mm` annular ring**, **100% accepted under JLCPCB standard 2-layer capability** (`>= 0.075 mm` min annular ring on `0.30 / 0.45 mm` vias, **`\$0` drill surcharge**).
- **Order Package:** Upload [`STM32 BluePill Pro V2.0 Gerber Drill.zip`](manufacturing/STM32%20BluePill%20Pro%20V2.0%20Gerber%20Drill.zip), [`BOM SMT JLCPCB.csv`](manufacturing/BOM%20SMT%20JLCPCB.csv), and [`CPL JLCPCB PCBWay.csv`](manufacturing/CPL%20JLCPCB%20PCBWay.csv) (**Top Side Only**; inspect `U1`, `U3`, `J1` in JLCPCB 3D Preview before checkout).

---

## 7. Revision History

| Revision | Summary |
|---|---|
| **Rev 1.0** | Initial Blue Pill Pro prototype concept. |
| **Rev 2.0** | First USB-C + ESD + AP2112K + 3225 HSE layout (`86` vias). Audit exposed BOM LCSC mismatches, `0.16 mm` power traces, missing SWD `NRST`, and shifted `J4/J5` carrier short risk. |
| **Rev 2.1** | Restored 40-pin Blue Pill pinout + `1x05` SWD w/`NRST`, fixed 39 BOM items + split SMT/THT BOMs, widened power traces, cut `U3→U1` USB skew to `0.60 mm`, `C1` near `U1.9`, boosted GND vias (`46`), `0/0/0/0` DRC/ERC. |
| **V2.0** | **Final Public Manufacturing Release (with Back Silkscreen Logo):** Incorporates all internal audit optimizations (`0`-via `F.Cu` HSE routing, un-crossed `C9/C10` with `0` vias on `/PC15`, `C4` `3.27 mm` from `U1.36`, verified `J3 = C18213727`, unified AN2867 Gain Margins) plus custom vectorized Arabic logo (**سيف الدين الصادق**) on `B.Silkscreen` (`V2.0 (2026)`) and reusable [`Logo.pretty/Sefeldin Logo.kicad_mod`](Logo.pretty/Sefeldin%20Logo.kicad_mod); `0 / 0 / 0 / 0` verified. |

---

## 8. Known Limitations

1. **No Standalone Coin-Cell `VBAT` Header Pin:** Consistent with legacy Blue Pill boards, `J4` Pin 1 ties directly to `+3V3` (no Schottky OR-ing isolator). **Do NOT connect a coin cell directly to Pin 1.**
2. **Continuous `3.3 V` Thermal Cap (~`350–400 mA`):** SOT-23-5 dissipation limits sustained `3.3 V` draw from `5 V` USB to `~350–400 mA` @ $T_A = 25^\circ\text{C}$.
3. **Non-Impedance-Controlled 2-Layer USB Full-Speed:** Suitable strictly for USB Full-Speed (`12 Mbps`), not High-Speed.
4. **2-Layer Bottom Ground Pour (`59.65%`):** Local `B.Cu` signal traces (`42.40%` of non-GND length) traverse the back copper; not a solid 4-layer RF ground plane.
5. **Permanent `1.5 kΩ` USB `D+` Pull-Up (`R4`):** Fixed to `+3V3`; toggle `PA12` open-drain LOW in firmware to force host re-enumeration.
6. **Optional `PC14/PC15` Header Exposure:** Preserves Blue Pill `J4.3/J4.4` GPIO pinout; leave `J4.3/J4.4` unloaded on breadboards when using `32.768 kHz` LSE RTC (optional solder-cut or leaving external wires disconnected avoids capacitive loading).

---

## 9. Validation Status & Hardware Bring-Up Checklist

- **Current Status:** **Design Verified Only (`ERC = 0`, `DRC = 0`, `Non-Lib Warnings = 0`, `Unconnected = 0`, `Schematic Parity = 0`) — Physical Fabrication & Hardware Bring-Up Pending.** Recommended initial batch: **5 prototype units**.
- **First-Article Bring-Up Sequence:**
  1. Check continuity & rail isolation (`+3V3`↔`GND`, `+5V`↔`GND`, `VBUS`↔`GND`).
  2. Power via USB-C with `~100 mA` current limit; verify red `D2` LED and `+5V ≈ 4.55 V` unloaded / `+3V3 = 3.30 V ±2%`.
  3. Connect ST-Link v2 to `J3` (`3V3, SWDIO, SWCLK, GND, NRST`), confirm `STM32F103C8T6` ID `0x1BA01477`, test `PC13` LED (`D3`), `8 MHz` HSE, `32.768 kHz` LSE lock, and USB enumeration.
