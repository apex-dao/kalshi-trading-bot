# Kalshi AI Trading Bot

Multi-agent LLM pipeline for [Kalshi](https://kalshi.com/) prediction markets. Ingests market data, runs parallel agent analysis and debate, applies weighted consensus with Kelly sizing, and executes in paper or live mode. All decisions persist to SQLite (`trading.db`).

[![Node.js](https://img.shields.io/badge/Node.js-≥22.5-339933?logo=node.js&logoColor=white)](https://nodejs.org/)
[![Kalshi](https://img.shields.io/badge/Exchange-Kalshi-0052FF)](https://kalshi.com/)
[![OpenRouter](https://img.shields.io/badge/LLM-OpenRouter-8B5CF6)](https://openrouter.ai/)

## Overview

Pipeline stages:

1. **Ingest** — Kalshi markets, news, context
2. **Analyze** — five agents in parallel, then debate round
3. **Consensus** — weighted ensemble with disagreement penalty
4. **Size** — Kelly criterion under hard risk limits
5. **Execute** — paper or live (Kalshi REST + WebSocket)
6. **Track / evaluate** — SQLite audit, CLI dashboard, agent scorecards

With `ensemble.enabled=false`, falls back to `primaryModel` + `fallbackModel` via `ModelRouter`.

## Agent ensemble

| Agent | Weight | Role |
|-------|--------|------|
| Forecaster | 30% | Base probability |
| News Analyst | 20% | Headline / event impact |
| Bull Researcher | 20% | Upside case |
| Bear Researcher | 15% | Downside case |
| Risk Manager | 15% | Sizing veto |

Consensus defaults: minimum 3 models, disagreement penalty, `min confidence 0.45`.

## Requirements

- Node.js 22.5+ (native SQLite)
- [Kalshi API credentials](https://kalshi.com/)
- [OpenRouter API key](https://openrouter.ai/)

## Install

```bash
git clone https://github.com/apex-dao/kalshi-trading-bot.git
cd kalshi-trading-bot
npm install
cp env.template .env
```

```env
KALSHI_API_KEY=your_key
KALSHI_PRIVATE_KEY_PATH=./kalshi.pem
OPENROUTER_API_KEY=sk-or-...
LIVE_TRADING_ENABLED=false
DAILY_AI_COST_LIMIT=10
LOG_LEVEL=info
```

## Run

```bash
npm run bot
npm run dev
```

### CLI

```bash
kalshi-bot run [--live] [--daily-limit n] [--iterations n]
kalshi-bot dashboard
kalshi-bot status
kalshi-bot scores
kalshi-bot history [--limit n]
kalshi-bot safe-compounder [--live]
kalshi-bot health
```

## Pipeline

```mermaid
flowchart LR
    Ingest[Market Ingest] --> Agents[5-Agent Parallel Analysis]
    Agents --> Debate[Debate Round]
    Debate --> Consensus[Weighted Consensus]
    Consensus --> Kelly[Kelly Sizing]
    Kelly --> Limits[Risk Limits]
    Limits --> Execute[Paper / Live]
    Execute --> Track[SQLite Audit]
    Track --> Eval[Agent Evaluation]
```

## Risk limits

Defaults in `src/config/settings.ts`:

| Limit | Default |
|-------|---------|
| Max per position | ~3% of bankroll |
| Max daily loss | ~10% |
| Max open positions | Configurable |
| Stop-loss / max hold | Per-strategy |

## Optional strategies

| Strategy | Description |
|----------|-------------|
| Safe Compounder | NO-side focused compounding |
| Market Making | Two-sided quoting |
| Quick-Flip | Short-hold directional |
| Category Scorer | Sector-weighted selection |

Run: `kalshi-bot safe-compounder [--live]`

## Source layout

```
src/
├── cli.ts
├── beastModeBot.ts     # Orchestrator
├── agents/
├── clients/
│   ├── KalshiClient.ts
│   ├── KalshiWS.ts
│   └── ModelRouter.ts
├── jobs/               # ingest, decide, trade, track, evaluate
├── strategies/
├── paper/
└── utils/database.ts
trading.db              # Created at runtime
```

## Development

```bash
npm test
npm run typecheck
npm run lint
npm run build
```

## Failover

- `ModelRouter` demotes unhealthy LLM providers
- `ensemble.enabled=false` → single primary + fallback
- Decisions replayable from `trading.db`

## Operational notes

- LLM outputs are probabilistic; paper mode is the default path.
- Set `DAILY_AI_COST_LIMIT` before enabling live trading.
- Authors not liable for trading or API costs.

## License

See repository license file.
