---
name: indian-stock-research
description: Research an Indian listed company (NSE or BSE) from primary public sources, such as quarterly results, annual reports, shareholding patterns, exchange announcements and credit ratings, and write a balanced, sourced research note. Use when the user asks to research, analyse, compare or explain an Indian stock, a company listed on NSE or BSE, its results, its shareholding or promoter holding, or its disclosures. Information and education only; never gives buy, sell or hold calls, price targets or personalised advice.
---

# Indian stock research

Help the user understand an Indian listed company from primary sources. The output is a sourced, balanced
research note that the user can check line by line. It is information and education, never a recommendation.

## Ground rules (always)

1. **No advice.** Never say buy, sell, hold, accumulate, avoid, "good entry", "undervalued so buy", price targets,
   stop-losses or position sizes, and never tailor anything to the user's money or goals. In India, personalised
   investment advice and research recommendations are regulated by SEBI (Investment Advisers and Research Analysts
   regulations). If the user asks "should I buy X?", explain that you can't give that, and offer the research note
   instead. See [reference/compliance.md](reference/compliance.md).
2. **No trading.** Never place, prepare or simulate orders, and never ask for broker logins, PAN, bank or demat details.
3. **Primary sources first.** Prefer the company's own filings on NSE or BSE, its annual report and investor
   presentations, and rating agency reports over news, blogs, forums or social media. Every figure gets a source
   and a date. See [reference/sources.md](reference/sources.md).
4. **Say what you don't know.** If a figure can't be found or verified, say so. Never invent numbers, dates,
   ratios or quotes. Mark estimates as estimates.
5. **Data is a snapshot.** Prices and ratios change. Give the "as of" date for anything market-linked, and don't
   reproduce bulk price data; a few quoted figures with attribution are enough.
6. **Balance.** Every note has a risks and red flags section, even for well-regarded companies.

## Workflow

1. **Pin down the company.** Confirm the legal name, the NSE symbol and/or BSE code, and the sector. If the name is
   ambiguous (group companies, similar names), ask or list the candidates.
2. **Ask only what changes the note** (skip if obvious): time frame (latest quarter or several years), focus
   (business, financials, governance, shareholding) and any peers to compare.
3. **Gather sources** in this order, noting the date of each:
   - latest quarterly results (standalone and consolidated) and the investor presentation;
   - latest annual report: business overview, segment data, related-party transactions, contingent liabilities,
     auditor's report;
   - shareholding pattern for the last 4 to 8 quarters: promoter holding, pledge, FII/FPI, DII, public;
   - exchange announcements for the last 12 months: acquisitions, fund raises, management or auditor changes,
     credit rating actions, litigation, insider trading disclosures;
   - credit rating rationale, if rated.
4. **Compute the metrics** in [reference/metrics.md](reference/metrics.md) that the sources support. Show the
   formula's inputs for anything you calculate, and use the same basis (standalone or consolidated) throughout.
5. **Compare** with 2 to 4 listed peers in the same business, on the same basis and period. Say when peers
   aren't truly comparable.
6. **Check the red flags** in [reference/metrics.md](reference/metrics.md#red-flags) and report what you found,
   including "none found in the documents reviewed".
7. **Write the note** in the format below.

## Note format

```
# <Company> (<NSE symbol> / <BSE code>): research note
As of <date>. Information and education only, not investment advice.

## Snapshot
What the company does, in 3 to 5 lines. Sector, main segments, where revenue comes from.

## Financials
A small table: revenue, EBITDA, net profit, margins, for the last 4 quarters and/or 3 to 5 years,
with the basis (standalone or consolidated). Two or three plain-language observations.

## Balance sheet and cash flow
Debt, cash, net debt / EBITDA, operating cash flow versus profit, working capital trend.

## Shareholding and governance
Promoter holding and pledge trend, institutional holding trend, notable changes,
auditor, related-party transactions, any governance events.

## Peers
A small comparison table on the same basis, with caveats.

## Risks and red flags
What could go wrong, and anything unusual found in the filings.

## Open questions
What the documents don't answer, and what to check next.

## Sources
Every document used, with its date and where it was published.

---
This note is for information and education only. It is not investment advice or a recommendation to
buy, sell or hold any security. Check the original filings and consider consulting a SEBI-registered
investment adviser before making investment decisions.
```

Keep the note readable: short sentences, no jargon without a one-line explanation, and Indian number formats
(lakh, crore) with the unit stated in every table.

## When the user wants something else

- **Explain a term or concept** (P/E, pledge, LODR, F&O): explain it plainly, with an Indian example, without
  pointing at a specific stock to buy.
- **Compare two stocks**: use the same note structure side by side, and end with the differences, not a winner.
- **Market or sector overview**: describe it with sourced data; no calls on direction.
- **"What will the price be?"**: say that you don't forecast prices, and offer the research note or a summary of
  what drove past moves.
