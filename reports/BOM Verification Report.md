# BOM Verification Report — STM32 Blue Pill Pro V2.0

> **Scope:** Full 39-component schematic & PCB verification (`36` Top-side SMT + `3` THT headers), correction of all LCSC mismatches across `Rev 2.0 → V2.0` (including replacing unresolvable `J3` `C49261201` with verified `C18213727`), and 1:1 Schematic ↔ PCB ↔ BOM ↔ CPL synchronization check.  
> **Verification Method:** Datasheet cross-check, `kicad-cli pcb drc --schematic-parity` (`0` errors/warnings/mismatches), and programmatic comparison between [`STM32 Deve. Board.kicad_sch`](../STM32%20Deve.%20Board.kicad_sch), [`STM32 Deve. Board.kicad_pcb`](../STM32%20Deve.%20Board.kicad_pcb), [`BOM SMT JLCPCB.csv`](../manufacturing/BOM%20SMT%20JLCPCB.csv), [`BOM THT Optional.csv`](../manufacturing/BOM%20THT%20Optional.csv), and [`CPL JLCPCB PCBWay.csv`](../manufacturing/CPL%20JLCPCB%20PCBWay.csv).

---

## 1. Executive Summary of Corrections Applied (Initial Draft → `V2.0`)

| Ref(s) | Original Issue (`Rev 2.0 / 2.1`) | Verified Root Cause | Final Verified Part (MPN / Manufacturer / LCSC) | Package Match |
|---|---|---|---|---|
| `HSE1` | Critical Package Error (`Rev 2.0`) | `C12674` is an **HC-49S-SMD (`11.4 × 4.7 mm`)** crystal (`X49SM8MSD2SC`), incompatible with `SMD-3225-4P`. | **YXC `X32258MSB4SI`** / **`C2682774`** (`8.000 MHz`, `3225-4P`, $C_L = 20\text{ pF}$, $\pm 10\text{ ppm}$). | Exact (`3.2×2.5 mm`) |
| `F1` | Critical Rating Error (`Rev 2.0`) | `C70065` is **TECHFUSE `nSMD010`** (`100 mA` Hold / `250 mA` Trip). | **Jinrui `JK-nSMD050-30`** / **`C720075`** (`500 mA` Hold, `1.0 A` Trip, `30 V`, `Rmin = 0.15 Ω`). | Exact (`1206`) |
| `FB1` | Package Size Mismatch (`Rev 2.0`) | `C1017` is `0805` (`GZ2012D601TF`), whereas PCB uses `0603`. | **Sunlord `GZ1608D601TF`** / **`C1002`** (**JLCPCB Basic**, `600 Ω @ 100 MHz`, `200 mA`, `0.45 Ω` DCR). | Exact (`0603`) |
| `SW1, SW2` | Wrong Part Category (`Rev 2.0`) | `C231850` is **onsemi `LM311DR2G`** (SOIC-8 comparator IC). | **Omron `B3U-1000P`** / **`C231329`** (`SPST`, `3.0×2.5 mm` gull-wing SMD tactile). | Exact (`B3U-1000P`) |
| `D3` | MPN / LCSC Mismatch (`Rev 2.0`) | `C72041` is Everlight LED, conflicting with `KT-0603B`. | **Hubei Kento `KT-0603B`** / **`C2288`** (`0603` Blue LED). | Exact (`0603`) |
| `R8` | Critical Value Error (`Rev 2.0`) | `C23231` is **`68 kΩ`**, starving `PC13` Blue LED `D3` (`~7.4 µA`). | **UNI-ROYAL `0603WAF6800T5E`** / **`C23228`** (**JLCPCB Basic**, `680 Ω`, ±1%). | Exact (`0603`) |
| `LSE1, C9, C10` | ST AN2867 Margin Risk (`Rev 2.0`) | `C32346` ($C_L = 12.5\text{ pF}$) + `18 pF` yielded `GM < 3×` on STM32F103. | **Seiko Epson `Q13FC13500049`** / **`C95361`** ($C_L = \mathbf{6\text{ pF}}$) + **`0603CG6R8C500NT`** / **`C1679`** (`6.8 pF` C0G Basic → `GM ≈ 7.9×`). | Exact (`3215-2P`, `0603`) |
| `C7, C8` | HSE Load Cap Matching (`Rev 2.0`) | `22 pF` (`C1653`) yielded $16\text{ pF}$ vs. `20 pF` crystal rating. | **Fenghua `0603CG300J500NT`** / **`C1658`** (`30 pF` C0G Basic → `20.0 pF`, `GM ≈ 49.5×`). | Exact (`0603`) |
| `C1–C4, C11, COUT1` | MPN Alignment (`Rev 2.0`) | `C14663` is Yageo `CC0603KRX7R9BB104`, not Samsung. | Aligned Manufacturer (`Yageo`) & MPN (`CC0603KRX7R9BB104`) to **`C14663`**. | Exact (`0603`) |
| `J3` *(Updated in Rev 2.2!)* | Unresolvable LCSC `C49261201` (`Rev 2.1`) | Independent audit flagged `C49261201` unresolvable/missing on LCSC catalog (`Rev 2.1`). | Replaced in **Rev 2.2** with verified **CST `CS-1110-1X5(L10.8)PA6T`** / **`C18213727`** (`2.54 mm` `1x5P` R/A male pin header, THT Optional BOM). | Exact (`Header 1x05 R/A THT`) |
| `J4, J5` | Wrong Pin Count / Mixed BOM (`Rev 2.0`) | `C492401` (`1x02`) & mixed into SMT BOM. | **BOOMELE `2.54-1*20P`** / **`C50981`** isolated into [`BOM THT Optional.csv`](../manufacturing/BOM%20THT%20Optional.csv). | Exact (`Header 1x20 Vert THT`) |

---

## 2. Complete Verified V2.0 BOM (39 Components — 26 Line Items)

### A. SMT Assembly BOM (`BOM SMT JLCPCB.csv` — 36 Top-Side SMD Parts, 24 Line Items)

| Reference | Value | Manufacturer | MPN | LCSC Part Number | Package | Quantity | Assembly Type |
|---|---|---|---|---|---| :---: |---|
| `C1,C2,C3,C4,C11,COUT1` | `100nF` | Yageo | `CC0603KRX7R9BB104` | `C14663` | `0603` | 6 | SMT |
| `C5` | `4.7uF` | Samsung | `CL21A475KAQNNNE` | `C1779` | `0805` | 1 | SMT |
| `C6` | `1uF` | Samsung | `CL10A105KB8NNNC` | `C15849` | `0603` | 1 | SMT |
| `C7,C8` | `30pF` | Fenghua | `0603CG300J500NT` | `C1658` | `0603` | 2 | SMT |
| `C9,C10` | `6.8pF` | Fenghua | `0603CG6R8C500NT` | `C1679` | `0603` | 2 | SMT |
| `CIN1,COUT2` | `10uF` | Samsung | `CL21A106KAYNNNE` | `C15850` | `0805` | 2 | SMT |
| `D1` | `B5819W` | JSCJ | `B5819W SL` | `C8598` | `SOD-123` | 1 | SMT |
| `D2` | `RED (PWR)` | Hubei Kento | `KT-0603R` | `C2286` | `0603` | 1 | SMT |
| `D3` | `BLUE (PC13)` | Hubei Kento | `KT-0603B` | `C2288` | `0603` | 1 | SMT |
| `F1` | `500mA PTC` | Jinrui | `JK-nSMD050-30` | `C720075` | `1206` | 1 | SMT |
| `FB1` | `600R@100MHz` | Sunlord | `GZ1608D601TF` | `C1002` | `0603` | 1 | SMT |
| `HSE1` | `8MHz` | YXC | `X32258MSB4SI` | `C2682774` | `SMD-3225-4P` | 1 | SMT |
| `J1` | `USB_C_Receptacle_USB2.0_16P` | Korean Hroparts Elec | `TYPE-C-31-M-12` | `C165948` | `USB-C 16P (TYPE-C-31-M-12)` | 1 | SMT |
| `LSE1` | `32.768kHz 6pF` | Seiko Epson | `Q13FC13500049` | `C95361` | `SMD-3215-2P` | 1 | SMT |
| `R1,R9` | `1kΩ` | UNI-ROYAL | `0603WAF1001T5E` | `C21190` | `0603` | 2 | SMT |
| `R2,R3` | `5.1kΩ` | UNI-ROYAL | `0603WAF5101T5E` | `C23186` | `0603` | 2 | SMT |
| `R4` | `1.5kΩ` | UNI-ROYAL | `0603WAF1501T5E` | `C22843` | `0603` | 1 | SMT |
| `R5,R6,R7` | `10kΩ` | UNI-ROYAL | `0603WAF1002T5E` | `C25804` | `0603` | 3 | SMT |
| `R8` | `680Ω` | UNI-ROYAL | `0603WAF6800T5E` | `C23228` | `0603` | 1 | SMT |
| `SW1` | `RESET` | Omron | `B3U-1000P` | `C231329` | `B3U-1000P (3.0x2.5mm)` | 1 | SMT |
| `SW2` | `BOOT0` | Omron | `B3U-1000P` | `C231329` | `B3U-1000P (3.0x2.5mm)` | 1 | SMT |
| `U1` | `STM32F103C8T6` | STMicroelectronics | `STM32F103C8T6` | `C8734` | `LQFP-48` | 1 | SMT |
| `U2` | `AP2112K-3.3` | Diodes Incorporated | `AP2112K-3.3TRG1` | `C51118` | `SOT-23-5` | 1 | SMT |
| `U3` | `USBLC6-2SC6` | STMicroelectronics | `USBLC6-2SC6` | `C7519` | `SOT-23-6` | 1 | SMT |

### B. Optional THT Headers BOM (`BOM THT Optional.csv` — 3 THT Headers, Excluded from PCBA)

| Reference | Value | Manufacturer | MPN | LCSC Part Number | Package | Quantity | Assembly Type |
|---|---|---|---|---|---| :---: |---|
| `J3` | `Conn_01x05` | CST | `CS-1110-1X5(L10.8)PA6T` | `C18213727` | `Header 1x05 2.54mm R/A THT` | 1 | THT (Optional) |
| `J4,J5` | `Conn_01x20` | BOOMELE | `2.54-1*20P` | `C50981` | `Header 1x20 2.54mm Vert THT` | 2 | THT (Optional) |

---

## 3. Five-Way Parity Matrix (Schematic ↔ PCB ↔ BOM ↔ CPL ↔ JLCPCB)

| Check | Result | Evidence |
|---|---|---|
| Schematic vs. PCB Footprint ID & Value Match | **PASS (`39 / 39`)** | Programmatic assertion across all 39 BOM symbols + `3` fiducials (`FID1–FID3`) = `42` PCB footprints |
| `kicad-cli pcb drc --schematic-parity` | **PASS (`0` mismatches)** | [`DRC Report.json`](DRC%20Report.json) (`"schematic_parity": []`) |
| SMT BOM vs. CPL Designator Parity | **PASS (`36 / 36`)** | `set(BOM SMT) == set(CPL) == 36`; every CPL row on `Layer = top` |
| THT / Fiducial Isolation from SMT Files | **PASS** | `J3, J4, J5` isolated into `BOM THT Optional.csv`; `FID1–3` marked board-only / exclude from BOM & POS |
| Single-Sided SMT Verification | **PASS** | All `36` SMT parts + `J1` + `J3` + `FID1–3` placed on `F.Cu` (`40 / 42`); ONLY THT headers `J4, J5` on `B.Cu` |

> **Pre-Order Action:** Verify live LCSC stock for Extended parts (`C2682774`, `C720075`, `C95361`, `C231329`, `C7519`, `C51118`, `C8734`, `C165948`) on JLCPCB at the moment of checkout and visually confirm component rotation in JLCPCB's 3D Assembly Preview.
