# Base launch watch

> **On-chain facts only.** The launch wallet is the address that sent the launch transaction. It can be a bot or a launch service acting for someone else.
> "Sent out" means the tokens left that wallet. It is not proof of a sale.
> This is not a honeypot or liquidity check. Nothing here calls any token safe, and a token missing from this list is not safe because of that.

New Clanker v4 launches on Base from the last 24 hours whose launch wallet sent out 90% or more of the tokens it received in the launch transaction within one hour (1,800 blocks) of launch. Newest first.

Generated 2026-12-17 05:45 UTC at block 71479803.

| Token | Token address | Launch time (UTC) | Launch wallet | Tokens received | Minutes until 90% was gone | Basescan |
| --- | --- | --- | --- | ---: | ---: | --- |
| USFF | `0x7d7f2021762800014ad130cd9411f505f776d2cf` | 2026-12-17 04:34 | `0x4bb829ff04a1bc78bc5ce1014d2914b2ce94fa8e` | 11,449,843,454.74 | 3.1 | [token](https://basescan.org/token/0x7d7f2021762800014ad130cd9411f505f776d2cf), [launch tx](https://basescan.org/tx/0xc2ba67eaedffaf3e84c4ab1b8ee99e52075ee7a225b5164388aafd59c8c9621c) |
| PAD | `0x5c06c5e5d249fc78638453fe97e247375932bf45` | 2026-12-17 04:27 | `0x0965482f44a8efdb00ef049c480e43958a1c66a6` | 11,449,843,454.74 | 11.3 | [token](https://basescan.org/token/0x5c06c5e5d249fc78638453fe97e247375932bf45), [launch tx](https://basescan.org/tx/0x6940bff40edc2633003934bcf21f316c7afb56dd104ea78d1c25ccc26f7dfed1) |

Launches flagged in the last 24 hours: 2. Latest scan: launches checked: 7. Launches with a dev buy: 6. Launches flagged: 2.

## Launch wallets flagged more than once (last 7 days)

_No launch wallet was flagged more than once in the last 7 days._

Based on the saved scan history, which covers about 71.9 of the last 168 hours. Launches outside the scanned blocks are not counted.

## Coverage

- Requested window: last 24 hours, blocks 71436604 to 71479803.
- This report merges 1 scan(s) that read logs in this window. Flagged launches are kept in `history/flagged.jsonl` (one line per token) and each scan's block range in `history/scans.jsonl`.
- Full window covered by the merged scans.
- Latest scan: full window served (base-rpc.publicnode.com).
- Rule: the launch wallet is the sender of the launch transaction. Tokens received are the token Transfers to it from a non-zero address in that transaction. Outgoing Transfers from it in the 1,800 blocks after the launch block are summed in order; the first block where the total reaches 90% of what it received is reported. Minutes assume 2 seconds per block.
