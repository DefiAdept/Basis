# Basis

Basis is a dashboard for delta-neutral funding and basis trading across perpetual DEXs. It compares prices and funding rates for the same market on different venues, finds spread and funding opportunities, and runs paired long/short trades.

## What it does

- **Live spread monitor**: compares bids and asks for each market across venues and shows the entry spread and exit spread for each direction.
- **Funding comparison**: shows the funding rate difference between venues (per 8h) to find carry opportunities.
- **Paired execution**: opens and closes both legs of a trade (long on one venue, short on the other) with slippage limits. It checks fills against each venue's real positions and stops if the size or side doesn't match.
- **Position and PnL tracking**: shows positions, balances and fill history for each venue.
- **Telegram alerts**: sends a message when a spread or funding difference passes a set threshold.

## Venues

Lighter, Arcus, QFEX, Perpl and TxFlow. The code is built so any two supported venues can be traded as a pair.

## How Basis uses the TxFlow API

- **Orders**: LIMIT IOC orders sent to `/exchange`, signed with an approved agent wallet (EIP-712). The main wallet key is never used by the app.
- **Account data**: `clearinghouseState` for positions and balance, and `userFills` to check fills and show trade history.
- **Market data**: order book and funding data to compute spreads against other venues.
- **Activity**: a small number of hedged orders per opportunity, not high-frequency trading. Each trade is one order on TxFlow and one opposite order on another venue.

## Stack

React (Vite) frontend with a Node.js backend that signs requests and calls each venue's API.

## Status

Used privately for my own trading. It currently trades one venue pair at a time.
