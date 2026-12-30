# Sourcing decisions: CAN & Power rev 7

Log of part choices for this board, and of the shared order with the VX Dash micro ext board. Stock figures are from 2026-12-30 and go stale quickly.

## Field rules

- One `MFT` / `MFT_PN` pair per part. No other manufacturer fields.
- `Description` matches the specs of the primary part.
- `LCSC alt` is a second source with the same specs as the primary. F1 is the one accepted exception.

## Part decisions

| Ref | Decision | Reason |
|---|---|---|
| U1 | ATA6561-GAQW (C2929602) replaces TJA1051T/3. Alt: ATA6561-GAQW-N (C616016) | In stock, and shared with the micro ext. Same pinout on this board's nets |
| R2 | 0R (C21189) instead of 10k | Pin 8 is STBY on the ATA6561 and has an internal pull-up. Tying it to GND keeps the chip in normal mode |
| F1 | LUTE 1210L050/48WR (C20617440). Alt: Bourns MF-USHT050KX-2 (30V, 125°C) | 48V rating is above the 42V clamp of D6. Trade-off: rated to 85°C |
| C5 | Taiyo Yuden C92848, alt C15849 | Better stock, same specs |
| C6-C8 | Murata 22uF 25V C86816, alt C45783 | Better stock, same specs |
| C9 | Samsung C89632, alt CCTC TCC1206X7R106K500HT (C5449000) | Primary had no LCSC stock; alt has the same listed specs |
| D6 | MDD SMBJ26A C123820, alt C19077580 | Better stock, same specs |
| J7 | JST C131334, alt C265289 | Cheaper, same specs |
| J3, J4 | Build with the stocked DEALON DW127R-22-14-23 (C2935955) | Exact Amphenol part had no LCSC stock. 1mm spacer instead of 2.5mm; Martin confirmed no assembly issue |
| J5 | Build with the stocked HX PM1.27-2x10P (C22438134) | Exact Sullins part had no LCSC stock. 2.4mm pins instead of 3mm; Martin confirmed no assembly issue |

### U1: what changes with the ATA6561

- **Silent mode is lost.** On the TJA1051, pin 8 high turns the transmitter off and leaves the receiver on. This board never drove pin 8, so the mode was not usable.
- **Bus fault voltage is lower:** -27V to +42V, against ±58V. Figures are from datasheet copies.
- The schematic keeps the TJA1051T-3 symbol, so pin 8 is still drawn as `S`. On the ATA6561 it is `STBY`.
- A TJA1051T/3 still works in this position with R2 at 0R.

## Considered and rejected

| Idea | Why not |
|---|---|
| D6 as SMBJ22CA (micro ext part) | Bidirectional: negative spikes are no longer clamped near 0V, which could overstress D7 (40V) |
| C9 as the micro ext 10uF 1206 | Only 25V, on a rail that can reach 42V |
| C6-C8 as the micro ext 22uF | 1206 body, 0805 footprint |
| Q1 as BC857C | Only 45V, on a rail that can reach 42V |
| One 22k part for both boards | Parts are cheap, so rev 7 keeps 1% and the micro ext keeps 0.1% |
| MMBT2907A as Q7 on the micro ext | Works as a BOM swap, but BC857C is within its rating there (D18 clamps at about 35.5V) |

## Shared order: 5 x rev 7 and 5 x micro ext

Stocked parts used by both boards cover both builds. DNP parts are not counted. The micro ext BOM is from the VXDash repo, branch `micro-remote`, commit 7a8efa1.

| Part | Micro ext | Rev 7 | LCSC |
|---|---|---|---|
| SZNUP2105LT1G | 5 | 5 | C233494 |
| 22k 0.1% 0603 | 25 | - | C469656 |
| 22k 1% 0603 | - | 5 | C31850 |
| 100k 0.1% 0603 | 60 | - | C122538 |
| 2.2k 0603 | 10 | - | C4190 |
| 2.2uF 50V 1206 | 10 | - | C50254 |
| 1N4148W | 20 | - | C81598 |
| SMBJ22CA | 5 | - | C19077577 |
| BZT52C16 | 5 | - | C19077413 |
| BC857C | 5 | - | C20069137 |
| TCA9554PWR | 5 | - | C477924 |
| TLE4250-2G | 10 | - | C976300 |
| Superseal 6437288-2 | 5 | - | Not enough at LCSC (3 left); use DigiKey or Mouser |
| 22uF 25V 0805 | - | 15 | C86816 |
| 10uF 50V 1206 | - | 5 | C5449000 (C89632 had no stock) |
| 47uF 50V | - | 5 | C72523 |
| SS26 | - | 5 | C7420363 |
| SS34 | - | 5 | C8678 |
| SMBJ26A | - | 5 | C123820 |
| PTC 48V | - | 5 | C20617440 |
| MMBT2907A | - | 5 | C7420352 |
| TL431BIDBZR | - | 5 | C41283 |
| LMR16010PDDAR | - | 5 | C183084 |

Covered from stock with a substitute:

- **Micro ext optocouplers:** LTV-817S-TA1-B (82 in stock, 40 needed) instead of the C grade, for this first dev build.
- **Micro ext R76 (47k):** Panasonic ERJ-3EKF4702V (16 in stock, 5 needed), same specs.
- **J5:** exactly 5 sockets in stock for 5 boards, so no spare.
