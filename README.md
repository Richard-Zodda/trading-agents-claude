# TradingAgents for Claude Code

This plugin adds `/tradingagents` to Claude Code. Give it a ticker, and the
agents of [TradingAgents](https://github.com/TauricResearch/TradingAgents)
research the stock, argue for and against it, and give it a rating. It runs on
your Claude plan, so you don't need an API key.

> Research output, not financial advice. The agents can be wrong; check
> anything before you act on it.

## Agents

1. **Analysts** cover the market (technicals), sentiment, news and
   fundamentals. A value analyst also reads the company's SEC filings.
2. **Researchers** debate the stock, one as a bull and one as a bear. A fact
   checker checks their claims, and a research manager weighs them.
3. **The trader** turns the research plan into a trade proposal.
4. **The risk team** debates that proposal from an aggressive, a conservative
   and a neutral side.
5. **The portfolio manager** gives the final rating: Buy, Overweight, Hold,
   Underweight or Sell.

## Requirements

- Claude Code, signed in (run `claude` once)
- [uv](https://docs.astral.sh/uv/getting-started/installation/), which fetches
  Python 3.13 and the engine's dependencies (~250 MB) on the first run
- macOS or Linux. Windows is untested.

## Installation

```
/plugin marketplace add Richard-Zodda/trading-agents-claude
/plugin install tradingagents@tradingagents
```

## Usage

```
/tradingagents NVDA
/tradingagents AAPL 2026-09-30
/tradingagents MSFT market,news
/tradingagents TSLA 2 rounds
```

- The ticker can be any Yahoo Finance symbol, such as `NVDA`, `0700.HK` or
  `BTC-USD`.
- The date is written as `YYYY-MM-DD` and can't be in the future. Without one,
  the analysis is for today.
- You can pick from the analysts `market`, `social` (sentiment), `news` and
  `fundamentals`. By default all four run. The value analyst always does.
- `2 rounds` lets the researchers and the risk team debate for two rounds each.
  The default is one.

A run takes about 10 to 20 minutes. Claude then sums up the final rating and
each team's view. The full report is in
`~/.tradingagents/logs/reports/<TICKER>_<timestamp>/`, as `complete_report.md`
and `complete_report.html`, plus one file per agent.

Each run makes a few dozen model calls, which count toward your Claude plan's
usage limits, so a few runs back to back can use up a session's allowance. To
use less, pick fewer analysts or a lighter model for the managers
(`TRADINGAGENTS_DEEP_THINK_LLM=claude-sonnet-5`).

## Settings

Set these environment variables in your shell profile, or in the `env` block of
Claude Code's `settings.json`.

| Variable | Default | What it does |
|---|---|---|
| `TRADINGAGENTS_QUICK_THINK_LLM` | `claude-sonnet-5` | Model for the analysts and debaters |
| `TRADINGAGENTS_DEEP_THINK_LLM` | `claude-opus-5-5` | Model for the managers |
| `TRADINGAGENTS_MAX_DEBATE_ROUNDS` | `1` | Bull/bear debate rounds |
| `TRADINGAGENTS_MAX_RISK_ROUNDS` | `1` | Risk team debate rounds |
| `TRADINGAGENTS_OUTPUT_LANGUAGE` | `English` | Language of the reports |
| `FRED_API_KEY` | unset | Optional. Adds US macro data ([free key](https://fred.stlouisfed.org/docs/api/api_key.html)) |
| `SEC_EDGAR_USER_AGENT` | built in | Optional. Your name and email, which SEC asks callers to send |
| `TRADINGAGENTS_SOURCE` | bundled `engine/` | Run a different copy of the engine |

The plugin ignores `ANTHROPIC_API_KEY` if you have it set, so runs stay on your
plan.

## Troubleshooting

- **`uvx not found`**: install uv, then restart Claude Code.
- **Auth errors**: run `claude` once and sign in.
- **`You've hit your session limit`**: the run stops at once. Run it again
  after the reset time in the message.
- **A run stopped part way**: the same command starts it over. If you want to be
  able to resume from the last finished step, set
  `TRADINGAGENTS_CHECKPOINT_ENABLED=true` before you start a run.

## Engine

`engine/` is a modified copy of TradingAgents v0.7.0 by Tauric Research. The
changes are the `claude_code` provider, which sends every model call through
`claude -p`, the fact checker, the value analyst and headless CLI flags.
`bin/tradingagents-claude` runs it.

## Support

If this plugin is useful to you, you can support its development on
[Ko-fi](https://ko-fi.com/roisters). Donations are optional and don't buy
features, support priority or investment advice.

## License

Apache-2.0 (see `LICENSE`). `engine/` is also Apache-2.0 (see
`engine/LICENSE`), with the changes listed above.
