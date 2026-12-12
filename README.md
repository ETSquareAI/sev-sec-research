# SEV — Company Intelligence

**Research backed by SEC filings**

Discover which companies discuss events, risks and emerging trends, compare financial performance, analyze business segments and explore what management actually disclosed. Trace findings back to original SEC filings.

Start with a business question. No ticker required.

When you do not know which companies an event, risk or trend touches, SEV finds them from what they disclose in SEC filings, narrows the list with financial conditions, and gives Claude the passages and figures for a deeper look.

## How it works

1. **Find.** Ask about a topic, for example "which companies report exposure to X?". SEV searches the text of 10-K and 10-Q filings and returns the companies with the original passages, checked for relevance.
2. **Narrow.** Add conditions on reported figures to the same question, such as revenue growth versus the prior year or an operating margin above a level. SEV checks the conditions against each company's reported figures:
   - companies already found to fail a condition are left out;
   - each remaining company's figures show whether it meets each condition, or that it could not be checked.

   Conditions also work on their own, within an industry, within a list of tickers, or across all covered companies.
3. **Dive deeper.** For the companies that remain, get any of 133 named measures, breakdowns by segment, product and geography, and the full passage with its surrounding context.

## What you get

- **Financials you can audit.** 133 named measures computed from each company's own XBRL data: income statement, balance sheet and cash flow lines, margins, returns, liquidity, working-capital efficiency, cash-flow quality, coverage, capital returns, and industry measures for banks, insurers and utilities. Available by fiscal year, and many also by quarter and year to date, with prior-year comparisons.
- **A source for every number.** Each figure names its filing and period and, where available, links to the exact cell in the SEC document.
- **Breakdowns with citations.** Revenue and other figures by segment, product and geography. Each part cites its place in the filing and is marked when SEV hasn't reconciled it with the company's reported total.
- **No guessed numbers.** When a figure cannot be confirmed on the financial statements, or the company reports none, SEV says so and gives the reason. It never fills a gap with an estimate.

## Skills in this plugin

Three skills follow the same path:

- `find-companies`: from a topic to the companies, with filing evidence.
- `narrow-with-financials`: financial conditions, with a topic or on their own.
- `dive-deeper`: figures for named companies, and the full passage to read before quoting it.

## Example prompts

Each was run against SEV's live service. Each search uses one unit of your allowance.

1. **Find companies from a topic.** "Which companies describe disruption to shipping through the Red Sea or the Strait of Hormuz?"
2. **Find and narrow with financial conditions.** "Which restaurant companies reported declining guest traffic while growing revenue and expanding operating margins in their latest fiscal year?"
3. **Financial conditions on their own.** "Which companies in SIC 2834 had positive operating cash flow and grew revenue by more than 15% in their latest fiscal year versus the prior year?"
4. **Dive deeper into one company.** "Break down Walmart's revenue by geography for the fiscal year ended 2026-01-31, and show where each figure comes from." (with the ticker WMT)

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
