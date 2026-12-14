# Cohort Unit Economics & Scenario Model

**A feasibility model that answers three questions before money is committed to a new product line:**
*Is it viable? At what volume does it break even? How long until the upfront investment pays back?*

![Model overview](images/model_overview.png)

> Built from a real feasibility model I created as a finance business partner for a new business vertical. Every company name, figure and product detail has been replaced with illustrative placeholders, so this is a reusable template, not client data.

---

## What's inside

| Tab | What it does |
|---|---|
| **Inputs** | One place for every driver: 3 volume scenarios, pricing, discounting, variable and fixed costs, capex, deposit, cash-collection phasing. |
| **Scenario P&L** | Bookings → Net bookings → **CM1 → CM2 → CM3 → EBITDA → EBIT** for Low / Base / High, shown in total *and* per customer, with margin % at each layer. |
| **Cash Flow** | 24-month cash flow for any scenario (pick 1, 2 or 3). Calculates **peak funding requirement** and **payback month**. |
| **Sensitivity** | EBITDA stress grid across customer volume × discount level, plus **breakeven volume** at each discount, with a built-in reconciliation check back to the P&L. |
| **Stress Test & Payback** | 6 downside shocks + a combined downside, and 5 payback reduction levers + a recommended package. Every case is recalculated month by month over 36 months, with peak funding, cash and operating payback, the strategy behind each lever and key messages that update automatically. |

## Headline outputs (illustrative inputs)

| | Low (50) | Base (75) | High (100) |
|---|---:|---:|---:|
| Net bookings | £1.19m | £1.78m | £2.38m |
| CM2 % | 35.3% | 49.8% | 57.1% |
| EBITDA | (£29k) | £380k | £788k |
| EBITDA % | -2.4% | 21.3% | 33.2% |

- **Breakeven:** ~52 customers at an 8% average discount
- **Base case payback:** month 10, peak funding need £318k
- **Biggest lever:** every 4 points of extra discount pushes breakeven out by ~2-3 customers
- **Recommended payback package:** cash payback **9.9 → 4.8 months (51% faster)**, operating payback **10.0 → 7.2 months (28% faster)**, peak funding down **£83k**

## Stress testing & payback reduction

![Stress test and payback levers](images/stress_and_payback.png)

**Stress test.** Each shock is applied to the Base case on its own, then all together:

| Shock | Assumption | EBITDA | Cash payback |
|---|---|---:|---:|
| Base case | | £380k | 9.9 months |
| S1 Volume shortfall | -20% customers | £135k | 26.5 months |
| S2 Deeper discounting | +4pp average discount | £320k | 11.9 months |
| S3 CAC overrun | +25% | £335k | 11.3 months |
| S4 Fixed cost overrun | +10% | £295k | 12.4 months |
| S5 Capex & deposit overrun | +15% | £380k | 11.5 months |
| S6 Slower collections | nothing collected upfront | £380k | 10.6 months |
| **S7 Combined downside** | all of the above | **(£34k)** | **not within 36 months** |

**What it tells you:** volume is the risk that matters. A 20% shortfall nearly triples payback. In the combined downside, breakeven needs 62 customers when only 60 sign up. Cost overruns hurt, but none of them breaks the case on its own.

**Payback reduction strategy.** Each lever is tested separately, then as a package:

| Lever | Action | Cash payback saved |
|---|---|---:|
| L1 Front-load collections | Month-1 collection raised from 10% to 15% (bigger deposit, pay-in-full incentive) | 0.8 months |
| L2 Lease part of capex | 25% of capex leased at a 10% premium instead of bought | 1.5 months |
| L3 Negotiate the deposit | Deposit cut by 30% (guarantee or staged deposit) | 0.8 months |
| L4 Reduce CAC | 10% lower via referrals and partner channels | 0.5 months |
| L5 Cap discounting | Average discount capped at 7% | 0.4 months |
| **L6 Recommended package** | **L1-L5 together** | **5.1 months (51%)** |

The package saves more than the five levers added together. The cash-timing levers (L1-L3) shrink the hole at month 0, while L4-L5 raise the monthly cash that fills it, so each makes the others work harder.

**The honest finding:** even with the package in place, the combined downside still doesn't pay back. The workbook therefore recommends a **go / no-go gate on pre-sold customers** before the capex is committed. Cost levers alone can't fix a volume problem.

**Workings:** two payback measures are shown side by side. *Cash payback* includes when customers actually pay. *Operating payback* is investment ÷ annual EBITDA. Showing both keeps a pure cash-timing trick from looking like better economics.

## Why the margin layers matter

Splitting contribution into three layers shows *where* the economics break, not just *whether* they do:

- **CM1**: after payment processing and partner revenue share. Tells you if pricing covers the cost of taking the money.
- **CM2**: after fulfilment / delivery. The fixed delivery base is what makes the Low case loss-making, so this is where scale shows up.
- **CM3**: after customer acquisition cost. Shows whether growth is paying for itself.

## Modelling standards used

- **Zero hard-codes in calculations.** Every number in a formula traces back to a labelled cell on `Inputs`.
- **Colour convention:** blue = input, black = formula, green = cross-tab link, yellow = key lever.
- **Fixed vs variable split** for every cost line, so breakeven and sensitivity fall out of the same logic as the P&L.
- **Self-checking:** the sensitivity grid and the stress-test engine are rebuilt independently and reconciled back to the P&L and the Cash Flow tab (check cells read `OK`).
- **Error-guarded ratios** (`IFERROR`) so the model never shows `#DIV/0!` when a scenario is zeroed out.

## How to use it

1. Download `Cohort_Unit_Economics_Model.xlsx` (works in Excel and Google Sheets).
2. Replace the **blue** inputs on `Inputs` with your own business case.
3. Pick the scenario for the cash flow in `Inputs!C10`.
4. Read EBITDA, payback and breakeven; use the `Sensitivity` tab to stress-test pricing and volume.

Works for any cohort- or batch-based business: training programmes, implementation projects, membership intakes, subscription boxes, event series.

## Skills demonstrated

`Financial modelling` · `Scenario analysis` · `Unit economics` · `Contribution margin analysis` · `Breakeven analysis` · `Cash flow forecasting` · `Payback / investment appraisal` · `Sensitivity analysis` · `Stress testing` · `Working capital management`

---

*Author: Premsagar Heroor, FP&A & Financial Analyst (ACCA part-qualified, CA Finalist). Questions or ideas? Open an issue or connect on [LinkedIn](https://www.linkedin.com/in/premsagarheroor).*
