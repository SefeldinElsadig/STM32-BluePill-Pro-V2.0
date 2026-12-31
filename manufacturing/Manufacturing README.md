# Manufacturing Guide — STM32 Blue Pill Pro V2.0

> **Fabrication Status:** Design-Rule & Schematic-Parity Verified (`ERC = 0`, `DRC = 0`, `Non-Library Warnings = 0`, `Schematic Parity = 0`, `Unconnected = 0`) — **Hardware Bring-Up Pending Physical Fabrication**  
> **Target Fabs:** JLCPCB (Fabrication + Top-Side SMT PCBA) & PCBWay

---

## 1. Board & Fabrication Specifications

| Parameter | Specification | Notes |
|---|---|---|
| **Board Dimensions** | `22.86 mm × 53.34 mm` *(Edge.Cuts centerline)* | Standard STM32 Blue Pill `0.600"` (`15.240 mm`) header pitch (`23.01 × 53.49 mm` incl. line thickness) |
| **Layers** | `2` Layers (`F.Cu`, `B.Cu`) | Signals & all SMD/connectors on Top (`F.Cu`); primary GND pour + THT headers on Bottom (`B.Cu`) |
| **Board Thickness** | `1.6 mm` FR-4 | Standard rigid 2-layer build |
| **Surface Finish** | **Lead-Free HASL** or **ENIG** *(recommended for 0.5 mm LQFP-48 & USB-C coplanarity)* | Both JLCPCB & PCBWay supported |
| **Copper Weight** | `1 oz` (`35 µm`) outer layers | Matches IPC-2152 power trace calculations |
| **Solder Mask** | Green (or preferred color), tented vias | Subtracts solder mask from silkscreen |
| **Min Track / Clearance** | `0.15 mm / 0.15 mm` (`5.9 mil / 5.9 mil`) | Well above JLCPCB/PCBWay 2-layer standard (`0.127 mm` / `5 mil`) |
| **Min Via / Drill** | `0.55 mm` pad / `0.30 mm` drill (`148` vias total) | **`$0` small-drill surcharge on JLCPCB** (`>= 0.30 mm` drill) |
| **Min Annular Ring** | `0.125 mm` (`(0.55 - 0.30) / 2`) | **100% JLCPCB 2-layer standard compliant** (`>= 0.075 mm` min annular ring on `0.30 / 0.45 mm` standard vias); also meets PCBWay standard (`0.125 mm`) |

---

## 2. Package File Inventory

| File | Purpose | Notes |
|---|---|---|
| [`STM32 BluePill Pro V2.0 Gerber Drill.zip`](STM32%20BluePill%20Pro%20V2.0%20Gerber%20Drill.zip) | 9 Gerber Layers + Excellon Drill + Map + `.gbrjob` | Generated cleanly via `kicad-cli` (no manual Gerber edits; Protel `.gtl/.gbl/.gts/.gbs/.gto/.gbo/.gtp/.gbp/.gm1` + `.drl`) |
| [`BOM SMT JLCPCB.csv`](BOM%20SMT%20JLCPCB.csv) | **Upload for PCBA** — 36 Top-Side SMT parts (`24` BOM lines) | Includes `Reference,Value,Manufacturer,MPN,LCSC Part Number,Package,Quantity,Assembly Type` |
| [`CPL JLCPCB PCBWay.csv`](CPL%20JLCPCB%20PCBWay.csv) | **Upload for PCBA** — Exact 36 Top-Side Pick & Place rows | `Layer = top` only; 1:1 synchronized with `BOM SMT JLCPCB.csv` (`J1` USB-C included; `J3/J4/J5` & `FID1–3` excluded) |
| [`BOM THT Optional.csv`](BOM%20THT%20Optional.csv) | **Separate Optional THT BOM** — 3 Headers (`J3 = C18213727`, `J4/J5 = C50981`) | Leave unpopulated for bare SMD carrier use or hand-solder after PCBA delivery |
| [`BOM Full V2.0.csv`](BOM%20Full%20V2.0.csv) | Complete 39-part combined BOM (`36 SMT + 3 THT`) | Reference / sourcing master |
| [`STM32 BluePill Pro V2.0 Schematic.pdf`](STM32%20BluePill%20Pro%20V2.0%20Schematic.pdf) | Reference schematic PDF (`V2.0`) | Matches PCB 1:1 (`0` parity errors) |
| [`PCB Top 3D.png`](PCB%20Top%203D.png) / [`PCB Bottom 3D.png`](PCB%20Bottom%203D.png) / [`PCB Iso 3D.png`](PCB%20Iso%203D.png) | Visual placement & polarity reference | Compare directly against fab 3D Assembly Preview |

---

## 3. JLCPCB Ordering & Assembly Checklist

1. **Upload Gerber ZIP:** Upload [`STM32 BluePill Pro V2.0 Gerber Drill.zip`](STM32%20BluePill%20Pro%20V2.0%20Gerber%20Drill.zip) to JLCPCB / PCBWay.
   - Verify preview shows `22.86 × 53.34 mm`, 2 layers, `J1` front USB-C cutout/slots intact, and `3` Top-side fiducials (`FID1`, `FID2`, `FID3`).
2. **Enable PCB Assembly (Single-Sided Top Only):**
   - Select **Assembly Side: Top Side ONLY (`F.Cu`)** (`36` SMD parts, ZERO bottom-side SMT parts).
   - Select **Tooling Holes: Added by JLCPCB** (or Edge Rails if panelized; `FID1–3` already present at three board corners).
   - Upload **BOM:** [`BOM SMT JLCPCB.csv`](BOM%20SMT%20JLCPCB.csv)
   - Upload **CPL:** [`CPL JLCPCB PCBWay.csv`](CPL%20JLCPCB%20PCBWay.csv)
3. **Verify Matched LCSC Parts & Stock:**
   - All `36` SMT parts map 1:1 to verified LCSC part numbers. Confirm JLCPCB confirms exact `36 / 36` matched components before ordering. Recommended initial order: **5 prototype boards**.
4. **CRITICAL — Inspect Polarized Component Rotations in JLCPCB 3D/DFM Viewer:**
   Always visually compare KiCad's [`PCB Top 3D.png`](PCB%20Top%203D.png) against JLCPCB's automated 3D Placement Preview before payment for polarized/keyed components (LCSC tape-reel zero rotation occasionally differs by `90°` or `180°` from KiCad IPC footprints):
   - `U1` (`STM32F103C8T6`, LQFP-48): verify Pin 1 dot aligns toward the top-left corner (`J4` Pin 2 / `PC13` direction; CPL rot `315.00°`).
   - `U2` (`AP2112K-3.3TRG1`, SOT-23-5): verify Pin 1 (`VIN`) faces right toward `CIN1` / `D1` (CPL rot `180.00°`).
   - `U3` (`USBLC6-2SC6`, SOT-23-6): verify Pin 1 (`D-` I/O) faces left toward `D-` trace (CPL rot `270.00°`).
   - `D1` (`B5819W SL`, SOD-123): verify cathode band faces Pin 1 (`+5V`, south toward `CIN1`/`U2`).
   - `D2` (`KT-0603R`, Red Power LED) & `D3` (`KT-0603B`, Blue PC13 LED): verify cathode (Pin 1) connects to `GND` (`D2`) and `/PC13` (`D3`).
   - `J1` (`TYPE-C-31-M-12`): ensure USB-C receptacle mating opening overhangs the **top** board edge cleanly (`CPL rot 180.00°`), with all 4 shield THT tabs aligned to their plated slots.
   - `HSE1` (`X32258MSB4SI`): verify Pin 1 dot (`3225-4P`). (`SW1` / `SW2` `B3U-1000P` are 2-pin non-polarized SPST.)
5. **THT Headers (`J3, J4, J5`):**
   - Intentionally excluded from [`BOM SMT JLCPCB.csv`](BOM%20SMT%20JLCPCB.csv) and [`CPL JLCPCB PCBWay.csv`](CPL%20JLCPCB%20PCBWay.csv) to avoid mixed SMT + wave/hand-solder assembly surcharges.
   - Order [`BOM THT Optional.csv`](BOM%20THT%20Optional.csv) parts (`J3` = `CST CS-1110-1X5(L10.8)PA6T` / `C18213727`; `J4, J5` = `BOOMELE 2.54-1*20P` / `C50981`) separately or hand-solder standard `2.54 mm` headers after receiving the assembled boards.
