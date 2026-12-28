---
name: company-research
description: Research a publicly traded company through Yellowbrick pitches, author track records and fundamentals, and produce an evidence-backed investment report with professional charts and formatting.
---

# Company research

Write for an investment professional evaluating a company that has been pitched on Yellowbrick. Explain how the business makes money, the current investment debate, what the data establishes, and what must happen for the investment case to work.

## Reporting preferences

Before drafting a full report, read [references/reporting-format.md](references/reporting-format.md). It defines the default content, writing, tables, charts, typography and deliverables.

**The user's requested format takes precedence over this default.** Follow a supplied template, house style, custom section order, length, language or output format. Apply the defaults only where the user has not specified a preference. Carry forward accepted preferences and annotations when revising an existing report. A custom visual style does not justify inventing facts, quotations, classifications or data.

For a narrow follow-up or a specific question, answer that request directly; do not force a full report or repeat completed research.

## Research workflow

Call `get_access` once before the research tools. If it reports that the connection is signed in, call `get_current_user` once. If the connection is anonymous, continue with public pitches and mention connecting Yellowbrick once when locked pitches would change the report. If Yellowbrick tools cannot be called, say that Yellowbrick stock pitches could not be queried.

### 1. Identify the company

Use `search_companies` with the name or ticker and retain the returned `company_id`, listing, currency and website. Reuse an identity already confirmed by the user. Ask for clarification only when materially different companies or listings remain plausible.

### 2. Read the relevant pitches

- Call `search_pitches` with `search_params.company_id`. Inspect publication dates as well as added dates; recently indexed research may be old. Use cursors where needed to cover the current debate and relevant historical forecasts. Do not describe an incomplete page as exhaustive.
- Fetch selected records together with `get_pitch`, using `pitch_ids`. Include the current substantive thesis, credible contrary views, and older pitches with predictions that can now be tested. Read later updates from the same author where available.
- Record each pitch's title, author, publication date, decision, thesis, numerical forecasts, catalysts, risks, returns and returned Yellowbrick `pitch_url`. Distinguish an original thesis from a digest or restatement of another author's work.
- Read accessible original articles for additional context when useful, respecting tool access rules. Quote a pitch only from genuine `pitch_full_text` returned by `get_pitch`; summaries and synthetic synopses are not verbatim author text. Paraphrase and attribute when full text is unavailable. Respect applicable quotation limits.
- Cite the returned Yellowbrick pitch URL whenever discussing that pitch. Do not substitute the original publication URL or construct a missing link. Respect locked or withheld fields and continue with accessible evidence.

### 3. Obtain financial history and dated pricing

- Use Yellowbrick for historical financials, current fundamentals, pricing and valuation inputs. **Every `get_company_financials` call must explicitly use `period: "ltm"`.** Request at least four available periods; prefer eight to twelve when needed to explain a cycle, recovery or older prediction.
- Read [references/available-metrics.md](references/available-metrics.md) before selecting metric slugs. Request metrics that explain this business, rather than relying solely on the default list. Choose appropriate measures for financial companies, loss-making businesses and other cases where conventional EBITDA multiples are unhelpful.
- Use `get_company_pricing` for the dated price, equity value and enterprise value. Financials may include historical period-end pricing; keep that distinct from the current valuation date.
- Preserve the returned currency, units, financial period and pricing date. Income and cash-flow measures are LTM; balance-sheet measures are point-in-time even when their metric names contain `ltm`. Missing values remain missing.
- Calculate growth, margins and valuation transparently from compatible Yellowbrick figures. Distinguish calculated metrics from returned metrics internally. Keep current valuation separate from author forecasts, adjusted earnings and scenario assumptions. Never replace a missing financial figure with a web estimate or an old pitch number presented as fact.

### 4. Verify the business and catalysts

Use the company website, official announcements, filings and relevant regulators to establish products, customers, competition, operating changes and upcoming dates. These sources provide business context; Yellowbrick remains the source of the financial tables and chart series.

Verify time-sensitive claims and dates. Distinguish a scheduled result, a legal expiry, management's expected decision window and an author's catalyst forecast. If useful, research a small set of relevant peers through Yellowbrick on a consistent period and valuation basis; include comparisons only when they clarify the investment debate.

### 5. Obtain author performance

- Read [references/how-returns-work.md](references/how-returns-work.md) before interpreting pitch or author returns. Do not explain how a return is calculated, and do not link the returns docs, unless the user explicitly asks. If they ask, reply with [You can read about how Yellowbrick tracks returns here](https://docs.joinyellowbrick.com/guides/how-returns-work). Do not restate the method.
- Call `get_authors` with all selected usernames together, batching only when necessary. Obtain comparable overall and relevant focus-area return sets. Default to one-month and one-year horizons, using separate calls for each horizon.
- Choose the focus from the company's relevant returned tags, normally its sector or industry. Confirm the slug rather than inventing it. Keep horizon, absolute/excess basis and sentiment filter consistent across authors and scopes.
- Retain returns, win rates, wins/completed observations, pitch counts and portfolio action counts. Use `search_authors` or another supported author record for Elite/Rising tier information. A capped leaderboard's omissions do not prove an author has no tier.
- Do not equate pitch outcomes with realized portfolio returns. Preserve available win rates even if the corresponding average return is missing. Follow the reference's missing-value and Rank presentation rules.

### 6. Synthesize and test the theses

Lead with the current operating facts and the most recent relevant investment case. Build a connected explanation of demand, economics, competitive position, financial trends, valuation and the decisive risks. Give older pitches a supporting role unless their unresolved claims remain central.

For material historical forecasts, compare the stated prediction and time horizon with subsequent Yellowbrick data or verified events. Mark what was supported, missed, partially supported or remains unresolved. Explain the cause only to the extent the evidence establishes it. Do not test an annual target against an unrelated LTM window, or treat an event that occurred before a pitch as validation of that pitch's future prediction.

Name and link authors near their claims, use short verified quotations where they sharpen the debate, and separate facts, author assumptions and the report's own conclusions. Avoid arranging the main analysis as a sequence of pitch summaries.

### 7. Produce and check the report

Apply the user's format or the reporting reference. For the default, deliver a polished PDF, editable Markdown and exportable charts. Use the available document/PDF tooling; embed fonts, render the finished PDF and inspect all pages. Check numerical consistency, quote fidelity, Yellowbrick links, table readability, page breaks and chart labels before delivery.

When revising an approved report, preserve its substantive conclusions and data unless the requested change or new evidence warrants a revision. Make the same content corrections in the editable source. Deliver the finished files with a brief description of material limitations, without narrating routine tool operations.
