---
name: narrow-with-financials
description: Narrows a set of companies with conditions on their reported financial figures, using SEV's discover_sec_companies search, either together with a research topic or on its own within an industry or a ticker list. Applies when someone wants companies that discuss a topic and also meet a financial condition, such as revenue growth versus the prior year or an operating margin above a level, or wants companies that meet financial conditions.
---

# Narrow companies with financial conditions

SEV checks numeric conditions against the figures companies reported in their filings. A condition can narrow a topic search, or it can select companies on its own.

## What a condition can say

- A reported figure above or below a value. Examples: "operating margin above 20%", "net income below zero".
- A change versus the same period a year earlier. Examples: "revenue grew more than 10% versus the prior fiscal year", "operating income declined". Word growth as a change, such as "grew revenue by more than 15% versus the prior year"; in testing, SEV did not match the phrase "revenue growth above 15%" to a measure.
- For the latest reported fiscal year, or a fiscal year the user names. Keep every condition in one question on the same year.
- For the company as a whole. A condition on one segment or product line isn't checked against figures.
- Conditions can be combined with "and", "or" and "not". Keep to a few measures in one question.
- A condition can use these twelve measures: revenue, cost of revenue, gross profit, gross margin, operating income, operating margin, net income, net margin, operating cash flow, capital expenditures, free cash flow, and research and development expense.
- Other measures, such as the current ratio or return on equity, can't be used as a condition. Narrow with the topic and any of the twelve first, then look up the other measure for the companies that remain (see dive-deeper) and compare the reported values.
- If SEV says it couldn't match a figure to a measure, or couldn't confirm how it read the conditions, tell the user and offer to rephrase.

## A topic plus conditions

- Put the topic and the conditions in one question. Example: "Which companies describe supply disruption from tariffs on imported components, and grew revenue by more than 5% in their latest fiscal year versus the prior year?"
- To narrow across all companies or within industries, leave `tickers` out. `sic_codes` is fine.
- If the user already has a list of tickers, there is nothing to narrow. Look up those companies' figures instead (see dive-deeper).
- SEV leaves out companies it has already found to fail a condition. A company can still appear with figures that show it fails a condition, or with figures that couldn't be checked.
- Check each company's figures against every condition. Report only companies that meet all of them as matches; report the others as failing or unverified.

## Conditions without a topic

- Ask for companies that meet the conditions. Scope the question with `sic_codes`, with `tickers`, by naming an industry in the question, or not at all.
  - Example: "Which companies in SIC 2834 had positive operating cash flow and grew revenue by more than 15% in their latest fiscal year versus the prior year?"
- SEV returns the companies it verified, with the figures it checked.
- SEV checks the larger companies first, and says when it didn't check every company. In that case the list may be incomplete; tell the user.
- A question that asks for figures with no condition and no tickers returns no companies. Add a condition, or pass tickers.
- If SEV can't establish which companies belong to an industry named in words, it says so. Pass `sic_codes` instead.

## Reporting

- Give each figure with its period and source.
- Say which companies were verified against each condition and which weren't.
- A figure shows what was reported, not why. Don't infer causes from figures; read the company's own explanation (see dive-deeper).
- Each search uses one unit of the user's SEV allowance, even when it finds nothing.
- Run one search at a time. Don't repeat a failed or timed-out search without asking the user, because it may already have counted.
- If SEV rejects a filter, such as an SIC code it can't match, tell the user which one and ask before searching again without it or with a corrected value.
- If no search completed, say that no result is available. Don't list companies from memory in its place.
- Don't present results as a recommendation to buy, sell or hold a security.
