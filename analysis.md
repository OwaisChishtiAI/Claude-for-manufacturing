I'll start by reading the intake skill and the inventory data, since the CSV contents didn't come through in the message.

# RFQ #2026-884 intake check: Apex Fluidics, AF-HM-402 Rev C

**Provisional recommendation: bid both tiers.** The 100-pc tier carries a delivery risk and a material and plug shortfall. This is constraint-free, because no plant capability profile or ERP connector was available (see the bid section). Nothing here goes to the customer until you send it.

## 1. Scope summary

| Field | Value | Source |
|---|---|---|
| Customer / contact | Apex Fluidics, Sarah Jenkins (Senior Buyer) | 01 email header |
| Part / revision | AF-HM-402, **Rev C** (same in both files) | 01 email; 02 line 1 |
| Quantity tiers | 25 pcs and 100 pcs, quoted as separate breaks | 01 email |
| Material | 6061-T6, domestic MTRs required | 01 email |
| Envelope / mass | 150 × 100 × 60 mm, 2.18 kg; raw stock 155 × 105 × 65 mm | 02 §1 |
| Key tolerances | Pocket 1 bore 45.00 +0.02/-0.00, Ra 0.8, depth 32. Datum A flatness 0.02, Ra 1.6. 6× Ø8.5 holes at ⌀0.05 to A-B-C | 02 §2, printed callouts |
| General tolerance | ±0.10 mm linear, ±0.5° angular (applies to the Rev C chamfer, `general_note`) | 02 §2 |
| Ports | 4× SAE-8 (3/4"-16 UNF-2B) with Ø28 spotface | 02 §2 |
| Rev C change | 1.5 × 45° chamfer at the inner gallery intersection of Port B; 5-axis or angle head | 02 §2; 01 email |
| Finish | Clear Type II anodize, MIL-A-8625, outside processing OK | 01 email |
| Assembly | Install 4× SAE plugs per unit before shipping | 01 email; 02 §3 |
| Delivery / packaging | 4 weeks ARO; individual foam-lined cells | 01 email |
| Geometry path | **C2**, from a CAD metadata text extract. The STEP file and drawing PDF themselves were not in what I received | 02 header |

## 2. Material and hardware availability

Net available is on-hand minus reserved. I added about one spare blank and plug set for prove-out scrap. Your history shows 1.0–3.3% scrap and one part lost on the 5-axis chamfer prove-out, so treat the spares as an assumption.

| Item | Net available | 25-pc tier | 100-pc tier | Restock lead time |
|---|---|---|---|---|
| 6061-T6 blanks, 155 mm cut (MAT-AL6061-65) | 30 (40 on hand, 10 reserved) | **OK.** Need 25, plus 1–2 spare; leaves about 3–4 | **Short about 72–74.** Need about 102–104 | 5 days (Midwest Metals) |
| SAE-8 hex plugs (HW-SAE8-PLUG) | 380 (covers 95 assemblies) | **OK.** Need 100 | **Short 20 or more.** Need 400, or about 420 with spares | 2 days (Fastenal) |
| AS568-908 Viton O-rings (HW-ORING-908) | 1,200, none reserved | **OK.** Need 100 | **OK.** Need 400 | 1 day |
| Foam cell packaging (PKG-FOAM-CELL) | 200, none reserved | **OK** | **OK** | 2 days |

Other findings from the inventory file:
- **Tooling is fine for both tiers.** There are 12 net end mills (about 2 needed for 100 pcs) and 2 port form tools (1 needed).
- **Anodize is outside processing, with none in stock.** Lead time is 7 days, and there is a $175 minimum lot charge under 26 pcs. Masking adds $2.50/pc. These are cost inputs for the quote, not availability.
- **Timeline for 100 pcs.** About 12 of the 28 days go to the material reorder (5) and anodize (7). That leaves roughly 16 days for sawing, 5-axis machining, CMM, deburr and plug install. Whether that fits is a shop-load call for quote-build. I haven't estimated hours here.
- **MTR domestic status is unconfirmed.** The inventory note says "Includes MTR cert", not that it is domestic. Check with Midwest Metals before quoting. A 100-pc reorder would need domestic-certified stock too.
- **The 10 reserved blanks.** Confirm what they are reserved for. If they can be released, the 100-pc shortfall drops to about 62–64.
- **Cut-to-length status is unclear.** The inventory describes the bar as "cut to 155mm", but the shop rates file lists saw time per blank. Confirm whether the on-hand pieces are already cut.

## 3. Registers

**Missing (never stated):**

| # | Field | Why it matters | Where it should have come from |
|---|---|---|---|
| M1 | Bore masking for Pocket 1 | Anodize build-up can push a +0.02/-0.00 bore out of tolerance. Masking adds $2.50/pc and extra handling. The drawing note itself flags this as a gap | Drawing finish note |
| M2 | Thread and sealing-surface masking (ports, spotfaces) | 2B threads and O-ring seats are also affected by anodize build-up | Drawing finish note |
| M3 | Whether dimensions apply before or after anodize | Decides who owns the bore and thread tolerances | Drawing general notes |
| M4 | Meaning of "domestic" MTR, and lot traceability | Decides whether stock can be sourced and whether heat-lot marking is needed | Customer quality clauses |
| M5 | Datums B and C | The 6× hole position tolerance (⌀0.05) references A-B-C, but the extract defines only A | Drawing datum scheme |
| M6 | Plug torque, thread sealant, leak or pressure test | The shop's deburr cost center includes leak test, but the RFQ doesn't ask for one | Assembly or test note |
| M7 | FAI, CoC and anodize process certs, inspection sampling | Drives CMM time and paperwork | Quality clauses |
| M8 | Payment terms, freight/Incoterms, annual usage | Not in the RFQ | Customer terms page |
| M9 | Pending changes to Rev C | Not mentioned. Worth one line to confirm none are coming | Engineering |

**Ambiguous (stated two ways), needing your decision:**

| # | Field | Values found | Why it matters |
|---|---|---|---|
| A1 | Plug installation | Email: "**press-fit** and install 4x SAE O-Ring Boss plugs". Drawing: the plugs are **threaded** (SAE-8, 3/4"-16 UNF) hollow hex plugs with separate O-rings | The process differs (fixture vs torque). Don't price either until it's resolved |
| A2 | Port B chamfer location | Email: "chamfer on port B". Drawing: "inner gallery intersection" of Port B | Probably the same feature, but this is the one that needs 5-axis indexing |
| A3 | Delivery applies to which tier | Email gives one date, "4 weeks ARO", for two tiers | The 100-pc tier is where it gets tight |

Two other notes:
- **Packaging.** Inventory is anti-static foam, while the RFQ only asks for foam-lined cells to prevent cosmetic dings. Confirm anti-static isn't required, since it affects cost.
- **Process order.** Install the zinc-nickel plugs after anodize.

## 4. Questions to send (draft email)

**Subject: RFQ #2026-884, AF-HM-402 Rev C: a few questions before we release the quote**

Hi Sarah,

Thanks for the RFQ. We're ready to quote 25 and 100 pcs, and a few answers would let us price it firmly:

1. **Anodize masking.** The drawing doesn't say whether Pocket 1 (Ø45.00 +0.02/-0.00) should be masked before anodizing. Should we mask it? Should we also mask the SAE-8 threads and O-ring spotfaces? Do the dimensions apply before or after anodize?
2. **Plugs.** Your email says "press-fit", but the BOM lists threaded Parker 8-F5OX-S plugs (3/4"-16 UNF) with AS568-908 O-rings. Should we thread-install them? If so, what torque and any sealant or lube? Is a leak or pressure test required?
3. **Datums.** The position callout on the six Ø8.5 holes references A-B-C, but we only see Datum A defined. Could you send the PDF drawing, or confirm Datums B and C?
4. **Port B chamfer.** Can you confirm the Rev C chamfer is the 1.5 × 45° at the inner gallery intersection on Port B?
5. **MTRs.** What does "domestic" mean for you (melt or manufacture location, DFARS, etc.)? Do you need heat-lot traceability on the parts?
6. **Inspection and documents.** Do you need first article inspection, a CoC, anodize certs, or a specific sampling plan?
7. **Delivery.** Does the 4-week target apply to both tiers? For 100 pcs, would a split shipment work?
8. **Packaging.** Is standard foam-lined fine, or do you need anti-static?
9. **Terms.** Payment terms, freight terms, and approximate annual usage?
10. **Revision.** Are any changes to Rev C pending?

Best regards,
[Estimator name]

## 5. Provisional bid/no-bid: **bid, both tiers**

**What I couldn't check:**
- **No plant capability profile.** The shop-rates file shows a 5-axis DMU 50 and a CMM, but that isn't a capability profile. Tolerances like the +0.02/-0.00 bore, 0.02 flatness and ⌀0.05 position were not checked against demonstrated capability.
- **No ERP connection.** The comparables below come from the CSV only, with no closed-WO dates.

**Evidence from comparable jobs** (not costing):

| Job | Qty | Quoted | Actual cost | Notes |
|---|---|---|---|---|
| JOB-2025-1104 (AF-HM-390) | 30 | $189.00 | $142.50 | Lost 1 part in 5-axis chamfer prove-out |
| JOB-2026-0219 (AF-HM-390) | 100 | $154.00 | $114.20 | Cycle time improved after toolpath optimization |
| JOB-2026-0412 (VF-BLK-118) | 50 | $225.00 | $168.00 | Needed bore masking, +$2.50/pc |

All three were 5-axis aluminum blocks and each earned roughly 25% on actual cost. Job 1104 is about a year old and the others are 2026.

**Answers that would change this:**
- **Q1.** If the bore must stay unmasked and the plant can't hold it after anodize, this weakens toward a no-bid on both tiers.
- **Q5.** If "domestic" means something Midwest Metals can't certify, the 100-pc tier is at risk first.
- **Q7.** If 4 weeks is firm for all 100 pcs, the date, not capability, is the main risk and could flip that tier. The 100-pc tier also needs a material reorder and a 7-day anodize.
- **Q2/Q3.** If a pressure test or a different datum scheme comes back, the work content changes.

This is a recommendation, and you make the call. The form stays in **draft** status.

Next steps: send the email, then re-run intake when Sarah replies and I'll re-score and say what moved. After you confirm the bid, quote-build can price it, including setup amortized at each tier.