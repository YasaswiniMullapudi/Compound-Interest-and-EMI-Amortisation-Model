# Compound-Interest-and-EMI-Amortisation-Model
Dynamic Excel financial calculator featuring year-by-year compound interest, PMT-verified loan amortisation schedule and interactive rate/tenure scenario dropdowns.
# Compound Interest & Loan EMI Amortisation Model

A dynamic financial modeling project built in **Microsoft Excel** and cross-verified using **Python**, analyzing time-value-of-money compounding, monthly loan amortisation schedules, and interest rate/tenure sensitivity scenarios.

## Repository Contents
* **[Compound_Interest_and_EMI_Calculator.xlsx](./Compound_Interest_and_EMI_Calculator.xlsx)** — Dynamic 3-tab Excel model with isolated input cells, `PMT` formula cross-checks, an interactive `XLOOKUP` scenario dropdown (`8%` vs. `10%`), and a full 60-month amortisation table.
* **[loan_and_compound_interest_validator.py](./loan_and_compound_interest_validator.py)** — Standalone Python script replicating all compound interest, EMI, and what-if calculations to verify zero variance against Excel.

---

## 1. Model Verification Summary (Principal = ₹5,00,000)

* **Compound Interest (8% p.a., Annual Compounding, 5 Years):**
  * Ending Corpus: **₹7,34,664.04** | Total Compound Interest Earned: **₹2,34,664.04**
* **Base Loan Amortisation (8% p.a., 60 Months):**
  * Monthly EMI (`PMT` & Manual Formula): **₹10,138.20**
  * Total Interest Payable: **₹1,08,291.83** | Total Repayment: **₹6,08,291.83**
  * Month 60 Closing Loan Balance: **₹0.00** (Exact reconciliation between Excel and Python)

---

## 2. What-If Scenario Analysis (Rate & Tenure Impact)

| Scenario | Annual Rate | Tenure | Monthly EMI | Total Payable | Total Interest Cost |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Base Case** | 8.00% | 5 Years (60m) | ₹10,138.20 | ₹6,08,291.83 | ₹1,08,291.83 |
| **Rate Hike Case** | 10.00% | 5 Years (60m) | ₹10,623.52 | ₹6,37,411.34 | ₹1,37,411.34 |
| **Extended Tenure Case** | 8.00% | 7 Years (84m) | ₹7,793.11 | ₹6,54,621.00 | ₹1,54,621.00 |
| **Combined Stress Case** | 10.00% | 7 Years (84m) | ₹8,300.59 | ₹6,97,249.73 | ₹1,97,249.73 |

### Key What-If Conclusions
1. **Tenure Extension Trade-Off (5 Years vs. 7 Years at 8%):** Extending the repayment horizon from 5 to 7 years reduces monthly cash outflow by **₹2,345.09/month (-23.1%)**. However, carrying principal over 24 extra months increases total interest cost by **₹46,329.17 (+42.8%)**.
2. **Interest Rate Sensitivity (8% vs. 10% over 5 Years):** A 200 bps interest rate increase raises the monthly EMI by **₹485.32/month (+4.8%)** and adds **₹29,119.51 (+26.9%)** in cumulative interest expense without offering any cash-flow relief.
3. **Total Cost vs. Monthly Payment:** Evaluating only monthly EMI affordability can mask long-term borrowing costs; shorter tenures substantially minimize total interest outflow whenever monthly cash flows permit.
