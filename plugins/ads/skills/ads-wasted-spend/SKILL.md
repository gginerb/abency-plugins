---
name: ads-wasted-spend
description: "Find Google Ads wasted spend, the search terms and keywords that cost money without converting, and turn them into negative keywords with the right match type. Use when the user asks about wasted ad spend, irrelevant search terms, a search terms report, negative keywords, or where the Google Ads budget leaks."
---

# Google Ads wasted spend and negative keywords

1. Call `list_brands` and confirm the brand has `google_ads` connected.
2. Call `ads_search_terms` ordered by `cost` with a `limit` of 200 or more. It covers about the last 90 days of Search and Shopping campaigns; Performance Max does not expose search terms.
3. Call `ads_overview` for the same 90 days to get the account's cost per conversion.
4. **Sort the terms** into three groups:
   - **Irrelevant**: unrelated to what the business sells, such as jobs, free, second hand, a competitor's own name or a different product. Candidates for negative keywords.
   - **Relevant, no conversion yet**: compare the term's cost with the account's cost per conversion. Below it, the term has not had enough clicks to judge.
   - **Relevant and expensive**: a bid, ad or landing page question, not a negative.
   When a term's relevance depends on the business, ask the user. Do not guess from campaign names.
5. **Report**: total cost of terms with clicks and no conversion, as a share of spend. Then a table of the candidates: term, cost, clicks, conversions, proposed negative and match type.
6. **Pick the match type**: EXACT for one wasted query; PHRASE for a word pattern that is always wrong (for example "jobs"); BROAD only for single words that are never relevant. Group terms that share a root into one negative.
7. **Add the negatives the user approves**, one proposal each, with `ads_prepare_negative_keyword` at campaign level, following ads-change-safety: show the campaign, keyword and match type, get a yes, then `ads_execute_change`.

## Rules

- Never add a negative that could block the brand's own name or its main products.
- Negatives here are campaign level. If the same negative is needed in many campaigns, say so, and suggest a shared negative list in Google Ads.
- Report the cost in the account currency.
