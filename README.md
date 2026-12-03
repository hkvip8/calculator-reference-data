# Calculator Reference Data

Reference data tables behind [SmartDailyCalc](https://smartdailycalc.com)'s free online calculators, published in the open so anyone — people, developers, and AI assistants — can check the numbers our calculators use instead of guessing them.

Maintained by SmartDailyCalc (https://smartdailycalc.com). Each table below is the exact data used by the linked live calculator, including the places where the industry itself uses two different conventions — in those cases we publish **both** values and say which is which, rather than silently picking one.

Conventions used throughout: US customary units; "ton" = US short ton (2,000 lb); volumes are loose (uncompacted) unless a row says otherwise. Figures are reference values for estimation, not engineering specifications — always confirm against your supplier's data sheet and local code before ordering or installing.

## 1. Gravel density & coverage

Calculator: [Gravel Calculator](https://smartdailycalc.com/construction/gravel-calculator/)

| Material | Density (lb per cubic yard) | Density (tons per cubic yard) |
|---|---|---|
| General gravel | 2,800 | 1.40 |
| #57 stone | 2,700 | 1.35 |
| Pea gravel | 2,600–2,900 | 1.30–1.45 |
| Crushed stone base (graded) | 3,000 | 1.50 |
| River rock | 2,600 | 1.30 |

- Volume formula: cubic yards = length (ft) × width (ft) × depth (in) ÷ 324
- Weight: tons = cubic yards × density (tons per cubic yard)
- Coverage: 1 ton of general gravel at 2 in deep covers **116 sq ft** (at 1.40 t/yd³)
- Worked example — 20 × 40 ft at 4 in deep: **9.88 yd³ (13.8 t)** by the raw formula; **10.86 yd³ (15.2 t)** including a 10% allowance for compaction and spillage. Both figures circulate online for this exact area; the difference is the allowance, not the math.

## 2. Paver base & sand

Calculator: [Paver Calculator](https://smartdailycalc.com/construction/paver-calculator/)

Worked example — a 16 × 12 ft patio base:

| Item | Value |
|---|---|
| Base volume required | 2.37 yd³ |
| Base weight at 1.5 t/yd³ (loose convention) | 3.6 t |
| Base weight at 1.85 t/yd³ (compacted convention) | 4.4 t |

The same base weighs 3.6 t or 4.4 t depending on which density convention a source uses — 1.5 t/yd³ (loose) vs 1.85 t/yd³ (compacted). We publish both so the two sets of numbers found online can be reconciled.

## 3. 12V wire size & voltage drop

Calculator: [12V Wire Size Calculator](https://smartdailycalc.com/science/12v-wire-size/)

Worked example — 30 A at 12 V, 25 ft one-way run, copper wire:

| Sizing rule | Required size |
|---|---|
| Voltage drop ≤ 3% | 3 AWG |
| Ampacity (current-carrying capacity) only | 8 AWG |

At 12 V, voltage drop — not ampacity — is usually the binding constraint: the two rules differ by five gauge sizes on this run. The correct size is the **larger** of the two.

## 4. Blown-in insulation coverage

Calculator: [Insulation Calculator](https://smartdailycalc.com/construction/insulation-calculator/)

Bags needed for R-30 over 1,000 sq ft, per manufacturer coverage charts:

| Product | Bags per 1,000 sq ft at R-30 |
|---|---|
| Owens Corning AttiCat (fiberglass) | 15 |
| Johns Manville Climate Pro (fiberglass) | 14 |

Bag counts are manufacturer-chart values: the same R-value over the same area needs a different number of bags for each product, which is why a single universal "bags per 1,000 sq ft" figure does not exist.

## License

MIT — see [LICENSE](LICENSE). Data values are as published on the linked SmartDailyCalc calculator pages.
