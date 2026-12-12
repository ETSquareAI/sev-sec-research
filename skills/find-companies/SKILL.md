---
name: find-companies
description: Finds public companies from a research topic rather than a ticker, using SEV's discover_sec_companies search over the text of SEC 10-K and 10-Q filings, and returns each company with previews of the original passages and source links. For when someone wants to know which companies an event, risk, trend, business practice or theme touches, according to what the companies disclosed, and has no company list yet.
---

# Find companies from a research topic

SEV goes from a topic to the companies whose SEC filings discuss it. It searches the text of annual (10-K) and quarterly (10-Q) reports and returns companies with short previews of the original passages, filing details and source links. No ticker is needed to start.

This is the first of three steps. The narrow-with-financials skill adds financial conditions. The dive-deeper skill covers figures and full passages for the companies that remain.

## Before searching

- Each discover_sec_companies search uses one unit of the user's SEV allowance, even when it finds nothing. Reading a passage with get_sec_passage is free.
- Plan the fewest searches that answer the question. If more than one is needed, tell the user how many before running them.
- Run one search at a time. If SEV reports that another search for the account is still running, wait for it to finish.
- If a search fails, times out or returns no response, don't repeat it automatically. It may have finished and counted. Tell the user and ask before trying again.
- If SEV rejects a filter, it names the filter, for example an SIC code it can't match. Tell the user and ask before searching again without that filter or with a corrected value.
- If no search completed, say that no result is available. Don't list companies from memory in its place.
- If SEV's tools aren't available, they may still be starting. If they stay unavailable, tell the user to connect SEV. It is listed under Connectors on this plugin's page.

## Writing the question

- Pass the user's question in plain language. Keep every requirement, relationship and alternative they gave.
- Don't add companies, causes, periods or outcomes they didn't ask for. Don't turn an event that happened into a hypothetical risk, or the reverse. Each of these changes what comes back.
- Filings use formal wording. When the key idea is in everyday words, keep those words and add up to three common filing expressions as examples. For example: "customers switching to cheaper alternatives, such as trading down or moving to private label".
  - The examples illustrate the idea; they aren't extra requirements.
  - A question already in filing language needs nothing added.
- To keep only companies whose reported figures meet conditions, put the conditions in the same question. See narrow-with-financials.

## Choosing the scope

- `sic_codes`: four-digit SEC industry codes, keeping leading zeros, to search within industries. Pass only codes you are sure of; if SEV can't match one, it rejects the search.
- `tickers`: up to 50 tickers, to see how named companies or a peer group discuss the topic. Use `tickers` or `sic_codes`, not both.
- `filed_since`: the earliest filing date to include, as YYYY-MM-DD. It filters by filing date, not by the period a report covers.
- `max_companies`: the most companies to return, from 1 to 50 (10 if not set). It is a ceiling; fewer may come back. Keep the default unless the user asks for more; a long result may be too large to read in full.

## Reading the results

- Results are research leads ranked by relevance to the question. They are not ranked by investment merit, and they don't prove that the topic affected a company.
- Present each company with its evidence and source link. Keep what a filing states separate from what you infer.
- Previews are short and can leave out facts and qualifications. Before quoting a filing or giving an amount or date from it, read the full passage (see dive-deeper).
- Coverage is limited. A missing company, or an empty result, doesn't show that a company's filings never discuss the topic. Say so when it matters, and offer a narrower or differently worded follow-up.
- Pass on any notice SEV returns with the results, such as a note about the reporting period it used.
- Don't present results as a recommendation to buy, sell or hold a security.
