# Footprint Audit Report — STM32 Blue Pill Pro V2.0

> **Scope:** Dimensional, pad/drill, layer, and KiCad 10 `.pretty` library verification across all **42** PCB footprints (`36` Top SMD + `3` THT headers + `3` Top Fiducials).  
> **Policy Applied:** Do **NOT** run global `Update Footprints from Library`; preserve intentional DFM/mechanical customizations while verifying copper/drill accuracy against manufacturer datasheets.

---

## 1. Critical Footprint Verification Against Component Datasheets

| Ref(s) | MPN & Package | PCB Footprint ID | Key Measured PCB Land / Drill Geometry | Datasheet Match & Verification Notes |
|---|---|---|---|---|
| `J1` | HRO `TYPE-C-31-M-12` (USB-C 16P) | `Connector_USB:USB_C_Receptacle_HRO_TYPE-C-31-M-12` | `22` pads total: `16` SMD pins (`0.60 × 1.45 mm` / `0.30 × 1.45 mm` split power/signal) + `4` plated shield slots + `2` NPTH alignment holes (`0.65 mm`) | **VERIFIED.** Matches HRO `TYPE-C-31-M-12` land pattern (`C165948`). Overhangs top edge cleanly with valid 3D STEP model linked. |
| `U1` | ST `STM32F103C8T6` (LQFP-48) | `Package_QFP:LQFP-48_7x7mm_P0.5mm` | `48` SMD pads, `0.30 × 1.475 mm`, `0.50 mm` pitch, `45°` (`315.0°`) diagonal routing orientation | **VERIFIED.** Matches STMicroelectronics LQFP-48 (`7 × 7 mm`, `0.5 mm` pitch) IPC-7351B nominal land pattern (`C8734`). |
| `U2` | Diodes Inc. `AP2112K-3.3TRG1` | `Package_TO_SOT_SMD:SOT-23-5` | `5` SMD pads, `1.325 × 0.60 mm`, Pin 1=`VIN`, 2=`GND`, 3=`EN`, 4=`NC`, 5=`VOUT` | **VERIFIED.** Matches Diodes `AP2112K` `SOT-23-5` pinout and land pattern (`C51118`). |
| `U3` | ST `USBLC6-2SC6` | `Package_TO_SOT_SMD:SOT-23-6` | `6` SMD pads, `1.325 × 0.60 mm`, Pin 1=`D-`, 2=`GND`, 3=`D+`, 4=`PA12`, 5=`VBUS`, 6=`PA11` | **VERIFIED.** Flow-through SOT-23-6 ESD protection pinout matches ST `USBLC6-2SC6` datasheet (`C7519`). |
| `HSE1` | YXC `X32258MSB4SI` (`8 MHz`) | `Crystal:Crystal_SMD_3225-4Pin_3.2x2.5mm` | `4` SMD pads, `1.40 × 1.20 mm` (`Pin 1/3 = Xtal`, `Pin 2/4 = GND` case shield) | **VERIFIED.** LCSC corrected from `HC-49S` (`C12674`) to exact **`3225-4P` `C2682774`** matching this footprint 1:1. |
| `LSE1` | Epson `Q13FC13500049` (`32.768 kHz`) | `Crystal:Crystal_SMD_3215-2Pin_3.2x1.5mm` | `2` SMD pads, `1.00 × 1.80 mm` | **VERIFIED.** Matches Seiko Epson `FC-135` (`3.2 × 1.5 mm` 2-pin, `6 pF`, `C95361`). |
| `F1` | Jinrui `JK-nSMD050-30` (`500 mA` PTC) | `Fuse:Fuse_1206_3216Metric` | `2` SMD pads, `1.25 × 1.75 mm` | **VERIFIED.** Standard `1206` polymer PTC land pattern matching `JK-nSMD050-30` (`C720075`). |
| `FB1` | Sunlord `GZ1608D601TF` (`600 Ω`) | `Inductor_SMD:L_0603_1608Metric` | `2` SMD pads, `0.875 × 0.95 mm` | **VERIFIED.** Replaced `0805` `C1017` with `0603` **`C1002`** to match PCB `0603` footprint 1:1. |
| `SW1, SW2` | Omron `B3U-1000P` | `Button_Switch_SMD:SW_SPST_B3U-1000P` | `2` SMD pads, `0.90 × 1.70 mm` | **VERIFIED.** Replaced invalid `C231850` with true **`C231329`** (`B3U-1000P`, `3.0 × 2.5 mm`). |
| `D1` | JSCJ `B5819W SL` | `Diode_SMD:D_SOD-123` | `2` SMD pads, `0.90 × 1.20 mm` | **VERIFIED.** Matches `SOD-123` Schottky land pattern (`C8598`). |
| `D2, D3` | Hubei Kento `KT-0603R` / `KT-0603B` | `LED_SMD:LED_0603_1608Metric` | `2` SMD pads, `0.875 × 0.95 mm` | **VERIFIED.** Standard `0603` LED land pattern with Pin 1 cathode marking (`C2286`, `C2288`). |
| `J3` | CST `CS-1110-1X5(L10.8)PA6T` (`C18213727`, SWD + NRST) | `Connector_PinHeader_2.54mm:PinHeader_1x05_P2.54mm_Horizontal` | `5` PTH pads, `1.70 mm` pad / `1.00 mm` drill, `2.54 mm` pitch (`0.35 mm` annular ring), `F.Cu` right-angle | **VERIFIED.** Fits between `J4` & `J5` at bottom edge with `0.84 mm` copper clearance to outer headers; MPN/LCSC verified (`C18213727`). |
| `J4, J5` | BOOMELE `2.54-1*20P` (GPIO) | `Connector_PinHeader_2.54mm:PinHeader_1x20_P2.54mm_Vertical` | `20` PTH pads each, `1.70 mm` pad / `1.00 mm` drill, `2.54 mm` pitch, `15.240 mm` row pitch (`0.600"`), mounted on `B.Cu` | **VERIFIED.** Standard `0.600"` DIP breadboard spacing for vertical downward pins. |
| `FID1–FID3` | Top Optical Fiducials | `Fiducial:Fiducial_0.75mm_Mask1.5mm` | `1` SMD copper target `0.75 mm` dia / `1.50 mm` solder mask opening (`F.Cu`) | **VERIFIED.** Placed asymmetrically across 3 board corners for automated optical pick-and-place alignment. |
| Passives (`20× 0603`, `3× 0805`) | Yageo / Samsung / Fenghua / UNI-ROYAL | `C_0603`, `R_0603`, `C_0805` | `0603` (`0.875 × 0.95 mm`), `0805` (`1.20 × 1.40 mm` nominal IPC) | **VERIFIED.** 100% stock KiCad 10 `.pretty` footprints; ZERO deviations. |

---

## 2. Audit of the 7 Library Deviation Warnings (Why Bulk Update Was NOT Run)

Direct comparison of all **42** placed footprints against KiCad `10.0` official `.pretty` libraries found **35 / 42** footprints 100% bit-identical to library defaults, and **7** footprints with **intentional, non-copper/DFM customizations** (ZERO pad size, drill, or pin-position errors):

| Ref(s) | Library Diff Triggered | Exact Measured Difference vs. Stock KiCad 10 `.pretty` | Engineering Justification | Decision |
|---|---|---|---|---|
| `FID1, FID2, FID3` *(3 footprints)* | Footprint Attributes (`attrs 28` vs. stock `10`) | Board flags set to `board_only`, `exclude_from_pos_files`, `exclude_from_bom` (`bitmask 28`) | Prevents SMT optical fiducials from erroneously appearing in JLCPCB/PCBWay BOM or Pick-and-Place CSVs. | **Keep Custom** |
| `J1` *(1 footprint)* | Silkscreen (`2` vs. `5` items) & 3D STEP Model Path | Trimmed 3 silkscreen segments that would clip adjacent board edge / solder mask; linked `USB_C_Receptacle_GCT_USB4105-xx-A_16P_TopMnt_Horizontal.step` for valid 3D rendering | Avoids silk-over-pad/edge DFM issues and guarantees working 3D assembly preview. All 22 copper pads & slots untouched. | **Keep Custom** |
| `J3` *(1 footprint)* | Silkscreen (`12` vs. `30` items) | Removed dense pin-shroud silkscreen strokes along bottom edge | Prevents silkscreen clipping `Edge.Cuts` & adjacent `J3` `3V3/DIO/CLK/G/RST` net labels. All 5 PTH pads & `1.00 mm` drills untouched. | **Keep Custom** |
| `J4, J5` *(2 footprints)* | Silkscreen (`0` vs. `6` items) | Removed header rectangular outline on `B.Silkscreen` | Gives clean unobstructed space for readable `F.Silkscreen` & `B.Silkscreen` GPIO pin labels (`VB, C13..G` / `B12..3V3`). All 40 PTH pads & drills untouched. | **Keep Custom** |

> **CLI DRC Note:** When `kicad-cli pcb drc` runs outside the local user library table configuration, KiCad emits `42` `lib_footprint_issues` ("footprint library not configured") notices. Verified programmatically in [`DRC Report.json`](DRC%20Report.json): **non-library warnings = `0`**, **DRC errors = `0`**, **unconnected items = `0`**, **schematic parity errors = `0`**.
