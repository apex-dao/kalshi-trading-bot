# Kalshi AI Trading Bot — Technical Reference

**Runtime:** Node.js 22.5+ (native SQLite). **TS:** 5.6 strict. **LLM:** OpenRouter. **Exchange:** Kalshi REST + WS.

## Pipeline

```
ingest → agents (parallel) → debate → ensemble consensus
  → Kelly sizing → limits → paper | live execute → track → evaluate
```

## Agent weights (default ensemble)

| Agent | Weight |
|-------|--------|
| Forecaster | 0.30 |
| News analyst | 0.20 |
| Bull researcher | 0.20 |
| Bear researcher | 0.15 |
| Risk manager | 0.15 |

Consensus: ≥3 models, disagreement penalty, min confidence 0.45.

## CLI

```
run [--live] [--daily-limit n] [--iterations n]
dashboard | status | scores | history [--limit n]
safe-compounder [--live]
health
```

## Config (`env.template`)

```
KALSHI_API_KEY
KALSHI_PRIVATE_KEY_PATH
OPENROUTER_API_KEY
LIVE_TRADING_ENABLED=false
DAILY_AI_COST_LIMIT=10
```

## Layout

```
src/agents/       ensemble + debate
src/clients/      KalshiClient, KalshiWS, ModelRouter
src/jobs/         ingest, decide, trade, track, evaluate
src/strategies/   safe-compounder, MM, quick-flip, portfolio
src/paper/        tracker + dashboard
src/beastModeBot.ts
trading.db        SQLite audit
```

## Strategies (optional)

Safe Compounder (NO-side), Market Making, Quick-Flip, category scorer.

## Tests

`npm test` | `npm run typecheck` | `npm run lint` (Vitest on ensemble, Kelly, DB, JSON repair).

## Risk parameters (`settings.ts`)

Max ~3% per position, ~10% daily loss, max open positions, stop-loss + max hold time.

## Failover

`ModelRouter` demotes unhealthy models; `ensemble.enabled=false` → `primaryModel` + `fallbackModel`.
