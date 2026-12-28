# Available metrics

`get_company_financials` returns `{ key, label, value, currency }` on every period. `value` is a display string such as `$331.84B`, `$517.53`, `28.47`, or `4.3%`. A missing figure is `N/A`. Money metrics set `currency` to an ISO code. Ratios, percents, and plain numbers set it to null.

Pass `company_id` alone for the default slugs, latest LTM period on or before today. Omit `metrics` for that default. Pass `metrics` with any slugs below to request those keys instead.

The slug does not change with `period`. On `ltm`, statement lines are trailing twelve months. On `annual` or `quarterly`, the same slug is that filing. Price, market cap, and the computed valuation ratios are as of that period end.

Default: `market_cap`, `last_price`, `pe`, `ev_ebitda`, `ev_sales`, `dividend_yield`, `pb`, `week_52_high`, `week_52_low`, `revenue_ltm`, `ebitda_ltm`, `roe_ltm`, `total_debt_ltm`

Core: `revenues`, `revenue_ltm`, `gross_profit`, `net_income`, `ebit`, `ebitda_ltm`, `cash_from_operations`, `levered_free_cash_flow`, `total_debt_ltm`, `net_debt`, `net_debt_to_ebitda`, `return_on_common_equity`, `roe_ltm`, `current_ratio`, `tangible_book_value`, `last_close_tev_to_revenue`, `last_close_tev_to_ebit`, `last_close_tev_ebitda`, `presentation_tev_to_ebit`, `presentation_tev_to_ebitda`, `presentation_tev_to_revenue`, `current_tev_to_ebit`, `current_tev_to_ebitda`, `current_tev_to_revenue`, `reported_tev_to_ebit`, `reported_tev_to_ebitda`, `reported_tev_to_revenue`, `last_close_pe`, `operating_income`, `sales`, `effective_tax_rate`, `effective_tax_rate_collected`, `total_equity`, `cash_and_equivalents`, `cash_and_short_term_investments`, `gross_profit_margin`, `unlevered_free_cash_flow`, `return_on_assets`, `ebitda_margin`, `net_income_margin`, `ebitda_less_capex`, `return_on_capital`, `total_debt_to_capital`, `ebit_to_interest`, `ebitda_to_interest`, `cash_per_share`, `book_value_per_share`, `dividend_per_share`, `payout_ratio`, `revenue_per_share`, `free_cash_flow_per_share`, `continuing_operations_margin`, `days_inventory_outstanding`, `days_sales_outstanding`, `days_payable_outstanding`, `working_capital`, `net_working_capital`, `last_close_altman_z`, `partial_altman_z`

CAGR: `total_revenues_7yr_cagr`, `total_revenues_10yr_cagr`, `total_assets_10yr_cagr`, `net_income_5yr_cagr`, `net_income_3yr_cagr`, `diluted_eps_3yr_cagr`, `diluted_eps_5yr_cagr`, `ebitda_7yr_cagr`, `ebitda_3yr_cagr`, `unlevered_free_cash_flow_10yr_cagr`, `cash_from_operations_7yr_cagr`, `cash_from_operations_10yr_cagr`, `unlevered_free_cash_flow_5yr_cagr`, `levered_free_cash_flow_10yr_cagr`, `gross_profit_7yr_cagr`, `net_income_10yr_cagr`, `total_assets_5yr_cagr`, `total_assets_3yr_cagr`, `common_equity_3yr_cagr`, `common_equity_10yr_cagr`

Price: `last_close_tev_ebitda`, `last_close_pe`, `last_price`, `last_close_market_cap`, `last_close_tev`, `week_52_low`, `week_52_high`, `dividend_yield`, `pb`, `price_to_tangible_book`, `price_change_from_52w_high`, `price_change_from_52w_low`, `price_as_pct_of_52w_high`, `price_as_pct_of_52w_low`

Volume: `average_volume`, `average_volume_1y`, `average_volume_6m`, `average_volume_3m`, `average_volume_1m`, `average_volume_1w`

Shareholder returns: `dividend_per_share`, `payout_ratio`, `common_dividends_paid`, `dividend_per_share_5yr_cagr`, `dividend_per_share_7yr_cagr`, `dividend_per_share_10yr_cagr`, `dividend_per_share_3yr_cagr`, `dividend_per_share_2yr_cagr`, `dividend_per_share_1yr_growth`, `common_and_preferred_dividends_paid`, `common_dividends_declared`, `special_dividend_per_share`, `special_dividend_per_share_non_recurring`

`market_cap`, `pe`, `ev_ebitda`, and `ev_sales` are computed. They are included in the default list. When you pass `metrics`, include the slug if you want that figure. TEV for those ratios comes from the same period end. Price target is a pitch figure from `get_pitch`.

| Slug | Label | What it is |
| --- | --- | --- |
| `market_cap` | Market Cap | Company market cap from CIQMARKETCAP on or before the period end. Displayed compact, such as $3.81T. |
| `last_price` | Last Price | CapIQ name: Last Close Price. Price or per-share amount. |
| `pe` | P/E | Market cap divided by net income for that period. The stored CapIQ P/E is last_close_pe. |
| `ev_ebitda` | EV/EBITDA | TEV divided by EBITDA for that period. The stored CapIQ multiple is last_close_tev_ebitda. |
| `ev_sales` | EV/Sales | TEV divided by revenue for that period. |
| `dividend_yield` | Dividend | CapIQ name: Dividend Yield. Percent. |
| `pb` | P/B | CapIQ name: Last Close Price / Book Value. Ratio. |
| `week_52_high` | 52W High | CapIQ name: Last Close 52 Week High. Price or per-share amount. |
| `week_52_low` | 52W Low | CapIQ name: Last Close 52 Week Low. Price or per-share amount. |
| `revenue_ltm` | Revenue (LTM) | CapIQ name: Total Revenues. Currency, scaled from the filing unit, such as $331.84B. |
| `ebitda_ltm` | EBITDA (LTM) | CapIQ name: EBITDA. Currency, scaled from the filing unit, such as $331.84B. |
| `roe_ltm` | ROE (LTM) | CapIQ name: Return On Equity %. Percent. |
| `total_debt_ltm` | Total Debt (LTM) | CapIQ name: Total Debt. Currency, scaled from the filing unit, such as $331.84B. |
| `revenues` | Revenues | Currency, scaled from the filing unit, such as $331.84B. |
| `gross_profit` | Gross Profit | Currency, scaled from the filing unit, such as $331.84B. |
| `net_income` | Net Income | CapIQ name: Net Income - (IS). Currency, scaled from the filing unit, such as $331.84B. |
| `ebit` | EBIT | Currency, scaled from the filing unit, such as $331.84B. |
| `cash_from_operations` | Cash from Operations | Currency, scaled from the filing unit, such as $331.84B. |
| `levered_free_cash_flow` | Levered Free Cash Flow | Currency, scaled from the filing unit, such as $331.84B. |
| `net_debt` | Net Debt | Currency, scaled from the filing unit, such as $331.84B. |
| `net_debt_to_ebitda` | Net Debt / EBITDA | Ratio. |
| `return_on_common_equity` | Return on Common Equity | Number. A millions unit is shown as currency instead. |
| `current_ratio` | Current Ratio | Ratio. |
| `tangible_book_value` | Tangible Book Value | Currency, scaled from the filing unit, such as $331.84B. |
| `last_close_tev_to_revenue` | Last Close TEV / Total Revenue | Last close total enterprise value divided by total revenue. |
| `last_close_tev_to_ebit` | Last Close TEV / EBIT | Last close total enterprise value divided by EBIT, including equity income from affiliates. |
| `last_close_tev_ebitda` | Last Close TEV / EBITDA | Ratio. |
| `presentation_tev_to_ebit` | Presentation TEV / EBIT | Enterprise value from the transaction presentation, divided by EBIT. |
| `presentation_tev_to_ebitda` | Presentation TEV / EBITDA | Enterprise value from the transaction presentation, divided by EBITDA. |
| `presentation_tev_to_revenue` | Presentation TEV / Revenues | Enterprise value from the transaction presentation, divided by revenue. |
| `current_tev_to_ebit` | Current Calculated TEV / EBIT | Enterprise value as of the transaction's current or final date, divided by LTM EBIT. |
| `current_tev_to_ebitda` | Current Calculated TEV / EBITDA | Enterprise value as of the transaction's current or final date, divided by LTM EBITDA. |
| `current_tev_to_revenue` | Current Calculated TEV / Revenues | Enterprise value as of the transaction's current or final date, divided by LTM revenue. |
| `reported_tev_to_ebit` | As Reported TEV / EBIT | Transaction enterprise value, as reported, divided by LTM EBIT. |
| `reported_tev_to_ebitda` | As Reported TEV / EBITDA | Transaction enterprise value, as reported, divided by LTM EBITDA. |
| `reported_tev_to_revenue` | As Reported TEV / Revenues | Transaction enterprise value, as reported, divided by LTM revenue. |
| `last_close_pe` | Last Close Price / Earnings | Ratio. |
| `operating_income` | Operating Income | Revenue minus total operating expenses. |
| `sales` | Sales | Revenue from the company's primary activities, before other and miscellaneous revenue. |
| `effective_tax_rate` | Effective Tax Rate | Income tax expense divided by earnings before tax, including unusual items. Blank when either side is negative. |
| `effective_tax_rate_collected` | Effective Tax Rate (Collected) | Income tax expense as a percentage of taxable income, as the company presents it. |
| `total_equity` | Total Equity | Preferred equity, common equity, and minority interest. |
| `cash_and_equivalents` | Cash And Equivalents | Cash and instruments maturing within three months. |
| `cash_and_short_term_investments` | Total Cash And Short Term Investments | Cash and equivalents plus short-term investments and trading asset securities. |
| `gross_profit_margin` | Gross Profit Margin % | Gross profit divided by total revenue. |
| `unlevered_free_cash_flow` | Unlevered Free Cash Flow | After-tax EBIT, plus depreciation and stock-based compensation, minus capex, intangibles, and the change in net working capital. CapIQ uses a 37.5% statutory tax rate. |
| `return_on_assets` | Return on Assets | After-tax EBIT divided by average total assets. CapIQ applies a 37.5% tax factor. |
| `ebitda_margin` | EBITDA Margin % | EBITDA divided by total revenue. |
| `net_income_margin` | Net Income Margin % | Net income divided by total revenue. |
| `ebitda_less_capex` | EBITDA - CAPEX | EBITDA minus capital expenditure. |
| `return_on_capital` | Return on Capital % | EBIT divided by equity, debt, and deferred tax liabilities. |
| `total_debt_to_capital` | Total Debt / Total Capital | Total debt divided by preferred equity, common equity, total debt, and minority interest. |
| `ebit_to_interest` | EBIT / Interest Expense | EBIT divided by total interest expense. Blank when EBIT is not positive. |
| `ebitda_to_interest` | EBITDA / Interest Expense | Lease-adjusted EBITDA divided by total interest expense. Blank when EBITDA is not positive. |
| `cash_per_share` | Cash Per Share | Cash and equivalents divided by shares outstanding on the balance sheet date. |
| `book_value_per_share` | Book Value / Share | Common equity minus hybrid equity securities, divided by shares outstanding on the balance sheet date. |
| `dividend_per_share` | Dividend Per Share | Price or per-share amount. |
| `payout_ratio` | Payout Ratio | Ratio. |
| `revenue_per_share` | Revenue Per Share | Total revenue divided by basic weighted average shares outstanding. |
| `free_cash_flow_per_share` | Free Cash Flow / Share | Cash from operations, preferred dividends, capex, and purchases of intangibles, divided by basic weighted average shares. |
| `continuing_operations_margin` | Continuing Operations Margin % | Earnings from continuing operations divided by total revenue. |
| `days_inventory_outstanding` | Days Inventory Outstanding | Average inventory divided by cost of goods sold, times the days in the period. Blank above 600 days. |
| `days_sales_outstanding` | Days Sales Outstanding | Average receivables divided by revenue, times the days in the period. Blank above 600 days. |
| `days_payable_outstanding` | Days Payable Outstanding | Average accounts payable divided by purchases, times the days in the period. |
| `working_capital` | Working Capital | Total current assets minus total current liabilities. |
| `net_working_capital` | Net Working Capital | Current assets excluding cash, minus current liabilities excluding short-term debt and the current portion of leases. |
| `last_close_altman_z` | Last Close Altman Z Score | Altman Z score using the last close. |
| `partial_altman_z` | Partial Altman Z | Partial Altman Z score. |
| `total_revenues_7yr_cagr` | Total Revenues, 7 Yr. CAGR % | Seven-year compound annual growth in total revenue. Blank when either period is not positive. |
| `total_revenues_10yr_cagr` | Total Revenues, 10 Yr. CAGR % | Ten-year compound annual growth in total revenue. Blank when either period is not positive. |
| `total_assets_10yr_cagr` | Total Assets, 10 Yr. CAGR % | Ten-year compound annual growth in total assets. Blank when either period is not positive. |
| `net_income_5yr_cagr` | Net Income, 5 Yr. CAGR % | Five-year compound annual growth in net income. Blank when either period is not positive. |
| `net_income_3yr_cagr` | Net Income, 3 Yr. CAGR % | Three-year compound annual growth in net income. Blank when either period is not positive. |
| `diluted_eps_3yr_cagr` | Diluted EPS, 3 Yr. CAGR % | Three-year compound annual growth in diluted earnings per share. |
| `diluted_eps_5yr_cagr` | Diluted EPS, 5 Yr. CAGR % | Five-year compound annual growth in diluted earnings per share. |
| `ebitda_7yr_cagr` | EBITDA, 7 Yr. CAGR % | Seven-year compound annual growth in EBITDA. Blank when either period is not positive. |
| `ebitda_3yr_cagr` | EBITDA, 3 Yr. CAGR % | Three-year compound annual growth in EBITDA. Blank when either period is not positive. |
| `unlevered_free_cash_flow_10yr_cagr` | Unlevered Free Cash Flow, 10 Yr. CAGR % | Ten-year compound annual growth in unlevered free cash flow. Blank when either period is not positive. |
| `cash_from_operations_7yr_cagr` | Cash From Operations, 7 Yr. CAGR % | Seven-year compound annual growth in cash from operations. Blank when either period is not positive. |
| `cash_from_operations_10yr_cagr` | Cash From Operations, 10 Yr. CAGR % | Ten-year compound annual growth in cash from operations. Blank when either period is not positive. |
| `unlevered_free_cash_flow_5yr_cagr` | Unlevered Free Cash Flow, 5 Yr. CAGR % | Five-year compound annual growth in unlevered free cash flow. Blank when either period is not positive. |
| `levered_free_cash_flow_10yr_cagr` | Levered Free Cash Flow, 10 Yr. CAGR % | Ten-year compound annual growth in levered free cash flow. Blank when either period is not positive. |
| `gross_profit_7yr_cagr` | Gross Profit, 7 Yr. CAGR % | Seven-year compound annual growth in gross profit. Blank when either period is not positive. |
| `net_income_10yr_cagr` | Net Income, 10 Yr. CAGR % | Ten-year compound annual growth in net income. Blank when either period is not positive. |
| `total_assets_5yr_cagr` | Total Assets, 5 Yr. CAGR % | Five-year compound annual growth in total assets. Blank when either period is not positive. |
| `total_assets_3yr_cagr` | Total Assets, 3 Yr. CAGR % | Three-year compound annual growth in total assets. Blank when either period is not positive. |
| `common_equity_3yr_cagr` | Common Equity, 3 Yr. CAGR % | Three-year compound annual growth in common equity. Blank when either period is not positive. |
| `common_equity_10yr_cagr` | Common Equity, 10 Yr. CAGR % | Ten-year compound annual growth in common equity. Blank when either period is not positive. |
| `last_close_market_cap` | Last Close Market Cap | Last close price times shares outstanding, summed across share classes. |
| `last_close_tev` | Last Close TEV | Last close market cap plus debt, preferred stock, and minority interest, minus cash. Standard companies also subtract long-term marketable securities. Not available for banks, brokers, or financial services. |
| `price_to_tangible_book` | Last Close Price / Tangible Book Value | Last close price divided by tangible book value. |
| `price_change_from_52w_high` | Price Change from 52 Week High | Percent change in the last close from the 52-week high. |
| `price_change_from_52w_low` | Price Change from 52 Week Low | Percent change in the last close from the 52-week low. |
| `price_as_pct_of_52w_high` | Price as % of 52 Week High | Last close as a percentage of the 52-week high. |
| `price_as_pct_of_52w_low` | Price as % of 52 Week Low | Last close as a percentage of the 52-week low. |
| `average_volume` | Average Volume | Average trading volume. |
| `average_volume_1y` | Last Year Average Volume | Average trading volume over the last year. |
| `average_volume_6m` | Last Six Month Average Volume | Average trading volume over the last six months. |
| `average_volume_3m` | Last Three Month Average Volume | Average trading volume over the last three months. |
| `average_volume_1m` | Last Month Average Volume | Average trading volume over the last month. |
| `average_volume_1w` | Last Week Average Volume | Average trading volume over the last week. |
| `common_dividends_paid` | Common Dividends Paid | Currency, scaled from the filing unit, such as $331.84B. |
| `dividend_per_share_5yr_cagr` | Dividend Per Share, 5 Yr. CAGR % | Percent. |
| `dividend_per_share_7yr_cagr` | Dividend Per Share, 7 Yr. CAGR % | Percent. |
| `dividend_per_share_10yr_cagr` | Dividend Per Share, 10 Yr. CAGR % | Percent. |
| `dividend_per_share_3yr_cagr` | Dividend Per Share, 3 Yr. CAGR % | Percent. |
| `dividend_per_share_2yr_cagr` | Dividend Per Share, 2 Yr. CAGR % | Percent. |
| `dividend_per_share_1yr_growth` | Dividend Per Share, 1 Yr. Growth % | Percent. |
| `common_and_preferred_dividends_paid` | Common & Preferred Stock Dividends Paid | Currency, scaled from the filing unit, such as $331.84B. |
| `common_dividends_declared` | Common Stock Dividends Declared (Incl. Special) | Currency, scaled from the filing unit, such as $331.84B. |
| `special_dividend_per_share` | Special Dividend Per Share | Price or per-share amount. |
| `special_dividend_per_share_non_recurring` | Special Dividend Per Share - Non-Recurring | Price or per-share amount. |
