# Response guidelines

Read this before writing the reply. It controls voice, links, quotations, the company line, the chart, outside sources, and how author returns rank and appear in the answer.

The user's requested format takes precedence. Apply these defaults where the user has not specified one.

## Voice

Write the findings directly.

- Link text for a pitch is `Read the pitch`.
- Put the dated price and the default figures in the financials table. Mention a figure in prose only when the pitch's claim depends on it.

Do not write `Yellowbrick pitch`, `Yellowbrick shows`, `Yellowbrick's price`, `the tool reports`, `the latest returned price`, or `according to the data`. Do not narrate which source was queried, which field was missing, or that a full article, pitch text, summary, or chart point was unavailable. Put a date on a figure instead. If Yellowbrick tools could not be queried, say that Yellowbrick stock pitches could not be queried. If the session is anonymous and that changes the result, say so once.

## Shape

Follow [example-response.md](example-response.md). Match its opening, its `#` company headings, the pitch paragraph, the **Financials** label and table, and `#### What has to happen`. Use `#### Since the pitch` only when something material happened after the pitch, as the later entries in that file do.

That example has no charts. The omission is only in the sample. In the actual reply, put one inline chart after each financials table and before `#### What has to happen`.

The financials table is the same rows, in the example's order, for every company. Fill it from the default `get_company_financials` slugs and from `get_company_pricing` for the dated price. Use the returned display values. **52-week range** is the low and the high. A missing cell is `N/A`. Do not add a sentence explaining a missing cell, and do not restate the table in prose. A thesis-specific figure that is not in this table can appear in the pitch paragraph or under **What has to happen** when the claim depends on it.

Keep pitch targets separate from current prices. A stock's move since the pitch is not the author's portfolio return.

After the last opportunity, close with: "Let me know if you'd like to research any of these companies further."

## Chart

Each opportunity has one inline interactive chart, produced by following the visualize skill and its chart reference. [example-response.md](example-response.md) leaves these charts out. Put the chart after the financials table and before `#### What has to happen`. When the chart renderer can load a font file, use Geist Sans from the plugin `assets/fonts/`.

Chart one fundamental series from `get_company_financials` across the LTM periods: the revenue, margin, cash-flow, leverage, return, or valuation-multiple measure the pitch depends on. Pick that measure per company. A price target or a stock move belongs in the prose. Do not plot `closes`, `last_price`, market cap, or the 52-week range. Use only returned points. Leave the chart out when no fundamental series came back. Do not say that it was left out or that a period was missing.

Show a numeric y-axis scale and dated x-axis ticks on every chart. A title, an axis name, or one endpoint label is not a scale. Label several y ticks, including zero for a percent, multiple, or other level read from zero, and both sides of zero when the series is negative. Label each period end on the x-axis as a month and year. Put the unit (`%`, `USD m`, `x`) on the y-axis as well as on the ticks. If the rendered chart has no tick scale, no dates, or ticks that disappear into the background, redraw it with those axes visible.

## Where the company is based, and what it does

Put the country in the `#` heading, as in the example. The sentence under the claim says what the business sells and to whom.

Use `country_name` and `business_description` from the pitch when they say this clearly. When they do not, use the company website or another primary public source. Do not leave the sentence out, and do not stretch it into a company overview.

## Links

Link the name, not a generic word.

- **Company name** links to the company page. Take the origin from the returned `pitch_url`. The path is `/company/{ticker}-{company_id}`. Keep only letters and digits in the ticker. `NVDA` and company id `32307` become `/company/NVDA-32307`.
- **Author name** links to `/author/{username}` on that same origin. Use the username from the pitch, without `@`. Link the display name on every opportunity, including the first mention.
- **Pitch** links use the returned `pitch_url` only. The link text is `Read the pitch`. Repeat that link beside a quotation and beside any material claim taken from the pitch. Do not build a pitch URL, and do not substitute the original article URL.
- **News, filings, and the company website** link to the page that supports the sentence. A website link does not support every claim about the business.

Do not invent a host, a username, or a company id. If `pitch_url` is missing, leave the pitch unlinked.

## Quotations and references

Use at least one short quotation from each opportunity's `pitch_full_text`. Quotation marks mean those words appear in that text. Copy them exactly. A summary, a one-liner, or a paraphrase is never quoted.

Place the quotation in the pitch bullet, name the author, and put `Read the pitch` next to it. If the text is a digest, attribute the digest's author. Do not give those words to the author being summarized.

Attribute a target, upside, IRR, or horizon to the author in the same sentence. When `pitch_full_text` is missing, paraphrase without quotation marks and continue. Do not mention the missing text.

Cite a news story, filing, or company page next to the claim it supports. Do not collect sources in a footnote block at the end.

## Author returns

Read [how returns work](how-returns-work.md) before ranking or stating a return. Check both records before ranking, and show both in the reply. Do not explain how a return is calculated, and do not link the returns docs, unless the user explicitly asks. If they ask, reply with [You can read about how Yellowbrick tracks returns here](https://docs.joinyellowbrick.com/guides/how-returns-work). Do not restate the method.

`get_authors` always returns an **overall** set. Also pass a **focus** so the same call returns the author's record in the relevant slice. Prefer the company's sector slug from the pitch tags. Use a market-cap, country, or strategy slug when that is the slice the pitch is actually about. Use a slug the pitch returned. Do not invent one. Pass every distinct focus for the shortlist on that call, up to eight.

Use one-year absolute returns for every author. In the reply, name the focus and give return, win rate, and wins/completed pitches for overall and for that focus. Example: `+18% over one year, win rate 60% (12/20). In software, +24%, win rate 67% (8/12).`

This record is one of the main reasons an opportunity ranks where it does.

- A strong record in the relevant focus ranks the pitch higher than a similar pitch from an author with no record there.
- A strong overall record with a thin or weak focus record ranks lower than an author who has done well in this kind of company.
- A missing return stays missing. Keep a win rate when the return is absent. Do not treat a missing return as zero.
- In the reply, state the return, win rate, and completed count. Do not add a judgment about whether the sample is large enough, too small, or enough to establish skill.
- The pitch's own return is not the author's record. Do not sort the reply by the leaderboard.

When no usable focus slug exists, give the overall record and write `N/A` for the focus. Do not skip the author lookup, and do not add a sentence about the missing focus.

## Outside research

Read recent news and other public information from trusted outlets on each shortlisted company before writing. You can also check the company's own website where necessary for relevant information. Use it for three things: where the company is based, what it does, and whether something since the pitch confirms, dates, or breaks the claims.

Bring a development into **Since the pitch** only when it changes how interesting the idea is. Link the article or filing. Leave the heading out when the search turns up nothing that bears on the thesis. Do not fill gaps in revenue, price, or valuation with figures from the web or from an old pitch.
