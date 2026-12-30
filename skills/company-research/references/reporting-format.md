# Default investment report format

This is the default house format for company research. A user's template, custom style, section choices or output requirements override these presentation defaults. Preserve source accuracy, dated figures and readable evidence in every format. Adapt the analysis and metrics to the business; do not carry company-specific assumptions into another report.

## Contents

- Report structure and content
- Evidence, dates and financial conventions
- Pitch and author performance tables
- Writing style
- Visual specification
- Charts and exhibits
- Production and final review

## Report structure and content

### Opening and page header

Use a repeated page header, left aligned:

`[Company name] / Yellowbrick Investing Inc.`

Place the report date on the right, for example `11 October 2026`. Use proper company casing and ordinary publisher casing, never forced all caps. Add a thin black horizontal rule and a short orange accent at its left edge.

Open the report with the company name and ticker, the date, and a single clear takeaway sentence. The subtitle should state the investment tension or conclusion in concrete terms. Avoid a metadata strip of listing, data-provider and price dates. Put those dates beside the relevant numbers or in a compact source note.

### Executive Summary

Place this section at the top with **four to six complete bullet sentences**. Cover the company's economics, the decisive financial trend, valuation, the main disagreement or risk, and the next evidence that could change the case. Use the findings of the whole report. Include specific numbers and link an attributed thesis where useful. Do not make the summary a list of sections to come.

### Company overview and key fundamentals

Briefly describe the company's country/base, listing, products or services, customers and how it earns revenue. Link its website. Explain the place it occupies in the value chain and any concentration that determines its economics. Keep this introductory description short enough to sit above the fundamentals.

Show a **borderless fundamentals table** near the front. Use two parallel label/value pairs per row when space permits. Metric names are bold; values are black and semibold, right aligned. No outer box, cell grid, colored fill or dashboard cards.

Select the most relevant available fundamentals, normally:

| Label              |               Value | Label            |               Value |
| ------------------ | ------------------: | ---------------- | ------------------: |
| **Price**          | Currency and amount | **Equity value** | Currency and amount |
| **Enterprise value** | Currency and amount | **LTM revenue**  | Currency and amount |
| **LTM EBIT**       | Currency and amount | **LTM EBITDA**   | Currency and amount |
| **Gross margin**   |             Percent | **EBIT margin**  |             Percent |
| **LTM net income** | Currency and amount | **P/E**          |            Multiple |
| **Cash**           | Currency and amount | **Total debt**   | Currency and amount |
| **EV/EBITDA**      |            Multiple | **EV/sales**     |            Multiple |

This is a layout example, not a mandatory metric list. Substitute appropriate metrics such as book value, ROE, cash burn or free cash flow when more meaningful. Do not display a negative earnings multiple as evidence of cheapness. Use a muted `N/A` for unavailable values and explain an economically inapplicable valuation measure only when needed.

Below the table, state the exact pricing date, LTM period end and balance-sheet date. Allow the opening material to flow onto another page rather than compressing the type to force it onto one page.

### Analysis

Use **Analysis** as the main section title. Use actual secondary headings for substantive arguments; do not leave them as bold run-in text. Each heading should state a finding or causal relationship. Develop the current investment case in a connected order, typically:

1. Business economics: who buys, how demand becomes revenue, market structure and customer bargaining power.
2. Financial evidence: growth, margins, cash generation, balance sheet and the causes of changes.
3. Competitive position: pricing, retention, substitutes and the durability of advantages.
4. Valuation: dated current multiples, what forecasts imply, and what growth or rerating is required.
5. The principal disputed risks and catalysts, including evidence that could falsify the case.
6. Outcomes of older predictions that still inform the current decision.

Change the order when it improves the argument. A bank, a cyclical producer and a pre-profit technology company require different operating questions. Include peers, geographic exposure, regulation or patents only when material. Do not force irrelevant subsections or give every pitch equal space.

Include a compact historical table and substantive chart exhibits. Use at least four available comparable financial periods and enough history to show the relevant inflection. The text should explain why the figures changed and what that means for the thesis, rather than reciting every table cell.

Where older predictions matter, use a compact audit:

| Pitch and forecast                          | Outcome                                                      | Assessment                                                                        |
| ------------------------------------------- | ------------------------------------------------------------ | --------------------------------------------------------------------------------- |
| Linked author, date, prediction and horizon | Subsequent financial result or verified event, with its date | Supported, missed, partially supported or unresolved; evidence-backed explanation |

Compare like periods and definitions. Separate a missed growth target from a delayed catalyst, and a conditional risk from an event that has already occurred. A price return alone does not validate an operating forecast. If the cause of a miss is unknown, identify the unresolved cause rather than inventing one. Keep the audit subordinate to the current case.

### Pitch Author Performance

Place this section toward the end. Use the most recent company-specific pitch from each selected author, sorted by publication date descending. For extensive coverage, include authors discussed in the report and state the scope rather than producing an unreadable census.

Use separate pitch and author tables as described below. Landscape pages are appropriate for these tables. Keep substantive author-performance interpretation short: focus on comparable horizons, sample sizes and whether the available record supports a conclusion about skill.

### Key takeaways

End the narrative with **Key takeaways**. Summarize the opportunity and the conditions required for it to work, concrete monitoring conditions, the research questions that remain open, and important upcoming dates. Use short subsections such as **Opportunity and conditions**, **Further research**, and **Important dates**.

Name the observation that would support or weaken the thesis. Replace "monitor execution" with an observable measure such as retention, order conversion, margins, capital needs or customer adoption. Include a date/event/investment-relevance table when there are confirmed upcoming events. Label expected windows as expected; an approval expiry is not necessarily a decision date. Do not invent events to fill the section.

Full-page chart exhibits may follow this final narrative section. A compact source note should identify Yellowbrick financials, the financial and pricing dates, and the author-statistics snapshot date.

## Evidence, dates and financial conventions

- Use Yellowbrick figures for financial tables, fundamentals, valuation inputs and chart series. Derive growth and margins from those figures where appropriate. Do not silently combine another provider's series or a pitch estimate with historical actuals.
- Every `get_company_financials` query uses `period: "ltm"`. Label income and cash-flow figures as LTM to the stated date; cash, debt and other balance-sheet figures are period-end balances. Quarter labels on a chart identify LTM period ends, not standalone quarterly results.
- Keep currencies and scaling consistent. Preserve sufficient calculation precision internally; round sensibly for presentation. Use one decimal for headline percentages and currency amounts, and one or two decimals for multiples when useful. Use percentage points for margin changes.
- Use dated statements such as `Price on YYYY-MM-DD` and `LTM to YYYY-MM-DD`. Use pricing-date equity value and enterprise value for current valuation; identify the earnings period. Do not imply that a historical period-end multiple is today's multiple.
- Treat returned figures as facts with dates. Avoid "latest returned price," "Yellowbrick's latest price," "the tool reports," or similar retrieval language. Put provenance in concise source notes rather than throughout the prose.
- Name the author and link the **specific returned Yellowbrick pitch URL** beside each material attributed claim, quotation, forecast or disagreement. Repeat the citation when the claim reappears in another section. Link pitch titles in tables. Never replace these with original article links, search pages or fabricated Yellowbrick URLs.
- Cite official business announcements, filings or regulators for nonfinancial facts and dates. Link the source that supports the claim, close to the relevant sentence. A company website link alone does not support every claim about the business.
- Quote short, exact passages from genuine `pitch_full_text` read through `get_pitch`. Do not put synthetic summaries in quotation marks or treat a digest's words as its underlying author's words. Attribute the digest when quoting it. Preserve the source's meaning and comply with quotation limits across the entire report.
- Attribute pitch estimates, forward earnings, targets and probabilities to their authors through nearby links. Make their assumptions explicit. Do not add repeated caveats about which tool lacks a geographic breakdown or repeatedly announce that the report is comparing pitches.
- Keep known limitations precise and local: unavailable data, an unconfirmed date, an incomplete sample or an unresolved forecast. Do not weaken verified facts with vague retrieval qualifiers.

## Pitch and author performance tables

### Company-specific pitches

Use columns:

`Author | Pitch | Date | Decision | Since pitch | 1-month pitch return`

Link each pitch title to its returned Yellowbrick URL. Use recognizable display names. Preserve the actual decision: Initiate long, Add long, Pass, Monitor, or the supported equivalent. Do not convert a pass into a long recommendation.

Use the pitch's returned performance fields; do not recompute an endpoint from unrelated pricing. State the endpoint when returned. If it is unspecified, add one short table note. A stock's gain after a Pass is not a portfolio gain. Explain the direction and basis of short-pitch returns if the returned definition differs from the stock's price return.

### Author track records

Default columns:

`Author | Overall 1 month | [Focus] 1 month | Overall 1 year | [Focus] 1 year | Pitches / actions | Rank`

Replace `[Focus]` with the relevant sector or other chosen focus. Match horizons, absolute/excess basis and sentiment across rows; name the basis if it could be ambiguous. Counts cover the returned author-wide pitch and portfolio action totals unless labeled otherwise.

Each populated performance cell has two lines:

```text
+12.4%
67% (2/3)
```

The first is the return. The second is the win rate and wins/completed observations. Explain the win-rate line once above the table. See [how returns work](how-returns-work.md). Do not explain how a return is calculated, and do not link the returns docs, unless the user explicitly asks. If they ask, reply with [You can read about how Yellowbrick tracks returns here](https://docs.joinyellowbrick.com/guides/how-returns-work). Do not restate the method. An author record's fixed-horizon pitch statistics are not a realized portfolio return. Explain material small samples below the table; do not infer persistent skill from one completed pitch.

**Missing values:** when return and win rate are both unavailable, display **one muted gray `N/A`**. Never print `N/A N/A`, `N/A (n=N/A)`, or `N/A (n=0)`. If one metric is available, preserve it: for example, a muted `N/A` on the return line and `100% (1/1)` below. Missing is not zero. Use the same muted treatment for missing pitch returns.

**Rank:** the header is **Rank**, and classifications are **Elite**, **Rising**, or **None**. Map an explicit Elite/Rising tier from the author record to the corresponding label; map a null or explicit no-tier classification to None. Do not show numerical leaderboard positions, `Elite / Rising rank`, or `N/A / N/A`. Do not infer a tier from returns or absence from a limited leaderboard. If the classification lookup fails entirely, omit the column with a brief note instead of falsely assigning None.

Align numerical pitch returns and counts to the right where practical. Author names and titles are left aligned. Use restrained green/red for positive/negative returns; win rates, sample counts and ranks remain black. Avoid colored heatmaps or badge clutter.

## Writing style

Write concise, specific investment analysis for an expert audience. Lead each paragraph with its finding, support it with facts or a linked author claim, and explain the implication. Describe the mechanism: how an order change affects revenue, how a margin change affects profit, or what a target multiple assumes.

Prefer a heading such as "Earnings recovered before revenue reached its previous peak" to "A compelling opportunity in a changing landscape." Use sentence case for analytical subheadings and preserve proper nouns. The named report sections above may retain their specified capitalization.

Avoid abstract openings such as "the business landscape explains the attraction and fragility," promotional language, generic transitions and unsupported adjectives. Replace "subsequent Yellowbrick evidence" with **Outcome** and the actual result. Do not narrate source selection with statements such as "the newest pitches deserve the most weight." Apply that weighting through the report's substance and space allocation.

Use short verified quotations often enough that the reader can hear the actual disagreement, but integrate them into analysis rather than compiling excerpts. Keep the current case prominent. Repeated retellings of old pitches, long author biographies and lists of every available ratio distract from the decision.

## Visual specification

Aim for a finished institutional investment report: bold hierarchy, black text, disciplined spacing, precise tables and restrained financial color. Use Bloomberg-inspired clarity without copying its branding or adding decorative terminals, logos or background graphics.

### Type and color

| Element                     | Default                                                   |
| --------------------------- | --------------------------------------------------------- |
| Main font                   | Geist Sans / Geist, embedded in the PDF and chart exports |
| Body                        | Regular, about 9.8-10.5 pt, 14-15 pt leading              |
| Company title               | Bold, about 30-32 pt                                      |
| Main section heading        | Bold, about 18-20 pt                                      |
| Secondary heading           | Semibold, about 11.5-13 pt                                |
| Table text                  | About 8.2-9 pt, with enough leading for two-line cells    |
| Source notes and furniture  | About 7.5-8.5 pt; legible at normal viewing size          |
| Main text                   | Black `#000000`                                           |
| Secondary text              | Gray `#626262`                                            |
| Missing values              | Muted gray `#8A8A8A`                                      |
| Accent                      | Orange `#F36523`, used sparingly                          |
| Alternating table rows      | White and light gray `#F3F3F3`                            |
| Positive / negative returns | Green `#147D3F` / red `#BA2525`                           |
| Links                       | Restrained blue `#155CA2`                                 |

Use the Geist Sans files bundled with this plugin in `assets/fonts/`: `Geist-Regular.ttf`, `Geist-Medium.ttf`, `Geist-SemiBold.ttf`, `Geist-Bold.ttf` and `Geist-Italic.ttf`. From this skill those files are at `../../assets/fonts/`. Embed those files in the PDF and chart exports. Keep `assets/fonts/OFL.txt` with the font files. Verify that chart rendering also uses Geist rather than silently falling back to another font.

Use regular, medium, semibold and bold weights consistently. Reserve italics for occasional titles or quotation emphasis. Keep punctuation, decimal precision, date formats and capitalization consistent. Align numerical columns; use tabular numerals where supported. Never use dark blue as the main body color.

### Pages and tables

- Default to A4 portrait for narrative and landscape for wide performance tables or exhibits. Use approximately 42 pt side margins, 56 pt top clearance and 48 pt bottom clearance. Scale thoughtfully for a user-specified page size.
- Keep the company/publisher header and date in consistent positions. Use a small company/ticker/country footer and understated page numbers. Give standalone exhibits the same header treatment.
- Use black header bands with white semibold type for analytical and performance tables, light alternating rows and minimal horizontal rules. Avoid vertical grids and heavy boxes. The upfront fundamentals remain fully borderless.
- Give text columns sufficient width, wrap long pitch titles, and keep data columns aligned. Split wide content into purpose-built tables rather than shrinking everything.
- Keep headings with the following text. Repeat table headers across pages when a split is unavoidable. Keep an audit row intact; avoid a solitary row at the bottom of a page. Prefer an intentional page break when a table fits cleanly on the next page.
- Use white space deliberately. Do not create giant title pages, empty section pages, colored panels or decorative cards. Do not force a fixed page count at the expense of clarity.

## Charts and exhibits

Use standard plotting/vector tools for financial charts, with at least two substantive exhibits for a full report when the data supports them. Choose exhibits that answer the investment question: growth versus profitability, cash conversion, leverage, unit economics or a valuation requirement. Do not add filler charts to meet a count.

Each exhibit should contain:

- A conclusion-led title, such as "Margins recovered faster than sales."
- An exhibit number, subject and date range on a separate subtitle line.
- Clearly labeled panels, series, dates and units. Use plain units such as `USD m`, `SEK m`, `%` or `x`, positioned separately from the headline. Put LTM and period-end definitions in the subtitle or notes, without awkward qualifiers in the chart title.
- Selective endpoint labels, a few useful headline figures and an annotation explaining the material inflection. Every highlight must be supported by the data.
- A compact source/method note identifying Yellowbrick, the period basis and any calculation. State when quarter labels are LTM period ends.

Use black for the primary series, gray for context and orange for the focal series or period. Maintain the report's Geist typography and white background. Prefer direct labels; use simple legends only where needed. Use light gridlines, deliberate tick spacing and generous margins. Start bars at zero. Avoid 3D effects, gradients, excessive markers, crowded value labels, arbitrary dual axes and unexplained color changes.

Chart only returned series or transparent calculations from them. Do not smooth missing observations, invent intermediate values or chart an author's forecast as an actual. Label any forecast/scenario distinctly and cite its pitch. Keep current valuation assumptions separate from historical financial evidence.

Default exports are a self-contained SVG or equivalent vector file and a high-resolution PNG, approximately 300 dpi at intended print size. Ensure fonts are embedded or otherwise portable. Render each exhibit at the report's final size and confirm that labels, notes and data remain readable. Place exhibits near the discussion when feasible; full-page exhibits at the end are acceptable with clear cross-references in the analysis.

## Production and final review

Default deliverables are the report PDF, editable Markdown and standalone chart exports. Respect a user request for another format or an inline-only answer. Use stable, descriptive filenames and the workspace's designated output directory.

Before delivery:

1. Reconcile the summary, fundamentals, historical table, valuation, charts and prose to the same dated inputs. Check units, rounding, growth calculations and percentage-point changes. Verify any implied earnings calculation behind a forward multiple.
2. Verify quotations against the text read, attribution against the correct author, and every pitch link against its returned Yellowbrick URL. Ensure cited evidence supports the nearby claim.
3. Check historical forecast assessments for matched time horizons and distinguish missed, supported and unresolved predictions. Confirm current pitches drive the main argument.
4. Check author horizons, focus labels, sample sizes, pitch/action counts and tier classifications. Missing cells show one muted N/A and available partial data is retained.
5. Render the finished PDF and inspect every page, with close inspection of tables and charts at normal reading size. Check font embedding, clipping, overlaps, missing glyphs, headings, page breaks, repeated headers and link behavior. Correct defects and inspect the changed pages again.
6. Confirm all requested sections and user style overrides are present, and the editable source matches the PDF. Deliver the finished files with a concise description; mention only material data or production limitations.
