---
name: dive-deeper
description: Gives a closer look at specific companies with SEV. discover_sec_companies returns reported financial figures for named tickers, and get_sec_passage returns the full original text of a filing passage with its surrounding context. Figures cover income statement, balance sheet and cash flow items, margins, returns, liquidity, per-share amounts, and bank, insurer and utility measures. They can be compared with a prior period or across peers, or broken down by segment, product or geography. Applies when someone asks for those figures, or wants to read or quote the original wording of a passage SEV returned.
---

# Dive deeper into specific companies

Use this for the companies that remain after finding and narrowing, or for companies the user names.

## Reported figures for named companies

- Pass the companies in `tickers`. Ask for the measures and period the user wants, exactly as they gave them. Examples: "fiscal year ended 2025-09-30", "quarter ended 2026-06-30 compared with the same quarter a year earlier", "year to date".
- Ask for several measures and companies in one search, rather than one search per figure.
- Each search uses one unit of the user's SEV allowance.
- For a breakdown, say which kind: by reportable segment, by product or service, or by geography.

When you report the figures:

- Give each figure with its own period and filing. Figures in one answer can come from different periods; don't relabel them.
- Link each figure's source. Use the link to the exact place in the SEC document when SEV gives one; otherwise link the filing.
- When SEV doesn't show a figure, give the reason it states, such as "Not confirmed on the financial statements" or "None reported in this filing". Don't replace the figure with an estimate.
- If you calculate something yourself from figures SEV returned, label it as your calculation and show the inputs.
- Each breakdown row cites its place in the filing. SEV marks rows as unchecked when it hasn't reconciled them with the company's reported total; report those as reported figures that SEV hasn't reconciled. If SEV withholds a breakdown, say so; don't assemble the parts yourself.
- Figures show what was reported, not why it changed. For reasons, read the company's own explanation in its filing.

## Full passages

`get_sec_passage` returns the full original passage and the nearby text from the same section of the filing. It needs a `passage_id` taken from a search result. It runs no new search and uses no allowance.

- Read the passage before you quote it, give an amount or date from it, or describe what management explained. Previews can cut qualifications.
- Note whether the passage describes something that happened or a risk that might happen, and keep that distinction.
- The context can leave out tables or other sections that the passage refers to. Don't fill those gaps; say what the passage doesn't show.
- Quote exactly. Attribute the company, the form (10-K or 10-Q), the filing date or period, and the source link.
- Take `passage_id` values only from search results; don't construct them.

## Limits

- Run one search at a time. Don't repeat a failed or timed-out search without asking the user, because it may already have counted.
- If no search completed, say that no figures are available. Don't supply figures from memory in their place.
- If SEV's tools aren't available, they may still be starting. If they stay unavailable, tell the user to connect SEV. It is listed under Connectors on this plugin's page.
- Don't present figures or passages as a recommendation to buy, sell or hold a security.
