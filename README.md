# Real Estate Market Intelligence Agent

An automated competitive intelligence system for real estate professionals. It monitors listing platforms on a daily schedule, detects meaningful market events, and delivers structured alerts, so agencies spend time on decisions, not on manual market watching.

## What it does

The agent runs on a scheduled trigger and autonomously:

- Scrapes active property listings across target cities from major French real estate platforms
- Classifies each listing by property type using an AI-powered categorization step
- Detects critical market signals: price reductions, relisted properties, and simultaneous duplicate listings
- Filters out noise (irrelevant geographies, low-signal commercial listings, excluded addresses)
- Logs all events to a structured dataset with timestamps and computed metrics
- Verifies pipeline integrity after each run and sends an alert if something went wrong

## Stack

- **Orchestration:** n8n
- **Scraping:** Apify (cloud-based, anti-block)
- **AI classification:** Claude API (Anthropic)
- **Data layer:** Google Sheets
- **Monitoring:** Telegram

## Signal types tracked

| Event | Description |
|---|---|
| Price reduction | Listing price dropped since last observation |
| Relisting | Property reappears after being archived |
| Simultaneous duplicates | Same property listed by multiple agencies at once |

## Architecture

The pipeline separates scraping, classification, deduplication, and alerting into distinct stages. Each stage can fail independently without corrupting the dataset. A secondary workflow runs after the main one to confirm successful execution.

## Target users

Real estate agencies and property hunters who need an edge on their local market without paying for enterprise-grade SaaS tools.
