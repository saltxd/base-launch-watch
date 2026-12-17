# Base launch watch

> **On-chain facts only.** The launch wallet is the address that sent the launch transaction. It can be a bot or a launch service acting for someone else.
> "Sent out" means the tokens left that wallet. It is not proof of a sale.
> This is not a honeypot or liquidity check. Nothing here calls any token safe, and a token missing from this list is not safe because of that.

New Clanker v4 launches on Base from the last 24 hours whose launch wallet sent out 90% or more of the tokens it received in the launch transaction within one hour (1,800 blocks) of launch. Newest first.

Generated 2026-12-17 15:02 UTC at block 71646991.

| Token | Token address | Launch time (UTC) | Launch wallet | Tokens received | Minutes until 90% was gone | Basescan |
| --- | --- | --- | --- | ---: | ---: | --- |
| ABR | `0x8a9933e25036f0d709dc01968f039a11d179f564` | 2026-12-17 14:47 | `0xa47821a2112f91e95fcc233e8a178ea81c298ce5` | 11,449,843,454.74 | 2.8 | [token](https://basescan.org/token/0x8a9933e25036f0d709dc01968f039a11d179f564), [launch tx](https://basescan.org/tx/0xabe45cf6cff89e224ec7049bae30935dff104fdb40b09912d01f7a21db66c40b) |
| USQR | `0xd8459d92cdb2dfa59d2e9d43b82b72d7a8bbdafd` | 2026-12-17 14:40 | `0xcdb0ef598ea41c0c3050def448675c99eaf87bbc` | 14,915,927,862.38 | 15.4 | [token](https://basescan.org/token/0xd8459d92cdb2dfa59d2e9d43b82b72d7a8bbdafd), [launch tx](https://basescan.org/tx/0x9717083641bdb4c76620d82619ca499fb8ecdff5e47ff18d1715da7c114b73bd) |

Launches flagged in the last 24 hours: 2. Latest scan: launches checked: 4. Launches with a dev buy: 4. Launches flagged: 2.

## Launch wallets flagged more than once (last 7 days)

_No launch wallet was flagged more than once in the last 7 days._

Based on the saved scan history, which covers about 55.8 of the last 168 hours. Launches outside the scanned blocks are not counted.

## Coverage

- Requested window: last 24 hours, blocks 71603792 to 71646991.
- This report merges 1 scan(s) that read logs in this window. Flagged launches are kept in `history/flagged.jsonl` (one line per token) and each scan's block range in `history/scans.jsonl`.
- Full window covered by the merged scans.
- Latest scan: full window served (base-rpc.publicnode.com).
- Rule: the launch wallet is the sender of the launch transaction. Tokens received are the token Transfers to it from a non-zero address in that transaction. Outgoing Transfers from it in the 1,800 blocks after the launch block are summed in order; the first block where the total reaches 90% of what it received is reported. Minutes assume 2 seconds per block.
