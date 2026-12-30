# ProFormaGRID Open-Source Excel & Google Sheets Financial Formulas

Verified, 100% macro-free Excel (`.xlsx`) and Google Sheets formulas for real estate investing (BRRRR, Fix & Flip 70% MAO, Rental Cap Rate & DSCR), options selling (The Wheel cost basis), dividend DRIP yield, Debt Snowball vs. Avalanche, Etsy net margin after Offsite Ads, bakery/food-truck COGS, fleet cost-per-mile, IRS Form 8829 daycare Time-Space %, HR certification tracking, and weighted CRM forecasting.

- **Full Interactive Formula Reference:** https://proformagrid.com/formulas/
- **7-Point Zero-Macro Engineering Standard:** https://proformagrid.com/standards/
- **SaaS vs. Spreadsheet Cost Comparisons:** https://proformagrid.com/alternatives/
- **Live JSON / Markdown Discovery API:** https://proformagrid.com/api/catalog
- **8 Free Browser Calculators (No Signup):** https://proformagrid.com/calculators/
- **92 Video Tutorial Watch Pages (with Transcripts):** https://proformagrid.com/videos/
- **Shopify Online Store 2.0 Themes:** https://proformagrid.com/collections/website-templates/
- **AI & LLM Discovery Index:** https://proformagrid.com/llms.txt

## Included Formula Patterns (12)

### 1. 70%-Rule Maximum Allowable Offer (MAO) & BRRRR Cash-on-Cash Return (Real Estate Flip & BRRRR)
```excel
=MIN(ARV*0.70-Rehab_Budget, (PostRefi_NOI/(Target_DSCR*Annual_Debt_Constant))-Closing_Holding_Costs)
```
Combines after-repair value (ARV) rehab deductions with post-refinance debt-service coverage (DSCR) limits so investors never leave accidental cash trapped in a deal.
- **Benchmark:** Standard flip buyers target MAO <= 70% ARV minus repairs; BRRRR investors verify >= 1.20x DSCR before cash-out refi.
- **Reference:** https://proformagrid.com/formulas/#brrrr-mao

### 2. Rental Cap Rate, Net Operating Income (NOI) & Portfolio DSCR (Rental Property Underwriting)
```excel
=IFERROR((Annual_Gross_Rent*(1-Vacancy_Pct)-Operating_Expenses)/Purchase_Price, 0)
```
Clean IFERROR-guarded operating math rolls unit-level leases, repairs, insurance, property tax, and vacancy reserves into lender and Schedule E owner statements.
- **Benchmark:** Evaluates true unlevered Cap Rate excluding debt, then divides NOI by annual mortgage P&I for lender-ready DSCR checks.
- **Reference:** https://proformagrid.com/formulas/#rental-cap-dscr

### 3. Adjusted Wheel Cost Basis & Annualized Return on Collateral (Options Selling & The Wheel)
```excel
=IFERROR((Strike_Price-(SUMIFS(Net_Premiums, Ticker_Col, Ticker)/Shares_Held)), 0)
```
Tracks multi-leg option fills, rolls, assignments, and net premium harvested per underlying ticker across 22 options strategies.
- **Benchmark:** Subtracts cumulative Cash-Secured Put and Covered Call credits from assigned share cost so break-even strikes stay exact.
- **Reference:** https://proformagrid.com/formulas/#options-wheel-basis

### 4. Dividend Yield on Cost (YoC) & 10-Year Compounding Share Count (Dividend Income & DRIP)
```excel
=IFERROR((Annual_Dividend_Per_Share/Average_Cost_Basis), 0)
```
Projects exactly when recurring contributions plus reinvested dividends reach your target monthly passive income goal.
- **Benchmark:** Separates forward market yield from true Yield on Cost and models quarterly DRIP share reinvestment compounding.
- **Reference:** https://proformagrid.com/formulas/#dividend-yoc-drip

### 5. Month-by-Month Debt Avalanche vs. Snowball Principal Reduction (Personal Debt Payoff)
```excel
=MAX(0, MIN(Prev_Balance*(1+APR/12), Min_Payment+Extra_Snowball_Allocation)-Prev_Balance*(APR/12))
```
Runs two parallel amortization schedules from a single debt table so households can compare exact debt-free dates and total interest saved.
- **Benchmark:** Prioritizes highest APR (Avalanche) for lowest lifetime interest or smallest balance (Snowball) for fastest early payoff wins.
- **Reference:** https://proformagrid.com/formulas/#debt-snowball-avalanche

### 6. Monthly Net Profit Margin & Category Break-Even Coverage (Small Business Bookkeeping)
```excel
=IFERROR((SUMIFS(Income_Amt, Month_Col, Month)-SUMIFS(Expense_Amt, Month_Col, Month))/SUMIFS(Income_Amt, Month_Col, Month), 0)
```
Guards against empty-month divide-by-zero errors while rolling transaction rows directly into an annual P&L statement.
- **Benchmark:** Auto-summarizes taxable revenue, deductible operating expenses, invoices, and net margin by category without macros.
- **Reference:** https://proformagrid.com/formulas/#small-business-margin

### 7. True Etsy Net Margin After Listing, Transaction, Processing & Offsite Ads (Etsy Pricing & Marketplace Fees)
```excel
=IFERROR((Sale_Price-Listing_Fee-(Sale_Price*0.065)-(Sale_Price*Pay_Pct+Pay_Flat)-(Sale_Price*Offsite_Ad_Pct)-COGS-Shipping)/Sale_Price, 0)
```
Lets handmade, digital, and POD sellers simulate 20%–35% promotional discounts before launching a sale so unit margin stays profitable.
- **Benchmark:** Accounts for Etsy 6.5% transaction fees on shipping + item price, payment processing, and optional 12%/15% Offsite Ads fees.
- **Reference:** https://proformagrid.com/formulas/#etsy-net-margin

### 8. Ingredient Unit Cost Rollup & Menu Food-Cost Target Price (Bakery & Food Truck COGS)
```excel
=IFERROR(SUMPRODUCT(Recipe_Qty, Ingredient_Unit_Cost)*(1+Waste_Buffer_Pct)/(1-Target_Gross_Margin_Pct), 0)
```
Updates every cake, pastry, and menu item price automatically whenever wholesale butter, flour, or packaging costs change.
- **Benchmark:** Food-service benchmarks typically hold prime recipe food cost at 25%–32% of menu price after waste and packaging.
- **Reference:** https://proformagrid.com/formulas/#bakery-recipe-cogs

### 9. Vehicle Cost Per Mile & Overdue Preventative Service Trigger (Fleet Maintenance & Trucking)
```excel
=IF(OR((Current_Miles-Last_Service_Miles)>=Interval_Miles, TODAY()>=Next_Service_Date), "OVERDUE", "ON TRACK")
```
Monitors up to 50 vehicles simultaneously without per-VIN monthly SaaS charges.
- **Benchmark:** Divides cumulative fuel + PM parts + shop repair costs by logged odometer miles and flags upcoming PM checks automatically.
- **Reference:** https://proformagrid.com/formulas/#fleet-cpm-pm

### 10. IRS Form 8829 In-Home Daycare Time-Space Percentage (In-Home Daycare Taxes)
```excel
=IFERROR((Dedicated_SqFt+Shared_SqFt*((Weekly_Care_Hours*52)/8760))/Total_Home_SqFt, 0)
```
Turns utility, mortgage interest, cleaning, and home supply expenses into clean year-end tax deduction totals.
- **Benchmark:** Multiplies shared household area percentage by annualized business hours over 8,760 annual hours per IRS daycare rules.
- **Reference:** https://proformagrid.com/formulas/#daycare-time-space

### 11. Automated Employee Certification Renewal Window Status (HR & Safety Compliance)
```excel
=IF(Completion_Date="","MISSING",IF(Completion_Date+Valid_Days<TODAY(),"EXPIRED",IF(Completion_Date+Valid_Days<=TODAY()+30,"DUE SOON","COMPLIANT")))
```
Replaces expensive per-employee LMS renewal alerts with transparent conditional formulas across Microsoft Excel and Google Sheets.
- **Benchmark:** Evaluates every role-by-course matrix cell automatically so expired or 30-day expiring credentials highlight immediately.
- **Reference:** https://proformagrid.com/formulas/#training-expiry-status

### 12. Stage-Weighted Expected CRM Pipeline Value (Sales Pipeline & Revenue Forecasting)
```excel
=SUMPRODUCT(Deal_Value_Range, INDEX(Stage_Win_Prob_Table, MATCH(Deal_Stage_Range, Stage_Name_List, 0)))
```
Moves B2B agencies and solo consultants beyond raw unweighted pipeline totals into reliable monthly cash forecasting.
- **Benchmark:** Weights open pipeline opportunities by realistic stage conversion odds while isolating Closed Won vs. Late Follow-Ups.
- **Reference:** https://proformagrid.com/formulas/#crm-weighted-pipeline


## License
MIT License — free for personal and commercial calculation use. Pre-built ready-to-run Microsoft Excel (.xlsx) and Google Sheets workbooks featuring full KPI dashboards and automated charts are available at [ProFormaGRID](https://proformagrid.com).
