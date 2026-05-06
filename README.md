# FlyWise Skills

A collection of AI agent skills for the [FlyWise](https://flywise.win) flight price comparison platform, built for Chinese students traveling between China and major study-abroad destinations (US/UK/AU/CA/EU/SEA).

These skills let AI agents (OpenClaw, Cursor, Claude Code, etc.) call FlyWise's pay-per-call APIs via Alipay AI Pay (A2M HTTP 402 protocol) — every call automatically triggers a small payment in the user's Alipay app, no API keys, no signups.

## Skills

| Skill | Description | Price | ClawHub |
|-------|-------------|-------|---------|
| `flight-price-monitor` | Real-time flight prices, top-N flight details, 30-day price history, AI buy-now/wait recommendation | ¥0.03 / call | [flywise-flights](https://clawhub.ai/skills/heyuqiu2023/flywise-flights) |

## Use cases

- Chinese students traveling between China and the US/UK/AU/CA/EU/SEA
- Domestic China flights
- "Cheap flight to NYC next week", "PEK→LHR around 5/15", "should I buy now or wait"

## How it works (A2M / HTTP 402 flow)

```
Agent → GET https://flywise.win/api/ai-pay/flights?from=PEK&to=SHA&date=2026-06-01
      ← HTTP 402 + Payment-Needed header
Agent → triggers Alipay App payment confirmation (¥0.03)
      ← Payment-Proof
Agent → GET (same URL) + Payment-Proof header
      ← HTTP 200 + flight data JSON + Payment-Validation header
```

User confirms each ¥0.03 charge in their Alipay App. There's no monthly subscription, no key management, no payment gateway integration on the agent side.

## Install (OpenClaw)

```bash
# Pre-requisite: Alipay payment skills installed
npx -y @alipay/agent-payment@latest install

# Then install this skill from ClawHub
clawhub install flywise-flights
```

## Pricing & free tier

- ¥0.03 / successful flight search (about $0.004 USD).
- Pay-per-call only — fee charged when the agent actually fetches flight data.
- 0% transaction fee (Alipay AI Pay launch promotion for individual developers, valid until 2026-12-31).
- Web users: visit https://flywise.win/flights/search for the free browser version.

## Endpoint reference

```
GET https://flywise.win/api/ai-pay/flights
  ?from=<IATA-3>      e.g. PEK, PVG, JFK, LHR
  &to=<IATA-3>        e.g. LAX, SYD, SHA
  &date=<YYYY-MM-DD>  e.g. 2026-06-01
  &cabin=<class>      economy / premium-economy / business / first  (optional, default: economy)
  &max_results=<n>    1-10  (optional, default: 3)

  Header: Payment-Proof: <base64url>  (required for 200 response)
```

## License

Apache 2.0 — see [LICENSE](LICENSE).

## Author

Built by [@heyuqiu2023](https://github.com/heyuqiu2023) — independent developer, Chinese student-focused travel tools.

## Related

- [FlyWise main app](https://flywise.win) — the consumer-facing flight comparison site
- [alipay/payment-skills](https://github.com/alipay/payment-skills) — Alipay's official AI payment skills
- [ClawHub](https://clawhub.ai) — OpenClaw skill registry
