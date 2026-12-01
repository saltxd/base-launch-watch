# Base launch watch

> **On-chain facts only.** The launch wallet is the address that sent the launch transaction. It can be a bot or a launch service acting for someone else.
> "Sent out" means the tokens left that wallet. It is not proof of a sale.
> This is not a honeypot or liquidity check. Nothing here calls any token safe, and a token missing from this list is not safe because of that.

New Clanker v4 launches on Base from the last 24 hours whose launch wallet sent out 90% or more of the tokens it received in the launch transaction within one hour (1,800 blocks) of launch. Newest first.

Generated 2026-12-01 16:00 UTC at block 64752185.

| Token | Token address | Launch time (UTC) | Launch wallet | Tokens received | Minutes until 90% was gone | Basescan |
| --- | --- | --- | --- | ---: | ---: | --- |
| VIDA | `0xbcf9ebda0464dd20a279d370033a523b836d3b21` | 2026-12-01 14:23 | `0xd960fd1b4908346e544800caf8e4fc19157d91bd` | 100,000,000,000 | 12.7 | [token](https://basescan.org/token/0xbcf9ebda0464dd20a279d370033a523b836d3b21), [launch tx](https://basescan.org/tx/0x9d466f6e9f04f5030f69fdfafedc02c205aeed3da6f540efc1e277cae9984eff) |
| UBR | `0x5dc33c1ee6314957fbfd7398ca6ae39010242f26` | 2026-12-01 14:19 | `0x12256b4132295455d964e8a1e959f5ade40b56b8` | 100,000,000,000 | 13.9 | [token](https://basescan.org/token/0x5dc33c1ee6314957fbfd7398ca6ae39010242f26), [launch tx](https://basescan.org/tx/0xe1e5d99409ab2ae0a6cb78e631fed29863bbe814ea108bd7182dc43b4649a6b5) |
| IRR | `0xd010bfde9b2f3b372bf2a0dece5091b917476ae7` | 2026-12-01 14:08 | `0x30c9cf3750e161760bb1e774eb361067b9722095` | 100,000,000,000 | 2.2 | [token](https://basescan.org/token/0xd010bfde9b2f3b372bf2a0dece5091b917476ae7), [launch tx](https://basescan.org/tx/0x9e245a07a4e73bd1a1495e1462cded447426d9f5372dd3743e8a095926c968c7) |
| CookingCat | `0x2da6c713c00ae8c320710e6f14b0a7ea67ec707a` | 2026-12-01 13:41 | `0x112093bb62839c7f8b0750229e7276acb1f3769d` | 1,962,763,428.58 | 15.5 | [token](https://basescan.org/token/0x2da6c713c00ae8c320710e6f14b0a7ea67ec707a), [launch tx](https://basescan.org/tx/0xf54754a0611c2f5792493fc897015f2ec4436b8108fb1c59f3704fdd365e58be) |

Launches flagged in the last 24 hours: 4. Latest scan: launches checked: 5. Launches with a dev buy: 5. Launches flagged: 4.

## Launch wallets flagged more than once (last 7 days)

_No launch wallet was flagged more than once in the last 7 days._

Based on the saved scan history, which covers about 24.0 of the last 168 hours. Launches outside the scanned blocks are not counted.

## Coverage

- Requested window: last 24 hours, blocks 64708986 to 64752185.
- This report merges 1 scan(s) that read logs in this window. Flagged launches are kept in `history/flagged.jsonl` (one line per token) and each scan's block range in `history/scans.jsonl`.
- Full window covered by the merged scans.
- Latest scan: full window served (base-rpc.publicnode.com).
- Rule: the launch wallet is the sender of the launch transaction. Tokens received are the token Transfers to it from a non-zero address in that transaction. Outgoing Transfers from it in the 1,800 blocks after the launch block are summed in order; the first block where the total reaches 90% of what it received is reported. Minutes assume 2 seconds per block.
