# Retail Banking Products Comparison — SBI vs. HDFC Bank

A structured, formula-driven Microsoft Excel analysis comparing **Regular Savings Accounts**, **Fixed Deposits (FD)**, and **Recurring Deposits (RD)** between India’s largest public-sector bank (**State Bank of India**) and private-sector bank (**HDFC Bank**) over a standardized **3-year tenure**.

## Repository Contents
* **[Banking_Products_Comparison_SBI_vs_HDFC.xlsx](./Banking_Products_Comparison_SBI_vs_HDFC.xlsx)** — 3-tab Excel workbook containing:
  1. **Product Comparison:** Side-by-side interest rates, minimum balance requirements, liquidity rules, premature withdrawal penalties, and DICGC insurance limits.
  2. **Maturity Calculations:** Dynamic payout models built using Excel's built-in `FV()` function and automated `IF()` comparisons.
  3. **Recommendation & Sources:** Goal-matched customer recommendation, downside trade-off, educational disclaimer, and official bank URLs.

---

## Key Maturity Comparison (Standardized 3-Year Tenure)
*Rates checked on: **29 November 2026** | Deposit Insurance: **Up to ₹5,00,000 per depositor per bank (DICGC)***

| Product | Deposit Input | SBI Rate | SBI Maturity | HDFC Rate | HDFC Maturity | Return Difference |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **Savings Account** | ₹1,00,000 lump sum | 2.70% | ₹1,08,407.58 | 3.00% | ₹1,09,380.69 | +₹973.11 (HDFC) |
| **Fixed Deposit (FD)** | ₹2,00,000 lump sum | 6.75% | ₹2,44,478.59 | 7.00% | ₹2,46,287.86 | +₹1,809.27 (HDFC) |
| **Recurring Deposit (RD)** | ₹5,000 / month (36 mos) | 6.75% | ₹2,00,021.51 | 7.00% | ₹2,00,815.13 | +₹793.62 (HDFC) |

*(Note: RD maturity values above use Excel's built-in monthly `FV(rate/12, 36, -5000, 0, 1)` function; quarterly bank-compounded equivalents are ₹1,99,902.43 for SBI and ₹2,00,686.49 for HDFC.)*

---

## Customer Profile & Reasoned Recommendation
* **Sample Customer:** Ananya, a 24-year-old junior analyst earning ₹55,000/month with no upfront lump sum, aiming to build a **₹2,00,000 fund in 3 years** by saving ₹5,000 monthly.
* **Recommended Product:** **HDFC Bank 3-Year Recurring Deposit (₹5,000/month @ 7.00% p.a.)**.
  * **Why it fits:** A Fixed Deposit requires upfront capital she does not have, while a Savings Account yields lower interest (2.70%–3.00%) and makes impulse spending easy. The HDFC RD automates monthly discipline, crosses her ₹2,00,000 goal at maturity, earns more than SBI's 6.75% RD, and stays fully protected under the ₹5,00,000 DICGC insurance limit.
* **Key Downside:** Lower liquidity than a Savings Account—breaking the RD early incurs a **1.00% premature withdrawal penalty** (higher than SBI's 0.50% penalty), missed installments attract late fees, and interest earned is taxable at the depositor's income slab rate.

---

## Official Sources & Disclaimer
* **SBI Retail Domestic Term Deposit Rates:** https://sbi.bank.in/web/interest-rates/deposit-rates/retail-domestic-term-deposits
* **HDFC Bank Fixed Deposit Interest Rates:** https://www.hdfc.bank.in/fixed-deposit/fd-interest-rate
* **RBI / DICGC Deposit Insurance Guide:** https://www.dicgc.org.in/guide-to-deposit-insurance

> **Disclaimer:** Prepared strictly for educational and analytical learning purposes using public bank rate schedules checked on 29 November 2026. Interest rates and banking rules change periodically; this analysis is not personalized or guaranteed financial advice.
