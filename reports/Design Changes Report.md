# Engineering Design Changes Report — STM32 Blue Pill Pro (`V2.0` Final Release)

> **Deliverable Goal:** Upgrade STM32 Blue Pill Pro initial draft to final **`V2.0`** (`STM32F103C8T6`, 2-Layer `1.6 mm`, `22.86 × 53.34 mm`), eliminating electrical, mechanical, BOM, crystal/decoupling routing, and documentation defects without hardware overclaiming.  
> **Safety & Validation Status:** Design-Rule (`ERC = 0`, `DRC = 0`, `Non-Library Warnings = 0`, `Unconnected = 0`, `Schematic Parity = 0`) Verified Only — **Physical Fabrication & Hardware Bring-Up Pending**.

---

## 1. Master Engineering Change Log (`Rev 2.0 → Rev 2.1`)

| Issue | Original Design (`Rev 2.0`) | Modification (`Rev 2.1`) | Engineering Reason | Verification |
|---|---|---|---|---|
| **Blue Pill Pinout & Short-Circuit Hazard** (`J4, J5`) | `J4` omitted `PC14/PC15` (shifting GPIOs by 2 pins) & put `+3V3/+5V` on pins `19/20` (Original `GND` pins). | Rotated pin mapping 180° & restored **exact 40-pin Original Blue Pill pin-for-pin layout** on `J4`/`J5` (`15.240 mm` pitch), with USB-C `J1` at the `VBAT/+5V` end. | Eliminates lethal `+5V→GND` & `+3V3→GND` dead short when plugged into Original Blue Pill carrier boards (when aligned by silkscreen pin labels). | **PASS:** Pin-by-pin netlist audit & `0` Schematic Parity errors. |
| **SWD Header Missing `NRST`** (`J3`) | `1x04` horizontal header (`3V3, SWDIO, SWCLK, GND` only). | Upgraded to **`1x05` right-angle THT header** (`3V3, SWDIO, SWCLK, GND, NRST`). | Enables Hardware Connect-Under-Reset debugging & firmware recovery (`0.84 mm` clearance to `J4/J5`). | **PASS:** `DRC = 0` & `PCB Top 3D.png`. |
| **Wrong Switch IC in BOM** (`SW1, SW2`) | `C231850` (onsemi `LM311DR2G` SOIC-8 comparator). | Corrected to Omron **`B3U-1000P`** (`C231329`, `3.0×2.5 mm` SMD SPST). | Prevents impossible PCBA placement failure. | **PASS:** BOM ↔ Footprint ↔ Datasheet audit. |
| **Wrong HSE Package in BOM** (`HSE1`) | `C12674` (`HC-49S-SMD`, `11.4×4.7 mm`). | Corrected to YXC **`X32258MSB4SI`** (`C2682774`, `8 MHz`, `3225-4P`, `20 pF`, `±10 ppm`). | Matches PCB `Crystal_SMD_3225-4Pin` land pattern 1:1. | **PASS:** BOM ↔ Footprint audit & package check. |
| **Underrated PTC Fuse** (`F1`) | `C70065` (`nSMD010`, **`100 mA` Hold** / `250 mA` Trip). | Corrected to Jinrui **`JK-nSMD050-30`** (`C720075`, `500 mA` Hold / `1.0 A` Trip, `30 V`, `1206`). | Supports full USB `500 mA` power budget without nuisance tripping. | **PASS:** Power/Thermal analysis & `1206` footprint check. |
| **Ferrite Bead Size Mismatch** (`FB1`) | `C1017` (`GZ2012D601TF`, `0805`) on `0603` PCB pads. | Corrected to Sunlord **`GZ1608D601TF`** (`C1002`, `0603`, `600 Ω @ 100 MHz`, `200 mA` Basic). | `1:1` fit on existing `0603` pads; `40×` current margin for `< 5 mA` `VDDA` load. | **PASS:** BOM ↔ PCB pad check & JLCPCB Basic part. |
| **Blue LED LCSC Mismatch** (`D3`) | `KT-0603B` paired with `C72041` (Everlight LED). | Aligned to **`KT-0603B`** / **`C2288`** (Hubei Kento, `0603` Blue LED). | Eliminates MPN vs. LCSC part ambiguity during PCBA sourcing. | **PASS:** `BOM Verification Report.md`. |
| **Wrong `R8` Resistor Value (`68 kΩ`!)** | `C23231` (`68 kΩ`) instead of `680 Ω`. | Corrected to UNI-ROYAL `0603WAF6800T5E` **`C23228`** (`680 Ω`, JLCPCB Basic). | Delivers visible `~0.7 mA` forward current for `D3` (`KT-0603B`). | **PASS:** Schematic/BOM/LCSC 1:1 match. |
| **`LSE1` & `HSE1` Cap Matching** | `C32346` (`12.5 pF`) + `18 pF`; `C7/C8 = 22 pF`. | `LSE1` = Epson `Q13FC13500049` (`C95361`, `6 pF`) + `6.8 pF` (`C1679`); `HSE1` + `30 pF` (`C1658`). | Achieves $C_{L,\text{eff}} \approx 5.9\text{ pF}$ (`GM ≈ 7.9×`) & `20.0 pF` (`GM ≈ 49.5×`). | **PASS:** Unified ST AN2867 math & BOM parity. |
| **Mixed SMT/THT BOM & Power Widths** | THT inside SMT BOM; `0.16 mm` power trace bottlenecks. | Split BOMs (`36` SMT / `3` THT); widened `+5V` to `0.40 mm`, `+3V3` to `0.25–0.30 mm`, `/VDDA` to `0.28 mm`. | Clean single-sided PCBA & IPC-2152 current compliance. | **PASS:** `DRC = 0` & histogram check. |
| **Analog `VDDA` & USB `U3→U1` Skew** | `C1` `17.5 mm`; `U3→U1` skew `7.67 mm`. | Relocated `C1` beside `U1.8/9` (`4.06 mm` pad-to-pad); `U3→U1` coupled (`20.95 vs 21.55 mm`, `ΔL = 0.60 mm`). | Cuts `/VDDA` `-52%` & USB `U3→U1` skew `-92%`. | **PASS:** PCB measurements & `0` DRC errors. |

---

## 2. Rev 2.1 → Rev 2.2 Engineering Change Request (Independent Audit Fixes)

Five specific engineering improvements from independent technical review were executed and verified in **Rev 2.2**:

| Issue in Rev 2.1 | Rev 2.1 Observation | Rev 2.2 Modification | Engineering Reason | Rev 2.2 Verification |
|---|---|---|---|---|
| **1. Crossed HSE Caps (`C7, C8`) & Dual Vias on `/PD1`** | `C7 (/PD0)` and `C8 (/PD1)` were X-crossed; `C8.1 → HSE1.1` detoured `13.2 mm` and `/PD1` dropped `2` vias. | Swapped `C7` `(177.15, 80.20)` & `C8` `(174.05, 80.20)` so `/PD1` stays left and `/PD0` stays right; routed both strictly on `F.Cu` with **`0` vias**. | Direct crystal loop on `F.Cu` without reference-plane transitions reduces parasitic inductance/EMI. | **PASS:** `/PD1` `C8↔HSE1.1 = 3.41 mm` (`0v`), `HSE1.1↔U1.6 = 5.78 mm` (`0v`); `/PD0` `C7↔HSE1.3 = 2.02 mm` (`0v`), `HSE1.3↔U1.5 = 7.18 mm` (`0v`). |
| **2. Crossed LSE Caps (`C9, C10`)** | `C9 (/PC15)` and `C10 (/PC14)` crossed above `LSE1`; `/PC15` used `4` vias. | Swapped `C9` `(177.15, 78.00)` & `C10` `(174.05, 78.00)`; re-routed `/PC15` cleanly on `F.Cu` (**`0` vias**) while keeping `J4.3/J4.4` GPIO compatibility intact. | Eliminates crystal cap X-crossing and achieves `0.16 mm` cap-to-crystal branch symmetry. | **PASS:** `C9↔LSE1.1 = 1.56 mm` (`0v`), `C10↔LSE1.2 = 1.72 mm` (`0v`); `/PC15` `0` total vias; `J4.3/J4.4` preserved. |
| **3. Distant Decoupling at `U1.36 (VDD)`** | Closest `100 nF` decoupling cap to `U1.36` (`C4`) was `7.27 mm` away below `R4`. | Swapped `C4` `(184.45, 96.80)` & `R4` `(184.45, 100.05)`, added local `GND` stitching via `(185.40, 96.90)` and routed `R4.1` (`/PA12`) with 1 via (`5.8 mm` stub). | Moves `100 nF` high-frequency bypass `2.2×` closer to `U1.36` with a dedicated low-inductance GND via. | **PASS:** `C4.1 → U1.36 = 3.27 mm` pad-to-pad (`4.57 mm` routed); `DRC = 0`, `Unconn = 0`. |
| **4. Unresolvable `J3` LCSC `C49261201`** | `C49261201` did not resolve on LCSC catalog during audit. | Replaced `J3` in SCH, PCB, BOMs & reports with verified **CST `CS-1110-1X5(L10.8)PA6T`** (**`C18213727`**), `1x05` `2.54 mm` R/A header (THT Optional). | Ensures all 39 BOM lines map to valid LCSC part numbers. | **PASS:** Schematic ↔ PCB parity (`0` mismatches) & `BOM THT Optional.csv`. |
| **5. Documentation Precision & AN2867 Consistency** | `README.md` used `"canonical"` (despite 180° opposite USB end vs. legacy Blue Pill) & `"centered"` (`LSE1`), and `README` vs. `Design_Changes_Report` differed in $C_0$ `GM` values. | Removed `"canonical"` & `"centered"`; documented explicit USB-end reversal vs. legacy Blue Pill; unified ST AN2867 math (`C0=5 pF` HSE / `C0=1.3 pF` LSE); documented JLCPCB `0.125 mm` annular ring acceptance. | Ensures engineering transparency with one self-consistent set of measured values and calculations. | **PASS:** Verified line-by-line against `final_metrics_rev22.json`. |

---

## 3. Quantitative Design Calculations & Verification

### A. Power & Thermal Analysis (`USB VBUS → F1 → D1 → U2 AP2112K-3.3`)

1. **PTC Fuse `F1` (`JK-nSMD050-30`, `C720075`):**
   - $I_{\text{hold}} = 500\text{ mA}$, $I_{\text{trip}} = 1.0\text{ A}$, $V_{\max} = 30\text{ V}$, $R_{\min} = 0.15\ \Omega$, $R_{1\max} \approx 0.70\text{–}0.80\ \Omega$. Steady USB loads near `400–500 mA` remain below $I_{\text{trip}}$, while sustained fault currents $\ge 1.0\text{ A}$ trip `F1`.
2. **Schottky Diode `D1` (`B5819W SL`, `C8598`):**
   - Rated `40 V` / `1.0 A`; typical $V_F \approx 0.40\text{–}0.50\text{ V}$ at `350–500 mA`. Blocks external `5 V` applied to `J5.18 (+5V)` from back-feeding `VBUS` into a USB host.
3. **LDO Thermal Limit (`U2`, `AP2112K-3.3TRG1`, `SOT-23-5`):**
   - $V_{\text{IN}} = 2.5\text{–}6.0\text{ V}$ recommended (`6.5 V` max), $I_{\text{OUT,peak}} = 600\text{ mA}$, $\theta_{JA} = 184^\circ\text{C/W}$, OTP shutdown `160°C`.
   - Under `5.0 V` USB load (`V_IN ≈ 4.4 V`, $\Delta V = 1.1\text{ V}$) at $T_A = 25^\circ\text{C}$ and conservative $T_J \le 100^\circ\text{C}$:
     $$P_{\max} = \frac{100 - 25}{184} \approx 0.408\text{ W} \implies I_{\text{OUT,cont}} \approx \frac{0.408}{1.1} \approx \mathbf{370\text{ mA}}$$
   - **Conclusion:** Continuous `3.3 V` load is thermally capped at **`~350–400 mA`** (`600 mA` is peak/low-$\Delta V$ only).
4. **IPC-2152 Copper Widths (`1 oz` Outer Cu, $\Delta T = 10^\circ\text{C}$):**
   - `Net-(D1-A)` (`2.84 mm`) & `+5V` (`21.84 mm`): **`0.40 mm`** uniform (`0` vias) — exceeds `0.36 mm` min required at `1.0 A` PTC trip.
   - `/VBUS` (`18.45 mm`): `0.25–0.35 mm` (`0.316 mm` avg).
   - `+3V3` (`176.90 mm`): `0.30 mm` / `0.25 mm` trunks (`0.258 mm` avg, `0.20–0.22 mm` fine pad taps, **ZERO `0.15 mm` segments**).
   - `/VDDA` (`15.12 mm`): **`0.28 mm`** uniform.

### B. Unified Oscillator Startup Margin (`ST AN2867`)

Using conservative worst-case datasheet shunt capacitance $C_0$ across all reports:

1. **HSE (`8.000 MHz`, `HSE1` = YXC `X32258MSB4SI` / `C2682774`, $C_L = 20\text{ pF}$, `ESR = 80 Ω` max, $C_0 = 5.0\text{ pF}$ max):**
   - With `C7 = C8 = 30 pF` (`C1658`) and $C_{\text{stray}} \approx 5.0\text{ pF}$:
     $$C_{L,\text{eff}} = \frac{30 \times 30}{30 + 30} + 5.0 = \mathbf{20.0\text{ pF}}$$
   - $g_{m,\text{crit}} = 4 \cdot \text{ESR} \cdot (2\pi f)^2 \cdot (C_0 + C_L)^2 = 4 \cdot 80 \cdot (2\pi \cdot 8\times 10^6)^2 \cdot (25\times 10^{-12})^2 \approx \mathbf{0.505\text{ mA/V}}$
   - STM32F103 HSE $g_m \approx 25\text{ mA/V}$ → **`Gain Margin = 25 / 0.505 ≈ 49.5×`** ($\gg 5\times$ ST minimum).

2. **LSE (`32.768 kHz`, `LSE1` = Epson `Q13FC13500049` / `C95361`, $C_L = 6\text{ pF}$, `ESR = 70 kΩ` max, $C_0 = 1.3\text{ pF}$ conservative):**
   - With `C9 = C10 = 6.8 pF` (`C1679`) and $C_{\text{stray}} \approx 2.5\text{ pF}$:
     $$C_{L,\text{eff}} = \frac{6.8 \times 6.8}{6.8 + 6.8} + 2.5 = 3.4 + 2.5 = \mathbf{5.9\text{ pF}} \approx 6.0\text{ pF}$$
   - $g_{m,\text{crit}} = 4 \cdot 70000 \cdot (2\pi \cdot 32768)^2 \cdot (7.3\times 10^{-12})^2 \approx \mathbf{0.632\ \mu\text{A/V}}$
   - STM32F103 LSE $g_m \approx 5\ \mu\text{A/V}$ → **`Gain Margin = 5 / 0.632 ≈ 7.9×`** ($\gg 3\times$ ST minimum).

---

## 4. Measured Comparison Summary (Initial Draft vs. Final `V2.0`)

| Metric | Initial Draft (`_backup_rev2.0`) | Intermediate (`_backup_rev2.1`) | Final Public **`V2.0`** (w/ Back Logo) |
|---| :---: | :---: | :---: |
| Board Outline / Header Pitch | `22.86 × 53.34 mm` / `15.240 mm` | `22.86 × 53.34 mm` / `15.240 mm` | `22.86 × 53.34 mm` / `15.240 mm` |
| Blue Pill 40-Pin Pinout | Broken (shifted + shorted) | 40-pin compatible (`USB` @ VBAT end) | **40-pin compatible** (`USB` 180° opposite legacy) |
| SWD Header `J3` | `1x04` (no `NRST`) | `1x05` w/`NRST` (`C49261201`) | **`1x05` w/`NRST` (verified `C18213727`)** |
| All SMD Parts on Top (`F.Cu`) | `36` SMD Top | `36` SMD + `J1/J3/FID1-3` Top | **`36` SMD + `J1/J3/FID1-3` Top** |
| Total Via Count (`GND` Stitching Vias) | `86` (`27` GND) | `153` (`46` GND) | **`148` (`45` GND)** |
| `B.Cu` Filled GND Pour Area | `769.91 mm²` (`63.14%`) | `736.99 mm²` (`60.44%`) | **`734.23 mm²` (`59.65%`, `700.66 mm²` main)** |
| `U1.36 (VDD)` Nearest `100 nF` Cap (`C4`) | `> 7 mm` | `7.27 mm` | **`3.27 mm` pad-to-pad (`4.57 mm` routed)** |
| `/VDDA` Total Length (`C1.1→U1.9`) | `31.44 mm` (`17.53 mm`) | `15.12 mm` (`4.06 mm` pad-to-pad) | **`15.12 mm` (`4.06 mm` pad-to-pad)** |
| `/PD0` HSE (`C7↔HSE1.3` / `HSE1→U1.5`) | `13.50 mm` (`2v`) | `3.82 mm` (`0v`) / `7.57 mm` (`0v`) | **`2.02 mm` (`0v`) / `7.18 mm` (`0v`), `0` vias total** |
| `/PD1` HSE (`C8↔HSE1.1` / `HSE1→U1.6`) | `19.12 mm` (`2v`) | `13.2 mm` (`2v` total) | **`3.41 mm` (`0v`) / `5.78 mm` (`0v`), `0` vias total** |
| `LSE` Caps (`C9↔LSE1.1` / `C10↔LSE1.2`) | `3.11 mm` asymmetry | `3.61 vs 3.33 mm` (crossed) | **`1.56 vs 1.72 mm` (`0.16 mm` delta, un-crossed, `0v` on `/PC15`)** |
| USB `U3→U1` Skew (`PA12 vs PA11`) | `7.67 mm` | `0.60 mm` (`20.95 vs 21.55 mm`) | **`0.60 mm` (`20.95 vs 21.55 mm`)** |
| ERC / DRC / Unconnected / Parity | Multiple hazards | `0 / 0 / 0 / 0` | **`0 / 0 / 0 / 0`** *(excl. sandbox lib-table notices)* |
