# SEV — Public Company Intelligence

**Discover companies. Compare financials. Verify the evidence.**

Ask a business question and discover the public companies whose SEC filings discuss it, what management disclosed, and how their financial performance changed. Compare results across peers and trace every finding back to its source.

You do not need a ticker to start. When you do not know which companies an event, risk or trend affects, SEV finds them from what they disclose in SEC filings, narrows the list with financial conditions, and gives Claude the passages and figures for a deeper look.

## How it works

1. **Find.** Ask about a topic, for example "which companies report exposure to X?". SEV searches the text of 10-K and 10-Q filings and returns the companies with the original passages, checked for relevance.
2. **Narrow.** Add conditions on reported figures to the same question, such as revenue growth versus the prior year or an operating margin above a level. SEV checks the conditions against each company's reported figures:
   - companies that fail a condition are left out;
   - companies whose figures could not be checked are marked as not verified.

   Conditions also work on their own, within an industry, within a list of tickers, or across all covered companies.
3. **Dive deeper.** For the companies that remain, get any of 133 named measures, breakdowns by segment, product and geography, and the full passage with its surrounding context.

## What you get

- **Financials you can audit.** 133 named measures computed from each company's own XBRL data: income statement, balance sheet and cash flow lines, margins, returns, liquidity, working-capital efficiency, cash-flow quality, coverage, capital returns, and industry measures for banks, insurers and utilities. Available by fiscal year, and many also by quarter and year to date, with prior-year comparisons.
- **A source for every number.** Each figure names its filing and period and, where available, links to the exact cell in the SEC document.
- **Breakdowns that reconcile.** Revenue and other figures by segment, product and geography, shown only when the parts agree with the company's reported total.
- **No guessed numbers.** When a figure cannot be confirmed on the financial statements, or the company reports none, SEV says so and gives the reason. It never fills a gap with an estimate.

## Skills in this plugin

Three skills follow the same path:

- `find-companies`: from a topic to the companies, with filing evidence.
- `narrow-with-financials`: financial conditions, with a topic or on their own.
- `dive-deeper`: figures for named companies, and the full passage to read before quoting it.

## Where it works and how you sign in

- **Claude chat and Cowork.** The plugin uses the SEV connector at `https://etsquare.ai/mcp`. Connect it from the plugin's page and sign in with your SEV account. If you already use the SEV connector, the plugin uses that same connection.
- **Claude Code.** The skills load with your Claude account. Signing in to SEV from Claude Code is not available yet. Until it is, use SEV from Claude chat or Cowork.

Your SEV account and its allowance are the same wherever you use SEV.

## What this plugin runs and sends

- **Nothing runs on your computer.** The plugin contains three skill files, an icon, and one connector entry pointing to SEV's hosted server at `https://etsquare.ai/mcp`. It fetches nothing else.
- **What Claude sends to SEV:** your research question and any filters (tickers, SIC codes, earliest filing date, number of companies), or the ID of a passage to read.
- **What SEV returns:** companies, passage text, reported figures, and links to SEC documents.
- **Sign-in** uses SEV's own sign-in page. The plugin contains no keys or passwords.
- **How SEV handles your question:** SEV processes your question and public filing passages with the service providers listed in its Privacy Policy. Ordinary account usage records do not store the raw question. Avoid putting confidential or sensitive information in questions. See [etsquare.ai/privacy](https://etsquare.ai/privacy).

## Allowance

- Each search uses one unit of your SEV allowance, including a search that finds nothing.
- Reading a full passage is free.
- Every SEV account starts with a free allowance, and Pro adds a monthly allowance. Current amounts and prices are on [etsquare.ai/terms](https://etsquare.ai/terms).

## Who it is for

Analysts, investors, consultants, journalists and developers building research agents who need sourced answers from primary filings.

## What it is not

Investment advice. Results are research leads, ranked by relevance to your question, not by investment merit. SEV links to the original source so you can read it yourself.

## Help and policies

- Documentation: [etsquare.ai/documentation](https://etsquare.ai/documentation)
- Support: [etsquare.ai/support](https://etsquare.ai/support)
- Privacy Policy: [etsquare.ai/privacy](https://etsquare.ai/privacy)
- Terms: [etsquare.ai/terms](https://etsquare.ai/terms)
- Security reports: through [etsquare.ai/support](https://etsquare.ai/support)

## License

MIT. See [LICENSE](LICENSE).
