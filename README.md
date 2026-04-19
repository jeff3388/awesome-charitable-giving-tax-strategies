# Awesome Charitable Giving Tax Strategies [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Formulas and open implementations for Qualified Charitable Distributions, Donor-Advised Funds, appreciated stock donations, the bunching strategy, and non-cash contribution AGI limits.

Charitable giving is most tax-efficient when the right vehicle is matched to your income profile. A cash donation to a public charity is rarely optimal. This repo explains the math behind QCDs, DAFs, appreciated stock, and bunching — so you can maximize after-tax giving.

---

## Contents

- [AGI Limits by Donation Type](#agi-limits-by-donation-type)
- [Cash Donations](#cash-donations)
- [Appreciated Property (Stock, Real Estate)](#appreciated-property)
- [Donor-Advised Funds (DAF)](#donor-advised-funds)
- [Qualified Charitable Distributions (QCD)](#qualified-charitable-distributions)
- [Bunching Strategy](#bunching-strategy)
- [Non-Cash Contributions: Substantiation Requirements](#non-cash-contributions)
- [Charitable Deduction vs Standard Deduction Math](#itemized-vs-standard)
- [TCJA Sunset Consideration](#tcja-sunset)
- [Python Implementation](#python-implementation)
- [Tools & Calculators](#tools--calculators)

---

## AGI Limits by Donation Type

The IRS caps charitable deductions as a percentage of Adjusted Gross Income (AGI). Unused deductions carry forward for up to 5 years.

| Donation Type | Donee Type | AGI Limit | Source |
|---|---|---|---|
| Cash | Public charity, donor-advised fund | 60% | IRC §170(b)(1)(G) |
| Cash | Private non-operating foundation | 30% | IRC §170(b)(1)(B) |
| Appreciated capital gain property (stock, real estate) | Public charity | 30% | IRC §170(b)(1)(C) |
| Appreciated capital gain property | Private non-operating foundation | 20% | IRC §170(b)(1)(D) |
| Non-capital-gain property (ordinary income property) | Public charity | 50% (limited to FMV or basis, whichever is lower) | IRC §170(e)(1) |
| Conservation easements (qualified) | Public charity | 50% of AGI (farmers/ranchers: 100%) | IRC §170(h) |

**Carryforward:** Deductions exceeding the AGI limit may be carried forward for **5 subsequent tax years**, subject to the same percentage limits each year.

---

## Cash Donations

The simplest form, but usually not the most tax-efficient for itemizers with appreciated assets.

```
deduction = min(cash_donated, 0.60 × AGI)
carryforward = max(0, cash_donated - 0.60 × AGI)
```

**Key rule:** Since the Tax Cuts and Jobs Act (2017), the standard deduction is high enough ($15,000 single / $30,000 MFJ in 2026) that most taxpayers cannot benefit from cash charitable deductions at all — they don't itemize.

```
itemizing_makes_sense = total_itemized_deductions > standard_deduction
```

If `total_itemized_deductions ≤ standard_deduction`, cash donations produce zero marginal tax benefit.

---

## Appreciated Property

Donating long-term appreciated stock (or real estate) instead of cash produces a better outcome: you deduct the full fair market value AND avoid the capital gains tax you would owe if you sold.

### Formula: Tax Benefit of Donating Stock vs. Selling and Donating Cash

```
# Sell-and-donate approach:
capital_gain = fmv - basis
capital_gains_tax = capital_gain × ltcg_rate          # 0%, 15%, or 20%
niit = max(0, capital_gain × 0.038)                   # if MAGI > threshold
cash_after_tax = fmv - capital_gains_tax - niit
deduction_value = cash_after_tax × marginal_income_rate

# Donate-stock approach:
deduction_value = fmv × marginal_income_rate          # deduct full FMV
capital_gains_tax_avoided = capital_gain × (ltcg_rate + niit_rate)

# Net advantage of donating stock:
advantage = capital_gains_tax_avoided
```

**Example:**
```
Stock FMV: $50,000 | Basis: $10,000 | LTCG: 15% | Income tax rate: 32%

Sell-and-donate:
  Capital gains tax: $40,000 × 15% = $6,000
  NIIT: $40,000 × 3.8% = $1,520
  Cash donated: $42,480
  Deduction value: $42,480 × 32% = $13,594

Donate-stock:
  Deduction value: $50,000 × 32% = $16,000
  Capital gains avoided: $7,520

Stock donation advantage: $16,000 - $13,594 + $7,520 = $9,926
```

### AGI Limit for Appreciated Property

```
max_deduction_current_year = 0.30 × AGI  (public charity)
carryforward = max(0, fmv - max_deduction_current_year)
```

If the 30% AGI limit applies and you can't fully use it this year, the carryforward lasts 5 years.

---

## Donor-Advised Funds

A Donor-Advised Fund (DAF) is a charitable account sponsored by a public charity (Fidelity Charitable, Schwab Charitable, Vanguard Charitable, etc.). You:

1. Contribute cash or appreciated assets to the DAF → receive immediate tax deduction
2. Invest the DAF balance (it grows tax-free)
3. Recommend grants to operating charities over any future period

### Tax Advantages

- Contribution deduction is immediate and certain (DAF sponsor is the public charity)
- Cash to DAF: 60% AGI limit
- Appreciated stock to DAF: 30% AGI limit, but **no capital gains tax on the appreciation**
- No minimum annual distribution requirement (unlike private foundations' 5%)
- Investment growth inside DAF is tax-free

### DAF vs Private Foundation Comparison

| Feature | DAF | Private Foundation |
|---|---|---|
| Setup cost | Free | $5,000–$50,000+ |
| Annual admin | None (sponsor handles) | Accounting + legal + Form 990-PF |
| Cash AGI limit | 60% | 30% |
| Stock AGI limit | 30% (FMV) | 20% (basis, not FMV) |
| Excise tax on investment income | None | 1.39% |
| Distribution requirement | None | 5% annually |
| Control over investments | Limited (sponsor pools) | Full control |
| Anonymity of grants | Available | Public 990-PF record |

**DAF is almost always superior** to a private foundation for donors giving less than $5M+ lifetime.

---

## Qualified Charitable Distributions

A QCD is a direct transfer from a traditional IRA to a qualified charity. It excludes the distribution from gross income entirely — unlike a regular IRA withdrawal followed by a charitable deduction.

### Key Rules (IRC §408(d)(8))

- **Age requirement:** Must be 70½ or older at the time of the distribution
- **Limit:** $105,000 per person per year in 2026 (indexed for inflation; SECURE 2.0 §307)
- **RMD offset:** A QCD counts toward satisfying your Required Minimum Distribution
- **No double deduction:** You cannot also claim the QCD amount as an itemized deduction (it was already excluded from income)

### QCD vs Regular Charitable Deduction

```
# Regular IRA withdrawal + cash donation:
gross_income_increase = rmd_amount
deduction_if_itemizing = rmd_amount × (itemizing ? 1 : 0)
net_income_effect = rmd_amount - deduction_if_itemizing
taxable_increase = net_income_effect  # zero only if itemizing

# QCD:
gross_income_increase = 0  # excluded from AGI entirely
taxable_increase = 0
```

**QCD is superior even if you itemize**, because:
- It reduces AGI directly (not just taxable income)
- Lower AGI = lower IRMAA Medicare surcharges
- Lower AGI = more Social Security excluded from taxation
- Lower AGI = lower exposure to NIIT and Pease limitation (if restored under TCJA sunset)

### QCD MAGI Impact

```
MAGI_with_full_RMD = base_MAGI + rmd_amount
MAGI_with_QCD      = base_MAGI + (rmd_amount - qcd_amount)
IRMAA_savings      = irmaa_bracket_cost_at(MAGI_with_full_RMD) - irmaa_bracket_cost_at(MAGI_with_QCD)
```

---

## Bunching Strategy

If your annual charitable giving is insufficient to exceed the standard deduction by itself, the bunching strategy concentrates 2–3 years of giving into a single year to clear the itemization threshold, then takes the standard deduction in the remaining years.

### Bunching Math

```
annual_charitable = 10_000  # your usual annual giving
other_itemized    = 12_000  # SALT (capped at $10k) + mortgage interest etc.
standard_2026_mfj = 30_000

# Without bunching (2 years):
year_1_itemized = annual_charitable + other_itemized = 22_000  < standard
year_2_itemized = 22_000  < standard
→ both years take standard: 2 × $30,000 = $60,000 total deduction

# With bunching (give 2 years in year 1, standard in year 2):
year_1_itemized = 2 × annual_charitable + other_itemized = 32_000  > standard
year_2 takes standard: 30_000
→ total deduction = $32,000 + $30,000 = $62,000

bunching_benefit = (62_000 - 60_000) × marginal_rate
```

For a 24% bracket taxpayer: `$2,000 × 0.24 = $480` federal tax saved over 2 years.

**Using a DAF to bunch:** Contribute 2–3 years of giving to the DAF in one year (immediate deduction), then distribute to charities over the following years on your normal schedule. Bunching deduction without changing the charities' cash flow.

---

## Non-Cash Contributions

### Substantiation Requirements (IRS Pub 561)

| FMV Amount | Required Documentation |
|---|---|
| < $250 | Receipt from charity OR written records |
| $250–$500 | Written acknowledgment from charity |
| $500–$5,000 | Written acknowledgment + Form 8283, Section A |
| > $5,000 (most property) | Qualified appraisal + Form 8283, Section B |
| > $500,000 | Attach full appraisal to return |

### Valuation Rules

- **Publicly traded stock:** FMV = average of high and low trading prices on donation date
- **Clothing/household items:** FMV based on condition (Salvation Army valuation guides)
- **Real estate:** Requires qualified appraisal by a qualified appraiser
- **Vehicles:** If claimed deduction > $500, deduction is limited to gross proceeds from charity's sale (Form 1098-C)

---

## Itemized vs Standard

```python
def should_itemize(
    charitable: float,
    mortgage_interest: float,
    salt: float,  # capped at $10,000 under TCJA
    other_itemized: float,
    filing_status: str,
) -> dict:
    standard = {"single": 15_000, "mfj": 30_000, "mfs": 15_000, "hoh": 22_500}[filing_status]
    total_itemized = charitable + mortgage_interest + min(salt, 10_000) + other_itemized
    benefit = max(0, total_itemized - standard)
    return {
        "total_itemized": total_itemized,
        "standard_deduction": standard,
        "itemize": total_itemized > standard,
        "marginal_benefit_of_charitable": benefit,
    }
```

---

## TCJA Sunset

The Tax Cuts and Jobs Act's doubled standard deduction expires after December 31, 2025, unless extended. If not extended:

- Standard deduction reverts to ~$8,350 single / ~$16,700 MFJ (inflation-adjusted pre-TCJA amounts)
- Many more taxpayers would itemize, making cash charitable deductions valuable again
- Pease limitation may return: charitable deductions reduced by 3% of AGI above threshold

**Planning implication:** If you are deferring a large gift to 2026, the post-sunset rules (lower standard deduction) may make the charitable deduction more valuable — but only if Congress does not extend TCJA.

Source: TCJA §11021; Joint Committee on Taxation, JCX-2-25 (2025 sunset analysis).

---

## Python Implementation

```python
from dataclasses import dataclass
from typing import Literal

FilingStatus = Literal["single", "mfj", "mfs", "hoh"]

STANDARD_DEDUCTION_2026 = {"single": 15_000, "mfj": 30_000, "mfs": 15_000, "hoh": 22_500}
SALT_CAP = 10_000
QCD_LIMIT_2026 = 105_000

# 2026 LTCG rates
LTCG_BRACKETS = {
    "single": [(48_350, 0.00), (533_400, 0.15), (float("inf"), 0.20)],
    "mfj":    [(96_700, 0.00), (600_050, 0.15), (float("inf"), 0.20)],
    "mfs":    [(48_350, 0.00), (300_000, 0.15), (float("inf"), 0.20)],
    "hoh":    [(64_750, 0.00), (566_700, 0.15), (float("inf"), 0.20)],
}
NIIT_THRESHOLDS = {"single": 200_000, "mfj": 250_000, "mfs": 125_000, "hoh": 200_000}
NIIT_RATE = 0.038


def ltcg_rate(taxable_income: float, filing_status: FilingStatus) -> float:
    for ceiling, rate in LTCG_BRACKETS[filing_status]:
        if taxable_income <= ceiling:
            return rate
    return 0.20


@dataclass
class StockDonationAnalysis:
    fmv: float
    basis: float
    gain: float
    sell_and_donate_net_deduction_value: float
    donate_stock_deduction_value: float
    capital_gains_tax_avoided: float
    niit_avoided: float
    total_advantage_of_donating_stock: float


def analyze_stock_donation(
    fmv: float,
    basis: float,
    agi: float,
    marginal_income_rate: float,
    filing_status: FilingStatus = "single",
) -> StockDonationAnalysis:
    """Compare donating appreciated stock vs selling and donating cash."""
    gain = max(0.0, fmv - basis)
    cg_rate = ltcg_rate(agi, filing_status)
    cg_tax = gain * cg_rate
    niit = gain * NIIT_RATE if agi > NIIT_THRESHOLDS[filing_status] else 0.0

    cash_after_tax = fmv - cg_tax - niit
    sell_deduction_value = cash_after_tax * marginal_income_rate

    donate_deduction_value = fmv * marginal_income_rate
    advantage = (donate_deduction_value - sell_deduction_value) + cg_tax + niit

    return StockDonationAnalysis(
        fmv=fmv,
        basis=basis,
        gain=gain,
        sell_and_donate_net_deduction_value=sell_deduction_value,
        donate_stock_deduction_value=donate_deduction_value,
        capital_gains_tax_avoided=cg_tax,
        niit_avoided=niit,
        total_advantage_of_donating_stock=advantage,
    )


@dataclass
class BunchingAnalysis:
    years_bunched: int
    annual_charitable: float
    other_itemized: float
    standard_deduction: float
    without_bunching_total_deduction: float
    with_bunching_total_deduction: float
    bunching_benefit_dollars: float
    bunching_tax_savings: float


def analyze_bunching(
    annual_charitable: float,
    other_itemized: float,
    marginal_rate: float,
    filing_status: FilingStatus = "mfj",
    years: int = 2,
) -> BunchingAnalysis:
    """
    Calculate the tax benefit of bunching charitable contributions.

    Parameters
    ----------
    annual_charitable : float
        Your normal annual charitable contribution amount.
    other_itemized : float
        Other itemized deductions (mortgage interest, SALT up to $10k, etc.)
        — apply SALT cap before passing in.
    marginal_rate : float
        Your federal marginal income tax rate.
    filing_status : str
    years : int
        Number of years to bunch into year 1 (default: 2).
    """
    std = STANDARD_DEDUCTION_2026[filing_status]

    # Without bunching: each year compares annual giving + other vs standard
    without_total = 0.0
    for _ in range(years):
        yr_itemized = annual_charitable + other_itemized
        without_total += max(yr_itemized, std)

    # With bunching: year 1 gets all charitable; remaining years take standard
    bunched_year_itemized = (annual_charitable * years) + other_itemized
    with_total = max(bunched_year_itemized, std) + std * (years - 1)

    benefit_dollars = max(0.0, with_total - without_total)
    tax_savings = benefit_dollars * marginal_rate

    return BunchingAnalysis(
        years_bunched=years,
        annual_charitable=annual_charitable,
        other_itemized=other_itemized,
        standard_deduction=std,
        without_bunching_total_deduction=without_total,
        with_bunching_total_deduction=with_total,
        bunching_benefit_dollars=benefit_dollars,
        bunching_tax_savings=tax_savings,
    )


def calculate_qcd_benefit(
    rmd_amount: float,
    qcd_amount: float,
    base_magi: float,
    marginal_income_rate: float,
    itemizing: bool = False,
) -> dict:
    """
    Compare QCD vs regular withdrawal + cash donation.
    """
    qcd_used = min(qcd_amount, QCD_LIMIT_2026, rmd_amount)

    # Regular: RMD is income; deduction only if itemizing
    regular_taxable_increase = rmd_amount * (0 if itemizing else 1)
    regular_tax_cost = regular_taxable_increase * marginal_income_rate

    # QCD: excluded from gross income entirely
    qcd_taxable_increase = rmd_amount - qcd_used
    qcd_tax_cost = qcd_taxable_increase * marginal_income_rate

    magi_reduction = qcd_used
    tax_savings = regular_tax_cost - qcd_tax_cost

    return {
        "qcd_amount_used": qcd_used,
        "regular_tax_cost": regular_tax_cost,
        "qcd_tax_cost": qcd_tax_cost,
        "federal_tax_savings": tax_savings,
        "magi_reduction": magi_reduction,
        "note": "MAGI reduction may also reduce IRMAA surcharges and Social Security taxation.",
    }


# ── Example usage ──────────────────────────────────────────────────────────────
if __name__ == "__main__":
    # Stock donation analysis
    print("=== Appreciated Stock vs Cash Donation ===")
    r = analyze_stock_donation(
        fmv=50_000, basis=10_000, agi=250_000,
        marginal_income_rate=0.32, filing_status="mfj"
    )
    print(f"Stock FMV: ${r.fmv:,.0f}  Basis: ${r.basis:,.0f}  Gain: ${r.gain:,.0f}")
    print(f"Sell-and-donate deduction value: ${r.sell_and_donate_net_deduction_value:,.0f}")
    print(f"Donate-stock deduction value:    ${r.donate_stock_deduction_value:,.0f}")
    print(f"Capital gains tax avoided:       ${r.capital_gains_tax_avoided:,.0f}")
    print(f"NIIT avoided:                    ${r.niit_avoided:,.0f}")
    print(f"Total advantage of stock gift:   ${r.total_advantage_of_donating_stock:,.0f}")

    print()
    print("=== Bunching Strategy (2 years, MFJ) ===")
    b = analyze_bunching(
        annual_charitable=10_000, other_itemized=14_000,
        marginal_rate=0.24, filing_status="mfj", years=2
    )
    print(f"Without bunching total deduction: ${b.without_bunching_total_deduction:,.0f}")
    print(f"With bunching total deduction:    ${b.with_bunching_total_deduction:,.0f}")
    print(f"Bunching benefit:                 ${b.bunching_benefit_dollars:,.0f}")
    print(f"Federal tax savings:              ${b.bunching_tax_savings:,.0f}")

    print()
    print("=== QCD vs Regular RMD + Donation ===")
    q = calculate_qcd_benefit(
        rmd_amount=20_000, qcd_amount=20_000,
        base_magi=95_000, marginal_income_rate=0.22, itemizing=False
    )
    for k, v in q.items():
        print(f"  {k}: {v}")
```

---

## Tools & Calculators

- **[Tax Refund Estimator](https://taxlogic.cc/tools/tax/tax-refund-estimator)** — Model the impact of charitable deductions on your federal tax refund or balance due.
- IRS Publication 526 — Charitable Contributions (AGI limits, substantiation)
- IRS Publication 561 — Determining the Value of Donated Property
- IRS Form 8283 — Noncash Charitable Contributions
- IRC §170 — Charitable contribution deduction authority

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). All formula updates must cite IRC section numbers or IRS publication references. State charitable deduction rules (which vary significantly) are welcome with source links to the state DOR.
