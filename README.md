# hw-assignment

## Assignment — Polymarket BTC 15-Minute Market Reaction-Time Study

You are building a small research trading bot for **Polymarket**.  
The goal is to measure **how quickly Polymarket updates tradable prices** in response to BTC price moves.

Your task is to monitor **one BTC 15-minute market** on Polymarket and compare its **price-to-beat** against a fast external BTC price feed.

---

## Data Sources

### Polymarket
- Use the **Gamma API** to discover events and select a BTC 15-minute market.
- Subscribe to the Polymarket **order book WebSocket**.

### Reference Price
- Use a real-time BTC feed from **Binance or Hyperliquid** (WebSocket).

---

## What to Monitor

### Polymarket
Track:
- Orderbook updates (best bid and best ask)
- Event id and price to beat for each market

Check past markets https://polymarket.com/event/btc-updown-15m-1770204600 

### Reference Venue
- BTC mid price with millisecond timestamps.

---

## Logging Requirements

Whenever Polymarket (PM) **best bid or best ask prices change**, emit a log entry that includes:
- The updated Polymarket **price to beat**
- BTC reference prices at:
  - `t0` (current)
  - `t-500ms`
  - `t-1000ms`

Logs must:
- Be structured (JSON)
- Clean, compact and easy to read for future analysis

**Hint:** maintain a rolling in-memory buffer of reference prices.

---

## Analysis

Using the collected logs:
- Estimate Polymarket’s **reaction time** to BTC price moves, i.e how fast PM reacts to BTC price changes
- For most accurate information it's recommended to run on a VM in the US

---

## Deliverables

1. Source code
2. Sample logs
3. Short written analysis

This assignment is about **tradable latency**, not mid-price tracking or model complexity.
