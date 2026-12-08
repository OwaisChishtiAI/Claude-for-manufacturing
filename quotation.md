Building now. The costs, setup split, margin and sensitivities are computed, and I'm assembling the two documents.

**Status of the build.** This is a draft for your Gate 4 release.
- **Bid status.** The bid decision is still **draft** and the intake questions are still open. I'm quoting because you told me to, and that is recorded on the internal sheet.
- **Rates.** `MFG_LABOR_RATE`, `MFG_BURDEN_RATE` and `MFG_MARGIN_RULES` are not set, and no plant profile exists. I used the rates in `04_shop_rates_and_utilities.csv` and your 28% as supplied in this request, and labelled them that way.
- **Hours.** There is no routing, closed-job actuals or confirmed geometry estimate for AF-HM-402 Rev C. Every hour is a first-principles estimate (rung 4).

=== INTERNAL COST SHEET — NOT FOR CUSTOMER ===

# AF-HM-402 Rev C: internal cost basis (RFQ #2026-884, 4 Dec 2026)

**Basis label:** supplied rates, not confirmed in the plant profile. Hours are first-principles estimates.

## 1. Cost buildup

Gross margin is taken on price: price = cost ÷ (1 − 0.28). Unit price is rounded up to the next whole dollar.

| Category | 25 pcs total | per unit | 100 pcs total | per unit |
|---|---|---|---|---|
| **Setup** (3.5 h setup labor + 5-axis occupancy + 1.5 h first-article on CMM) | $900.17 | $36.01 | $900.17 | $9.00 |
| **Machine** (5-axis, saw, CMM) | $2,557.10 | $102.28 | $9,205.50 | $92.06 |
| **Labor** (operator allocation, deburr/plug assembly) | $843.86 | $33.75 | $3,162.42 | $31.62 |
| **Utility and consumables** | $153.03 | $6.12 | $548.68 | $5.49 |
| **Tooling** (amortized, shop-owned) | $48.50 | $1.94 | $194.00 | $1.94 |
| **Material** (6061-T6 blanks) | $741.00 | $29.64 | $2,907.00 | $29.07 |
| **Hardware and packaging** (plugs, O-rings, foam cell) | $304.50 | $12.18 | $1,218.00 | $12.18 |
| **Outside processing** (anodize and bore masking) | $237.50 | $9.50 | $925.00 | $9.25 |
| **Total cost** | **$5,785.67** | **$231.43** | **$19,060.78** | **$190.61** |
| **Margin line** (28% target) | $2,264.33 | $90.57 | $7,439.22 | $74.39 |
| **Price** | **$8,050.00** | **$322.00** | **$26,500.00** | **$265.00** |
| Actual gross margin on rounded price | 28.13% | | 28.07% | |

**Setup spread.** Setup totals $900.17 at both tiers. That is $36.01/unit at 25 pcs and $9.00/unit at 100 pcs, and it explains most of the unit-price drop of $57.

**Setup components, same at both tiers:**
- Setup labor, 3.5 h × $65: $227.50
- 5-axis occupancy during setup, 3.5 h × $135: $472.50
- First-article on CMM, 1.5 h: $112.50 machine + $87.00 labor + $0.67 utility

### Line detail

| Line | Basis | 25 pcs | 100 pcs |
|---|---|---|---|
| Blanks started | Qty + scrap: 3.3% (JOB-2025-1104) → 1 spare at 25; 2.0% (average of the three jobs is 2.1%) → 2 spares at 100 | 26 | 102 |
| 5-axis run | 0.68 / 0.62 h per blank × (machine $135 + utility $3.96 + consumables $4.50 + operator $55 × 0.50 = $170.96/h) | $2,386.80 machine, $486.20 labor, $70.01 utility, $79.56 consumables | $8,537.40, $1,739.10, $250.43, $284.58 |
| Saw | 0.08 h per blank; machine $35 + operator $38 × 0.25 + utility $0.72 | $72.80 / $19.76 / $1.50 | $285.60 / $77.52 / $5.88 |
| CMM bore check | 0.05 h per blank started; $75 + operator $58 + utility $0.45 | $97.50 / $75.40 / $0.59 | $382.50 / $295.80 / $2.30 |
| Deburr and plug install | 0.25 h per good part; $42/h labor + $0.22/h utility | $262.50 / $1.38 | $1,050.00 / $5.50 |
| Tooling | End mill $42 per 50 pcs; port form tool $165 per 150 pcs | $21.00 + $27.50 | $84.00 + $110.00 |
| Bar blanks | $28.50 each, inventory unit cost (`MAT-AL6061-65`). No PO or date in the file | $741.00 | $2,907.00 |
| Plugs / O-rings / foam cell | $1.85 × 4, $0.42 × 4, $3.10 per part (inventory unit costs) | $185.00 / $42.00 / $77.50 | $740.00 / $168.00 / $310.00 |
| Anodize | $6.75/pc; $175 minimum lot under 26 pcs, so the 25-pc tier pays $175 | $175.00 | $675.00 |
| Bore masking | $2.50/pc, included as a protective assumption | $62.50 | $250.00 |

## 2. Hours basis (rung 4 for every operation)

Why not higher:
- No routing exists for AF-HM-402 Rev C (rung 1).
- No closed work orders exist for this part (rung 2).
- No confirmed geometry estimate exists (rung 3).

| Op | Work center | Setup h (low / exp / high) | Run h/pc (low / exp / high) | Source |
|---|---|---|---|---|
| Saw blank | MC-SAW-AUTO | none | 0.08 / 0.08 / 0.08, no spread available | Plant-stated figure in `04` note |
| 5-axis machining | MC-5AX-MILL | 3.2 / 3.5 / 4.5 | 0.62 / 0.68 / 0.85 at 25 pcs; 0.62 / 0.62 / 0.85 at 100 pcs | Setup: `04` note plus actual setups on the comparable jobs. Run: AF-HM-390 actuals at 30 and 100 pcs; high from VF-BLK-118 (6-port) |
| First article | DEPT-QC-CMM | 1.5 | none | `04` note |
| Bore check | DEPT-QC-CMM | none | 0.05 | `04` note |
| Deburr and plug install | DEPT-DEBURR | none | 0.25 (0.15 + 0.10) | `04` note |
| Anodize | Outside | none | none | 7-day lead time, not machine time |

**Variances above the 15% threshold** (default threshold, not plant-set):
- **Run, high vs expected:** +25.0% at 25 pcs, +37.1% at 100 pcs. The driver is VF-BLK-118 being a 6-port block at 50 pcs.
- **Setup, high vs expected:** +28.6%, from the same job.
- Setup at the AF-HM-390 first order (4.0 h) is +14.3%, which is below the threshold.

**What would firm these up:** a Rev C routing, closed-job actuals on AF-HM-402, or a confirmed geometry estimate with plant cutting data.

## 3. Capability flags (stated before pricing)

I could not check these against demonstrated capability because no plant context was available:
- Pocket 1 bore Ø45.00 +0.02/−0.00, Ra 0.8
- Datum A flatness 0.02
- Hole position ⌀0.05 to A-B-C. Datums B and C are not defined in the extract.

## 4. Benchmark against history

| Job | Part | Qty | Quoted | Actual cost | Gross margin on price |
|---|---|---|---|---|---|
| JOB-2025-1104 | AF-HM-390, 4-port, 5-axis | 30 | $189.00 | $142.50 | 24.6% |
| JOB-2026-0219 | AF-HM-390, repeat | 100 | $154.00 | $114.20 | 25.8% |
| JOB-2026-0412 | VF-BLK-118, 6-port, needed bore masking | 50 | $225.00 | $168.00 | 25.3% |

**Differences from this job:**
- Different part, and AF-HM-390 may not be Apex's part. The "AF-" prefix suggests it is, but I haven't confirmed it.
- The scope of each prior actual cost is not stated.
- Closure dates are not in the file, only job IDs from 2025 and 2026. I cannot age the cost figures.

**Observation, not confirmed:** the AF-HM-390 actual costs match machine rate × (cycle + amortized setup) + bar within about 3%.

| | 25 pcs | 100 pcs |
|---|---|---|
| AF-HM-390 actual | $142.50 | $114.20 |
| AF-HM-402 on the same basis | $144.01 | $119.17 |
| Difference | +1.1% | +4.4% |

So the prior costs likely left out operator labor, utility, CMM, deburr/assembly and outside processing.

**Reconciliation at 100 pcs** ($190.61 against $119.17 on that basis, a gap of $71.44/unit):
- 5-axis operator labor: $17.39
- Hardware and packaging: $12.18
- Deburr and plug install: $10.56
- Saw and CMM: $10.50
- Anodize and masking: $9.25
- 5-axis utility and consumables: $5.35
- Setup labor and first article: $4.28
- Tooling: $1.94

**Price vs history:** our prices are +70.4% against the $189 quote (25 pcs) and +72.1% against the $154 quote (100 pcs).

**Benchmark-adjusted price** (history plus this job's added scope, grossed at 28%): $233.77 at 25 pcs and $198.42 at 100 pcs. At those prices, gross margin on our full cost would be only 1.0% and 3.9%.

**Reading this:** the 28% price is credible on the supplied rates, but expect resistance if Apex remembers the AF-HM-390 pricing. If you're negotiating, the room between $322/$265 and the adjusted prices is where cost recovery disappears, not a margin concession.

## 5. Sensitivities (gross margin at the quoted price)

| Case | 25 pcs | 100 pcs |
|---|---|---|
| Low: 0.62 h/pc, 3.2 h setup | 32.2% | 28.3% |
| High: 0.85 h/pc, 4.5 h setup | 16.3% | 12.2% |
| Each +0.1 h/pc of cycle | +$17.78/unit | +$17.44/unit |
| 5-axis operator at 1.0 instead of 0.5 | +$19.45/unit | +$17.39/unit |
| 5-axis occupancy during setup excluded | −$18.90/unit | −$4.73/unit |
| Saw not needed (pre-cut blanks) | −$3.76/unit | −$3.69/unit |
| No bore masking | −$2.50/unit | −$2.50/unit |

## 6. Shop load and date (not checked against shop load)

No planning export was available. The work content below is rung-4 hours.

| | 25 pcs | 100 pcs |
|---|---|---|
| 5-axis (setup + run) | 21.2 h, about 2.6 shifts | 66.7 h, about 8.3 shifts |
| Deburr/assembly | 6.25 h | 25.0 h |
| Material | 30 blanks net on hand, so OK | 72 short, 5-day reorder |
| Plugs | OK | 20 or more short, 2-day reorder |
| Anodize | 7 days | 7 days |

For 100 pcs the sequence works out to roughly 22–24 calendar days: machining about 2 weeks, anodize 7 days, assembly 3 days. That leaves little buffer against 28 days.

**Lead time quoted:** 4 weeks ARO at 25 pcs and 5 weeks at 100 pcs. Change this if scheduling can commit to 4.

## 7. Assumptions and open items (the price rests on these)

- **Rates:** rates are from `04` as supplied. The 28% margin is from your request. Neither is stored in the plant profile.
- **Intake questions:** the intake questions are still open and the bid decision is still draft.
- **Plugs, ambiguity A1:** the email says "press-fit", but the drawing BOM lists threaded SAE-8 plugs with separate O-rings. I priced threaded installation per the drawing.
- **Port B chamfer, ambiguity A2:** I priced the drawing's 1.5 × 45° chamfer at the inner gallery intersection.
- **Bore masking:** the drawing is silent, so I included $2.50/pc to protect the bore tolerance.
- **First article:** priced on the CMM, since the setup row and the CMM row both mention it. If it belongs at the $65 setup rate, cost changes slightly.
- **Operator allocation:** 5-axis labor uses the 0.50 ratio, which assumes two machines per operator.
- **Material:** the unit cost has no PO or date. The 100-pc reorder price is unknown.
- **Domestic MTRs:** not confirmed for Midwest Metals stock.
- **Payment and freight:** not stated by Apex, and no plant standard is on file.
- **Quote validity:** 30 days is my assumption, not a plant standard.

## 8. Figures block

| Figure | Filter or arithmetic |
|---|---|
| 3 historical jobs | Rows in `05` |
| 2 for AF-prefixed parts | `part_number` starts with "AF-" |
| 2 for AF-HM-390 | `part_number == AF-HM-390` |
| 3 closed work orders | All rows treated as closed |
| 26 / 102 blanks | 25 + 1; 100 + 2 |
| 25-pc price | 5,785.67 ÷ 25 ÷ 0.72 = 321.43 → $322 |
| 100-pc price | 19,060.78 ÷ 100 ÷ 0.72 = 264.73 → $265 |

=== END ===

=== CUSTOMER QUOTE — SENDABLE ===

**[Plant name]**
**QUOTATION**

**To:** Sarah Jenkins, Senior Buyer, Apex Fluidics
**Date:** 4 December 2026
**Your reference:** RFQ #2026-884
**Valid for:** 30 days, to 3 January 2027

**Part:** AF-HM-402 Rev C, 4-Port Hydraulic Manifold Block, 6061-T6 aluminum

| Quantity | Unit price (USD) | Extended price (USD) | Lead time ARO |
|---|---|---|---|
| 25 pcs | $322.00 | $8,050.00 | 4 weeks |
| 100 pcs | $265.00 | $26,500.00 | 5 weeks |

The lower unit price at 100 pcs reflects one-time setup and first-article costs spread across a larger quantity.

**Each unit includes:**
- CNC machining to Drawing AF-HM-402 Rev C, including the Rev C chamfer at Port B
- Mill test reports with the 6061-T6 bar stock
- 100% CMM inspection of Pocket 1 bore
- First-article inspection
- Clear Type II anodize per MIL-A-8625, with Pocket 1 bore masked
- Installation of four Parker 8-F5OX-S SAE-8 plugs with AS568-908 Viton O-rings per assembly
- Individual foam-lined packaging

**Terms:**
- Payment terms: [to be inserted]
- Freight: [to be inserted]
- Liability: [to be inserted]
- Prices are in USD and exclude freight and applicable taxes.
- There is no separate charge for tooling or non-recurring engineering.

**Assumptions:**
- Priced to AF-HM-402 Rev C, per Source CAD AF-HM-402_RevC.step.
- General tolerances ±0.10 mm linear and ±0.5° angular, per the drawing's general tolerance note. Specific tolerances as called out, including Pocket 1 bore Ø45.00 +0.02/−0.00 mm.
- Pocket 1 bore is masked prior to anodize. Please confirm the bore and thread areas.
- Plugs are threaded-installed per the drawing's bill of materials, not press-fit.
- "Domestic" for the MTRs is to be confirmed before order. We have not yet received your definition.
- Position tolerances referencing Datums B and C are priced as drawn. Those datums are to be confirmed.
- Pricing is based on the information in RFQ #2026-884 and the drawing as received. Answers to our open questions may adjust it.

**Exclusions:**
- Leak or pressure testing
- Formal first-article report format, certificates of conformance, and anodize process certificates unless agreed in writing
- Packaging other than as described
- Changes after Rev C

=== END ===

**Outbound check on the customer block.** I read it alone. It contains no hours, rates, ranges, rungs, comparables, the word "margin", or another customer's name.

**Before you release (Gate 4):**
1. Send the intake questions if not already sent. The open ones that move the price are masking, plug type, domestic MTRs and the 100-pc delivery.
2. Insert payment, freight and liability terms. No plant standard is on file.
3. Confirm the lead times with scheduling, since nothing was checked against shop load.
4. Check the reserved blanks. The 10 reserved pieces change the 100-pc shortfall.
5. Fix the data issue in `04`: the DEPT-DEBURR resource name has an unquoted comma, so that row has 10 fields. I parsed it correctly, but another tool may not.
6. Tell me who approves the release, and I'll record the name.

If you want these rates saved for future quotes, say "update our labour rate" and I'll record them with a name and date.

I can also save both documents as Word and Excel files, and run a version with the benchmark-adjusted prices if you want to see that scenario.