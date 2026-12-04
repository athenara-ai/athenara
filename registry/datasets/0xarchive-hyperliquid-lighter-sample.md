---
id: 0xarchive-hyperliquid-lighter-sample
name: 0xArchive Hyperliquid and Lighter Market Data Sample
summary: One free week of Hyperliquid and Lighter perpetuals data (9 to 15 November 2026) with every trade, funding, open interest, liquidations, top-10 books and an hour of order-level books.
authors: [0xArchive]
origin: external
website: https://huggingface.co/datasets/0xArchive/hyperliquid-lighter-market-data-sample
license: proprietary
access: open
source: Hyperliquid and Lighter perpetual futures exchanges, collected by 0xArchive
coverage:
  assets: BTC, ETH and HYPE perpetuals on Hyperliquid; BTC and ETH perpetuals on Lighter
  start: 2026-11-09
  end: 2026-11-15
  frequency: event-based trades, liquidations and order changes; 1-minute candles; 10-second top-10 books
formats: [parquet]
size: 32.2M rows, 1.4 GB, one Parquet file per market per day
tags: [order-book, order-flow, market-microstructure, perpetual-futures, high-frequency, tick-data]
markets: [crypto]
added: 2026-12-04
prerequisites:
  trading: moderate
  ai: none
  programming: moderate
  setup: basic
---

A one-week Parquet release from 0xArchive covering Monday 9 to Sunday 15 November 2026 (UTC):
BTC, ETH and HYPE perpetuals on Hyperliquid and BTC and ETH perpetuals on Lighter. Each market has
every trade (15.9M Hyperliquid and 11.3M Lighter rows, with wallet addresses, fees and builder
fields on the Hyperliquid side), 1-minute candles, funding, open interest, liquidations and top-10
order books every 10 seconds. Two short order-level extracts cover 14:00 to 15:00 UTC on 10
November: the full Hyperliquid BTC book with wallet addresses at both hours plus all 4,302,699
order changes between them, and Lighter BTC individual-order snapshots about every four minutes.
Applying the Hyperliquid changes in `block_number`, `seq` order to the 14:00 book reproduces the
15:00 book exactly, which makes the extract a self-checking test case for book reconstruction code.

It loads directly from the Hugging Face Hub with `datasets.load_dataset` or `pandas.read_parquet`
on an `hf://` path, with no account or key. The card documents completeness checks against each
venue's own published figures: Hyperliquid trades match the venue's 5-minute trade counts
(7,957,737 trades checked) and Lighter trade volume matches the venue's hourly volume. Known
quiet periods are listed per file, including two Hyperliquid pauses of about four minutes (12 and
14 November) with no rows, and a 78-second gap in Hyperliquid BTC book snapshots on 13 November.

Limits are worth stating plainly. This is seven days on five markets, so it suits pipeline
building, feature engineering and model prototyping rather than regime-spanning backtests, and
the order-level data is a single hour on one symbol. Funding and open interest are sampled about
every minute on Hyperliquid and hourly on Lighter. The files are under the 0xArchive Data License,
which allows research, trading, backtesting and model training but not republishing the raw files
or offering them as a feed. Longer history for every market on both venues is available through
the 0xArchive API, WebSocket replay and the paid Data Catalog; the free API plan reaches the most
recent 30 days.
