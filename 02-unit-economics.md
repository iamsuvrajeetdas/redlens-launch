# Unit Economics Model — fill in when FOB quotes arrive

**Status:** SKELETON. Cells marked `[FILL]` block Decision Gate 2 (final price). Everything else is a stated estimate you can refine.
**Two paths modeled:** (A) Dropship launch phase (CJ/supplier ships per order — your actual first weeks), (B) Bulk 300-unit batch (the scale phase). Margins differ a lot; don't mix them up when computing ROAS targets.

---

## 1. Inputs

| # | Input | Value | Source / note |
|---|---|---|---|
| I1 | Retail price (MRP, incl. GST if registered) | ₹3,000 (test ₹3,499 if breakeven fails) | Brief §2c |
| I2 | FOB unit price @100 pcs | **[FILL — quote]** USD | Eyewearglobo / Leeyewear |
| I3 | FOB unit price @300 pcs | **[FILL — quote]** USD | " |
| I4 | FOB unit price @500 pcs | **[FILL — quote]** USD | " |
| I5 | Dropship all-in unit price (product + China→India ship) | **[FILL — CJ sourcing request]** USD | CJdropshipping quote |
| I6 | USD→INR | ~₹84 | check on quote day |
| I7 | Intl freight, bulk (air, ~150g/unit w/ case) | est. ₹70–150/unit | refine with forwarder quote |
| I8 | Basic Customs Duty, HS 9004 | **[CONFIRM — est. 10–20%]** on CIF | ⚠️ open question §14.3 — ask a CHA/customs broker; sunglasses (9004.10) have had elevated BCD |
| I9 | Social Welfare Surcharge | 10% of BCD | standard |
| I10 | IGST on import | **[CONFIRM — likely 18%** for non-corrective eyewear**]** | on (CIF + duty); recoverable as credit ONLY if GST-registered |
| I11 | Output GST on sale | 18/118 of price if GST-registered; ₹0 if under threshold | decide with BNPL onboarding (§7 — they often require GSTIN) |
| I12 | Payment gateway fee | 2% + 18% GST on fee ≈ 2.36% | Razorpay/Cashfree standard |
| I13 | BNPL subvention (no-cost EMI) | **[CONFIRM — est. 3–6%]** of order value | Snapmint/Razorpay quote; applies to EMI orders only (~assume 40% of orders) |
| I14 | Domestic shipping (prepaid, no COD) | ~₹90/order | Shiprocket surface, 0.5kg |
| I15 | Packaging + insert + mailer | ~₹80/unit | refine |
| I16 | Returns/damage allowance | 3% of revenue | prepaid-only keeps this low |
| I17 | "Earn It Back" blended cost | ~₹150/unit | conservative: assumes ~20% opt-in, mostly tier-1 claims |
| I18 | Spectral test report (one-time) | **[FILL]** | amortize over batch |

---

## 2. Path A — DROPSHIP launch (per order)

```
Net revenue        = I1 − output GST (I11) − gateway (I12 × I1) − BNPL (I13 × I1 × 40%)
Landed COGS (drop) = (I5 × I6) + courier-mode import duties [CONFIRM: often collected by carrier]
Variable costs     = I14 + I15 + (I16 × I1) + I17
CONTRIBUTION/unit  = Net revenue − Landed COGS − Variable costs
```

**Worked example (placeholder FOB — replace, do not ship decisions on this):**
assume I5 = $13 all-in dropship, no GST registration yet, price ₹3,000:
- Net revenue = 3000 − 0 − 71 − 36 ≈ **₹2,893**
- Landed COGS ≈ 13 × 84 = **₹1,092** (+ any courier duty — confirm)
- Variable ≈ 90 + 80 + 90 + 150 = **₹410**
- **Contribution ≈ ₹1,391/unit → breakeven ROAS = 3000 ÷ 1391 ≈ 2.16×**

## 3. Path B — BULK 300 units (per unit)

```
Landed COGS (bulk) = (I3 × I6) + I7 + BCD (I8 × CIF) + SWS (I9) + IGST (I10, recoverable if registered)
CONTRIBUTION/unit  = Net revenue − Landed COGS − Variable costs   (same Net revenue & Variable as Path A)
```

**Worked example (placeholder FOB $8 @300):**
- CIF ≈ (8 × 84) + 110 = ₹782; BCD @15% = ₹117; SWS = ₹12; IGST @18% on ₹911 = ₹164 (recoverable if registered)
- Landed ≈ **₹911–1,075** depending on GST registration
- Contribution ≈ 2893 − 1075 − 410 ≈ **₹1,408 → breakeven ROAS ≈ 2.13×** (no GST reg.)
- If GST-registered: output GST cuts net revenue to ≈ ₹2,435, but ₹164 IGST comes back → contribution ≈ **₹1,114 → breakeven ROAS ≈ 2.69×** ⚠️ **GST registration materially worsens ROAS math at ₹3,000 — this is exactly why Gate 2 exists. If BNPL forces GSTIN, ₹3,499 likely becomes the price.**

## 4. Decision rules (Gate 2 logic)

| Metric | Formula | Threshold |
|---|---|---|
| Breakeven ROAS | Price ÷ Contribution | must be ≤ 2.3× |
| Target ROAS | — | ≥ 2.5–3.0× |
| Max CAC at target | Contribution − (Price ÷ target ROAS)… simpler: CAC_max = Contribution at breakeven; healthy CAC = Price ÷ 3 | ₹1,000 @3× |
| Reprice trigger | Breakeven ROAS > 2.3× at ₹3,000 | move to ₹3,499 and recompute |
| Batch trigger | Blended ROAS ≥ target for 14 consecutive days on dropship path | fund 300-unit MOQ from revenue |

## 5. What to do the moment quotes land
1. Fill I2–I5, I18. 2. Call one CHA (customs broker) — confirm I8/I10 for HS 9004 finished non-corrective eyewear + BIS/legal-metrology labelling. 3. Get Snapmint/Razorpay subvention % (I13) and GSTIN requirement (drives I11). 4. Recompute both paths at ₹3,000 and ₹3,499. 5. Bring the two-line answer to Gate 1+2: *"Supplier X at $Y FOB, breakeven ROAS Z× at ₹3,000 — confirm/reprice."*
