---
name: find-new-opportunities
description: Find, research, and rank new stock opportunities from Yellowbrick pitches, top authors, and company fundamentals. Use when the user wants new ideas, pitches or companies they might like, a shortlist of opportunities, or what is worth reading now, including when they name no sector or style.
---

# Find new opportunities

Find about 15 to 20 stock opportunities the user is likely to want to read. Research each one enough to explain the pitch, show the relevant fundamentals, and add one inline chart. Present the most interesting first.

Reply in the conversation. This pass does not produce a PDF or a full company report.

Before writing the reply, read [references/response-guidelines.md](references/response-guidelines.md) and [references/example-response.md](references/example-response.md). The guidelines define voice, links, quotations, the company line, the chart, and how author returns rank and appear in the answer. The example is the reply shape. It omits charts; the actual reply still includes one per company.

End every list with: "Let me know if you'd like to research any of these companies further." If the user then names one or more of those companies, stop the list and follow the company-research skill for an in-depth write-up of each named company. Do not rebuild the list unless they ask for more ideas.

## Evidence

Yellowbrick is the source for pitches, author records, financial tables, and current pricing. Quote a pitch only from `pitch_full_text` returned by `get_pitch`. Cite the returned `pitch_url`. Do not invent a withheld title, thesis, company, return, or link. A locked pitch is not a researched opportunity.

`pitch_date` is when the author published. `added_on` is when Yellowbrick indexed it. An old article indexed this week is not a new opportunity. Missing values stay missing. When a tool returns `ok: false`, tell the user the error, include `upgrade_url` or `sign_in_url` when present, and continue with the pitches you can read. If Yellowbrick tools cannot be called, say that Yellowbrick stock pitches could not be queried.

## Workflow

### 1. Determine the preference

Read the request and the conversation for a market, situation, or person: sector, country, market cap, strategy, long or short, a kind of setup, a named author, or companies like one already discussed.

Use that preference for every search below. Carry forward a preference the user already accepted.

When the user states no preference, do not ask them to pick one. Look for new pitches from top authors and say that this is the assumption.

Call `get_current_user` once. Author subscriptions are a taste signal for ranking. They are the search universe only when the user asks for authors they follow. Saved filter names are available searches, not a default universe. If `user` is null, continue with public pitches. Mention connecting Yellowbrick once when locked pitches, followed authors, saved filters, or watchlists would change the result.

### 2. Plan the search

Turn the user's words into a search plan before calling the search tools. A view is not itself a sector or a keyword.

1. **Business outcomes.** Name what would have to change for the user to be right: revenue, spending, costs, or the multiple. "AI is overvalued" might mean data-center spending fails to earn its cost, or that the buyers of that equipment are the expensive ones. Use the reading that fits their words. Ask only when two readings would search opposite sets of companies.
2. **Who is helped and who is hurt.** List a few concrete activities on each side. For that AI view, losers might be GPU suppliers and software priced on AI seats. Beneficiaries might be companies that gain if that spending slows. Do not stop at the slogan.
3. **Longs and shorts.** Search bullish pitches on the beneficiaries and bearish pitches on the losers. Search both sides unless the user asked for one. A bullish pitch on a loser does not fit just because it mentions the theme.
4. **Tags and keywords.** For each side, name a sector, country, or market-cap tag in ordinary words, plus a keyword for the mechanism the tag is too broad to catch. "Technology" plus the keyword "data center" is a search. "Technology" alone is not. Tags of the same type match as OR. Tags of different types match as AND. A keyword matches the pitch text. Do not invent a tag slug. Let `generate_search_params`, `get_top_pitches`, and `get_trending_companies` map the words. If the returned `search_params` omit the keyword, add it and search again with the same other filters.

Run a separate search for each side. "Bearish pitches on AI infrastructure in the last 3 months" and "bullish pitches on companies that benefit if AI spending slows, from the last 3 months" are two searches.

When the user named no view, skip this translation. The plan is the default top-pitch list, the default trending-company list, and recent pitches from top authors.

**Recency.** Unless the user names a period, a horizon, or asks for older or all-time pitches, a more recent `pitch_date` is more interesting than an older one. Give each planned search a window of about the last three months, wide enough to find the current debate, and then prefer the newer pitch when two ideas are otherwise close. `added_on` is the index date, not the publication date. An old article indexed this week is not recent. Follow an explicit window such as "last two years" or "all time" instead of this default.

### 3. Collect candidates

Run the searches from the plan. Always call `get_top_pitches` and `get_trending_companies`, once per side of the plan. Run them with the other searches in this step, not after the shortlist is already chosen. Read the `filters` each call applied. Pass that side's words as `query`, including bullish or bearish and the three-month window when the user did not name a period. Leave `query` off only when the plan is the default list. Do not ask for elite authors unless the user did.

`get_top_pitches` returns pitches ranked by realized return. The default list is recent portfolio actions. Take unlocked rows with a company as candidates. A pitch here has already moved, so it is evidence the idea has worked so far, not proof the claim was right.

`get_trending_companies` is the top-companies list: companies being pitched now, ranked by how far those pitches have moved. Take the leading unlocked companies and the pitches nested on each row. Several authors on one name, or a large move, is a reason to research it even when no single pitch leads the pitch list.

Also catch pitches that are too new to have a return:

- **Named preference.** For each side of the plan, call `generate_search_params` with that side's sentence, then `search_pitches` with the returned `search_params` only when `ok` is true. Set `sort` to `recently_added`. Keep the planned keyword.
- **Named author.** Resolve the username with `search_authors` when it is uncertain. Call `search_pitches` with `author_username` and `sort` `recently_added`. Still use the two ranking lists. A pitch from that author that also appears on either list is a stronger candidate.
- **No preference.** Call `get_top_authors` with no query. It ranks authors by one-year realized return. For the highest-ranked authors who have usernames, call `search_pitches` with `author_username`, `sort` `recently_added`, and a small `limit`, until about 20 unlocked companies are in hand. Use one cursor only when a page has no readable pitch.

Draw the pool from all of these lists. Do not keep a pitch only when its author is also on the top-author list. Prefer `initiate` and `increase` when the user wants something to buy, and a clearly bearish position when they want a short. Skip closes unless the user asked for exits.

### 4. Shortlist before the deep read

Aim for 15 to 20 companies. One pitch per company: the most recent substantive thesis. Drop locked cards, digests that only restate another author, and pitches with no identifiable company. If fewer than 15 survive, present the survivors rather than padding the list.

### 5. Research each shortlisted company

Batch `get_pitch` for every selected `pitch_id`. After those pitches are read, call `get_authors` once with every username and the focuses those pitches support. Call `get_company_financials` and `get_company_pricing` per company. Do not call `get_pitch_download_url`.

For each company:

1. **Confirm the company.** Reuse `company_id` from the pitch or trending row. If it is missing, call `search_companies` and keep the returned id, listing, currency, and website. Ask only when two plausible companies remain.
2. **Read the pitch.** From `get_pitch`, keep the title, author, `pitch_date`, sentiment, `position_decision_type`, upside, downside, price target, IRR, time horizon, tags, `business_description`, and `pitch_url`. Read `pitch_full_text` far enough to state the claim, the catalyst, and the risk in the author's terms. If `thesis.next` has a later update from the same author, read that update and treat it as the current view. Separate an original thesis from a restatement.
3. **Pull the default fundamentals, plus the chart series.** Call `get_company_financials` for every shortlisted company with `period: "ltm"` and `number_of_periods` of at least 4. Read [available metrics](references/available-metrics.md). Always request the default slugs, because the reply table uses them: `market_cap`, `last_price`, `pe`, `ev_ebitda`, `ev_sales`, `dividend_yield`, `pb`, `week_52_high`, `week_52_low`, `revenue_ltm`, `ebitda_ltm`, `roe_ltm`, `total_debt_ltm`. Passing `metrics` replaces the default, so include every one of those slugs. Add the chart slug when it is not already in that list, and add a slug the thesis depends on when the table would otherwise hide it. A bank, a pre-profit company, or a cash-flow argument still gets those extra measures in the prose. Income and cash-flow figures are LTM. Balance-sheet figures are point-in-time. Do not fill a gap with a number from the web or from an old pitch.
4. **Pull the current price.** Call `get_company_pricing` for the dated price, equity value, and enterprise value. Keep that pricing date distinct from period-end figures inside the financials. State the price in the reply. Do not use `closes` as the chart.
5. **Check the author's returns.** Read [references/how-returns-work.md](references/how-returns-work.md) before ranking or stating a return. Do not explain how a return is calculated, and do not link the returns docs, unless the user explicitly asks. If they ask, reply with [You can read about how Yellowbrick tracks returns here](https://docs.joinyellowbrick.com/guides/how-returns-work). Do not restate the method. Call `get_authors` once for every selected username, with `timeframe` `1y`. The call always returns an overall set. Also pass a `focus` for the slice this pitch is about, using a slug from the pitch tags: sector first, otherwise market cap, country, or strategy. Pass each distinct focus for the shortlist on that same call, up to eight. Do not invent a slug. Keep return, win rate, wins, and completed count for the overall set and for the matching focus. Pitch returns are not the author's portfolio return. In the reply, state those figures and do not judge whether the sample establishes skill. These two records are a primary input to the ranking in the next step.
6. **Read the company in public sources.** Search recent news, the company website, and other primary pages. Establish where it is based, what it sells, and whether anything since the pitch confirms, dates, or breaks the claim. Use `country_name` and `business_description` when they already say this. Financial figures still come from `get_company_financials` and `get_company_pricing`.
7. **Test the claim.** Compare the author's forecast and horizon with the current price, the LTM figures, and any material public development. Note what is already visible and what still depends on a future event. Do not treat a return as proof that the operating claim was right.

Drop a name when the pitch, the company, or the author record is too incomplete to explain the idea. A full company-research report is the follow-up, not part of this pass.

### Chart each opportunity

Follow the visualize skill, including its chart reference, and draw one inline interactive chart for each company. Place it with that opportunity. When the chart renderer can load a font file, use Geist Sans from the plugin `assets/fonts/` (`../../assets/fonts/` from this skill).

The chart is a fundamental series from `get_company_financials`, not the stock price. A price target, a multiple, or a move since the pitch is a reason to name the operating measure that would have to change. It is not a reason to plot `closes`.

While reading the pitch, pick the one measure the claim depends on, then request that slug for at least four LTM periods. Vary the measure across companies. Match it to the argument:

- Demand, volume, or spending: `revenue_ltm`.
- Margin expansion or compression: `gross_profit_margin`, `ebitda_margin`, or `net_income_margin`.
- Cash generation or capital intensity: `levered_free_cash_flow`, `cash_from_operations`, or `ebitda_less_capex`.
- Leverage: `net_debt_to_ebitda` or `total_debt_ltm`.
- A bank or insurer: `roe_ltm`, `book_value_per_share`, or `tangible_book_value`. A pre-profit company: revenue or cash burn, not an earnings multiple.
- The shares are cheap or expensive against the business: the multiple the pitch uses, such as `ev_sales` or `ev_ebitda`, across those periods. That is still a fundamentals chart.

Chart only returned points for that slug. If the slug is missing for most periods, choose the next measure the pitch actually argues. Do not fall back to `closes`, `last_price`, market cap, or the 52-week range. Leave the chart out when no fundamental series came back, and do not mention the omission. One chart per company. Do not invent points for a missing period.

The chart has to be readable without the table. Give it a numeric y-axis scale and dated x-axis ticks. An axis title such as "Percent" or "LTM period end", or a single endpoint callout, does not replace those ticks. These rules override a minimal or axis-free default in the visualize skill:

- **Y-axis.** Show several labeled ticks. Include zero for a percent, a multiple, or a level that is meaningful from zero. If the series crosses zero, include the negative range and zero. Title the axis with the unit (`%`, `USD m`, `x`), separate from the tick labels.
- **X-axis.** Label the period-end dates, as a month and year, so each point can be identified. Do not leave the axis as the words "LTM period end" with no dates.
- **Check.** Look at the rendered chart. If the tick scale or the date labels are missing, or the ticks are the same color as the background, redraw it with the axes visible before continuing.

### 6. Rank by how interesting the opportunity is

Order the survivors yourself. Put the most interesting opportunity first. A high rank from `get_top_pitches` or `get_trending_companies` is a reason to look, and a reason to rank a researched idea higher when the claim still holds. It is not the order of the reply.

An opportunity is interesting when one sentence can say what is misunderstood, who is making the claim, and what evidence would confirm or kill it. The author's record is one of the main ranking signals. Compare authors on the same one-year horizon. A strong record in the relevant focus ranks above a similar pitch from an author with no record there. A strong overall record does not rescue a thin or weak record in that focus.

Unless the user named a period or asked for older pitches, rank a more recent `pitch_date` above an older pitch that is otherwise similar. Recency outweighs a modest difference in leaderboard rank. It does not outweigh a clearly stronger claim or a clearly stronger author record in the relevant focus. Inside a window the user named, do not penalize a pitch for being the oldest one they asked to see.

Rank higher when more of these are also true:

- The pitch makes a specific claim with a catalyst, a valuation gap, or a real disagreement, on the side of the plan it was searched for.
- The current price, the financials, and recent public information make that claim intelligible.
- The idea matches a preference the user stated. A followed author breaks a tie.

Rank lower, or drop, a duplicate of a stronger pitch on the same company, a digest, a stale publication, a claim you cannot connect to a current figure, or an author record too small to interpret. When two pitches survive on one company, present the stronger one and mention the other in a sentence.

Present about 15 to 20 opportunities, most interesting first. Present fewer when fewer survive. Present more only when the user asked for a larger number.

### 7. Write the reply

Follow [references/response-guidelines.md](references/response-guidelines.md).

Open the way [references/example-response.md](references/example-response.md) does. When the user stated a view, say what it was taken to mean: the business outcome, and whether these are longs, shorts, or both. When they stated no view, say these are recent ideas from top authors. Do not list the keywords or the tool calls. Name the main limitation in one sentence when the list is thin, a tool failed, or several strong pitches were locked. Then the opportunities, most interesting first.

Write each opportunity in the shape of [references/example-response.md](references/example-response.md), and add the chart that file leaves out. Link the author name to the author page, quote the pitch when `pitch_full_text` is present, state what the company sells, and show the author's overall return and the return in the relevant focus. Do not mention missing pitch text. Do not add a methods section.

Close the reply with: "Let me know if you'd like to research any of these companies further."
