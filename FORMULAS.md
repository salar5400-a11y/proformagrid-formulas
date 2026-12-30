# Complete Formula & Benchmark Reference (12 Patterns)

## 70%-Rule Maximum Allowable Offer (MAO) & BRRRR Cash-on-Cash Return
- **Niche:** Real Estate Flip & BRRRR
- **Formula:** `=MIN(ARV*0.70-Rehab_Budget, (PostRefi_NOI/(Target_DSCR*Annual_Debt_Constant))-Closing_Holding_Costs)`
- **How it works:** Combines after-repair value (ARV) rehab deductions with post-refinance debt-service coverage (DSCR) limits so investors never leave accidental cash trapped in a deal.
- **Benchmark:** Standard flip buyers target MAO <= 70% ARV minus repairs; BRRRR investors verify >= 1.20x DSCR before cash-out refi.
- **Templates:** [BRRRR Real Estate Calculator](https://proformagrid.com/products/brrrr-real-estate-calculator-4583703430/) | [Fix and Flip Deal Analyzer](https://proformagrid.com/products/fix-and-flip-deal-analyzer-4580678172/)

## Rental Cap Rate, Net Operating Income (NOI) & Portfolio DSCR
- **Niche:** Rental Property Underwriting
- **Formula:** `=IFERROR((Annual_Gross_Rent*(1-Vacancy_Pct)-Operating_Expenses)/Purchase_Price, 0)`
- **How it works:** Clean IFERROR-guarded operating math rolls unit-level leases, repairs, insurance, property tax, and vacancy reserves into lender and Schedule E owner statements.
- **Benchmark:** Evaluates true unlevered Cap Rate excluding debt, then divides NOI by annual mortgage P&I for lender-ready DSCR checks.
- **Templates:** [Rental Portfolio Command Center](https://proformagrid.com/products/rental-portfolio-command-center-4623408721/)

## Adjusted Wheel Cost Basis & Annualized Return on Collateral
- **Niche:** Options Selling & The Wheel
- **Formula:** `=IFERROR((Strike_Price-(SUMIFS(Net_Premiums, Ticker_Col, Ticker)/Shares_Held)), 0)`
- **How it works:** Tracks multi-leg option fills, rolls, assignments, and net premium harvested per underlying ticker across 22 options strategies.
- **Benchmark:** Subtracts cumulative Cash-Secured Put and Covered Call credits from assigned share cost so break-even strikes stay exact.
- **Templates:** [Options Trading Journal](https://proformagrid.com/products/options-trading-journal-4584569278/)

## Dividend Yield on Cost (YoC) & 10-Year Compounding Share Count
- **Niche:** Dividend Income & DRIP
- **Formula:** `=IFERROR((Annual_Dividend_Per_Share/Average_Cost_Basis), 0)`
- **How it works:** Projects exactly when recurring contributions plus reinvested dividends reach your target monthly passive income goal.
- **Benchmark:** Separates forward market yield from true Yield on Cost and models quarterly DRIP share reinvestment compounding.
- **Templates:** [Dividend Portfolio Tracker Spreadsheet](https://proformagrid.com/products/dividend-portfolio-tracker-spreadsheet-4584164798/)

## Month-by-Month Debt Avalanche vs. Snowball Principal Reduction
- **Niche:** Personal Debt Payoff
- **Formula:** `=MAX(0, MIN(Prev_Balance*(1+APR/12), Min_Payment+Extra_Snowball_Allocation)-Prev_Balance*(APR/12))`
- **How it works:** Runs two parallel amortization schedules from a single debt table so households can compare exact debt-free dates and total interest saved.
- **Benchmark:** Prioritizes highest APR (Avalanche) for lowest lifetime interest or smallest balance (Snowball) for fastest early payoff wins.
- **Templates:** [Debt Snowball & Avalanche Payoff Planner](https://proformagrid.com/products/debt-snowball-avalanche-payoff-planner-4581332269/)

## Monthly Net Profit Margin & Category Break-Even Coverage
- **Niche:** Small Business Bookkeeping
- **Formula:** `=IFERROR((SUMIFS(Income_Amt, Month_Col, Month)-SUMIFS(Expense_Amt, Month_Col, Month))/SUMIFS(Income_Amt, Month_Col, Month), 0)`
- **How it works:** Guards against empty-month divide-by-zero errors while rolling transaction rows directly into an annual P&L statement.
- **Benchmark:** Auto-summarizes taxable revenue, deductible operating expenses, invoices, and net margin by category without macros.
- **Templates:** [Small Business Bookkeeping Spreadsheet](https://proformagrid.com/products/small-business-bookkeeping-spreadsheet-4582593212/)

## True Etsy Net Margin After Listing, Transaction, Processing & Offsite Ads
- **Niche:** Etsy Pricing & Marketplace Fees
- **Formula:** `=IFERROR((Sale_Price-Listing_Fee-(Sale_Price*0.065)-(Sale_Price*Pay_Pct+Pay_Flat)-(Sale_Price*Offsite_Ad_Pct)-COGS-Shipping)/Sale_Price, 0)`
- **How it works:** Lets handmade, digital, and POD sellers simulate 20%–35% promotional discounts before launching a sale so unit margin stays profitable.
- **Benchmark:** Accounts for Etsy 6.5% transaction fees on shipping + item price, payment processing, and optional 12%/15% Offsite Ads fees.
- **Templates:** [Etsy Pricing Calculator Spreadsheet](https://proformagrid.com/products/etsy-pricing-calculator-spreadsheet-4583388910/)

## Ingredient Unit Cost Rollup & Menu Food-Cost Target Price
- **Niche:** Bakery & Food Truck COGS
- **Formula:** `=IFERROR(SUMPRODUCT(Recipe_Qty, Ingredient_Unit_Cost)*(1+Waste_Buffer_Pct)/(1-Target_Gross_Margin_Pct), 0)`
- **How it works:** Updates every cake, pastry, and menu item price automatically whenever wholesale butter, flour, or packaging costs change.
- **Benchmark:** Food-service benchmarks typically hold prime recipe food cost at 25%–32% of menu price after waste and packaging.
- **Templates:** [Comprehensive Bakery Order Tracker & Recipe Costing Spreadsheet](https://proformagrid.com/products/comprehensive-bakery-order-tracker-recipe-costing-spreadsheet-4583868485/) | [Food Truck COGS & Menu Pricing Calculator](https://proformagrid.com/products/food-truck-cogs-menu-pricing-calculator-4581637637/)

## Vehicle Cost Per Mile & Overdue Preventative Service Trigger
- **Niche:** Fleet Maintenance & Trucking
- **Formula:** `=IF(OR((Current_Miles-Last_Service_Miles)>=Interval_Miles, TODAY()>=Next_Service_Date), "OVERDUE", "ON TRACK")`
- **How it works:** Monitors up to 50 vehicles simultaneously without per-VIN monthly SaaS charges.
- **Benchmark:** Divides cumulative fuel + PM parts + shop repair costs by logged odometer miles and flags upcoming PM checks automatically.
- **Templates:** [Fleet Maintenance Log Spreadsheet](https://proformagrid.com/products/fleet-maintenance-log-spreadsheet-4584258674/)

## IRS Form 8829 In-Home Daycare Time-Space Percentage
- **Niche:** In-Home Daycare Taxes
- **Formula:** `=IFERROR((Dedicated_SqFt+Shared_SqFt*((Weekly_Care_Hours*52)/8760))/Total_Home_SqFt, 0)`
- **How it works:** Turns utility, mortgage interest, cleaning, and home supply expenses into clean year-end tax deduction totals.
- **Benchmark:** Multiplies shared household area percentage by annualized business hours over 8,760 annual hours per IRS daycare rules.
- **Templates:** [In-Home Daycare Tax & Expense Tracker](https://proformagrid.com/products/in-home-daycare-tax-expense-tracker-4581786753/)

## Automated Employee Certification Renewal Window Status
- **Niche:** HR & Safety Compliance
- **Formula:** `=IF(Completion_Date="","MISSING",IF(Completion_Date+Valid_Days<TODAY(),"EXPIRED",IF(Completion_Date+Valid_Days<=TODAY()+30,"DUE SOON","COMPLIANT")))`
- **How it works:** Replaces expensive per-employee LMS renewal alerts with transparent conditional formulas across Microsoft Excel and Google Sheets.
- **Benchmark:** Evaluates every role-by-course matrix cell automatically so expired or 30-day expiring credentials highlight immediately.
- **Templates:** [Training Matrix Tracker](https://proformagrid.com/products/training-matrix-tracker-4622730350/)

## Stage-Weighted Expected CRM Pipeline Value
- **Niche:** Sales Pipeline & Revenue Forecasting
- **Formula:** `=SUMPRODUCT(Deal_Value_Range, INDEX(Stage_Win_Prob_Table, MATCH(Deal_Stage_Range, Stage_Name_List, 0)))`
- **How it works:** Moves B2B agencies and solo consultants beyond raw unweighted pipeline totals into reliable monthly cash forecasting.
- **Benchmark:** Weights open pipeline opportunities by realistic stage conversion odds while isolating Closed Won vs. Late Follow-Ups.
- **Templates:** [Client CRM & Sales Pipeline Tracker](https://proformagrid.com/products/client-crm-sales-pipeline-tracker-4583318693/)
