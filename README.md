# Basis Board

Snapshot data refreshed 24 Nov 2026. This README was clarified on 1 Dec 2026; that edit did not refresh the underlying snapshot.

415 registered, 131 minted, 368 pool records scanned, 82 verified and priced on-chain, 33 priced tokens, 13 usable official NAV feeds, 118 without anchor. Snapshot TVL metadata $21,059,570; average absolute basis 0.2259%. Reference block 61649443 at 2026-11-24 11:37:44 UTC. Each token uses its slice block. Registry and discovery refreshed at about 11:36 UTC.

Snapshot https://dannytungadi5.github.io/basis-board/
Live https://dannytungadi5.github.io/basis-board/live.html

Snapshot pool prices use recorded single-endpoint eth_call; NAV/registry checks compare two endpoints. Live companion requires two byte-identical responses; third endpoint only replaces a primary transport failure. No trades or execution promises. Liquidity is discovery metadata, not a fresh executable quote.

QA 18/18 PASS (run with engine/qa.py on 24 Nov 2026 before the snapshot; the engine and evidence archive are in evidence/basis-board-engine-evidence.zip; evidence/basis-board-engine-evidence-v2.zip is the same archive with the dashboard embed and board_latest.json updated to match the current index.html, QA 18/18 re-run on it). The QA universe check compares against the newly fetched nonzero-supply registry set (131 tokens) instead of a hard-coded count. The dashboard data matches the board file exactly.

## What it is

Basis Board is a read-only board of every tokenized stock (B20) on Base. For each token it compares the on-chain pool price with the official Chainlink NAV (the "basis"), simulates sell depth through on-chain quoters, and labels what it could not compute. Built for the Base Stocks Maxxing builder quest, Programmable Stock Markets track. No wallet, no keys, no trades.

## How to check one price yourself

1. Open the snapshot, click a token row, and note its pool address and pinned block.
2. Call the pool (slot0 or getReserves) with eth_call on Base mainnet at that block, using any public RPC.
3. Convert to USD with the quote token price and compare with the Mid USD column.
4. For NAV-anchored tokens, read the Chainlink feed named in the row at the same block and compare with the NAV column.

Tokens without a NAV feed or without a pool of at least $5k liquidity are labeled, not guessed.

## Files

- index.html: verified snapshot board (data embedded, 131 tokens).
- live.html: live companion. Prices and NAV are re-read in the browser by eth_call; each value must match byte for byte across two public RPCs or it is hidden.
- Canonical evidence archive: evidence/basis-board-engine-evidence-v2.zip. It contains the dashboard embed and board_latest.json updated to match index.html, with QA 18/18 re-run. evidence/basis-board-engine-evidence.zip is the earlier archive.

## Sources

Base tokenized-stocks registry (coinbase tokenized-stocks API, hash-pinned), Coinbase list of official NAV feeds, DexScreener pool discovery, Base mainnet public RPCs.

## Limits

- Depth is a simulation, never an execution quote. V4 depth is a single-interval estimate.
- Liquidity, TVL and pool weights are DexScreener metadata from 24 Nov 2026. Only prices and NAV are re-read live.
- 98 of 131 minted tokens are not priced: 64 have no pool, 17 have only pools under $5k, and 17 have a pool above $5k whose on-chain reserves read empty.
- Snapshot pool prices use one recorded endpoint. NAV and registry checks compare two endpoints.
- Informational only. Not financial advice, and not an offer or solicitation to buy or sell any security or tokenized asset.

License: MIT.
