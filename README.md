# India stock research: a Claude plugin

A Claude plugin by Sprint AI Lab that helps you research companies listed on India's NSE and BSE from primary
public sources: quarterly results, annual reports, shareholding patterns, exchange announcements and credit
ratings. It writes balanced, sourced research notes with a risks and red flags section.

**Information and education only.** It never gives buy, sell or hold calls, price targets or personalised advice,
and it never places trades.

## Install (Claude Code)

```
claude plugin marketplace add nezuko-afk/india-stock-research-plugin
claude plugin install india-stock-research@sprint-ai-lab
```

Then ask, for example:

- "Research Tata Motors: latest results, debt and shareholding."
- "Compare HDFC Bank and ICICI Bank on asset quality over the last 8 quarters."
- "Explain what a promoter pledge is, with an example from a recent filing."

## What's inside

- `plugins/india-stock-research/skills/indian-stock-research/`
  - `SKILL.md`: the research method and note format
  - `reference/sources.md`: primary sources for Indian listed companies
  - `reference/metrics.md`: metrics, formulas and red flags
  - `reference/compliance.md`: how the skill stays on the information side of SEBI rules

## About

Made by Sprint AI Lab, which also builds Stock Intelligence, a research web app for Indian investors.

## Disclaimer

This plugin provides information and education only. It is not investment advice or a recommendation to buy,
sell or hold any security. Check the original filings and consider consulting a SEBI-registered investment adviser
before making investment decisions.

## Privacy

The plugin collects, stores and sends no data. See [PRIVACY.md](PRIVACY.md).

## Licence

MIT. See [LICENSE](LICENSE).
