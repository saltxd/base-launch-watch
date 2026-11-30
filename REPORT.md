# Base launch watch

> **On-chain facts only.** The launch wallet is the address that sent the launch transaction. It can be a bot or a launch service acting for someone else.
> "Sent out" means the tokens left that wallet. It is not proof of a sale.
> This is not a honeypot or liquidity check. Nothing here calls any token safe, and a token missing from this list is not safe because of that.

New Clanker v4 launches on Base from the last 24 hours whose launch wallet sent out 90% or more of the tokens it received in the launch transaction within one hour (1,800 blocks) of launch. Newest first.

Generated 2026-11-30 08:09 UTC at block 64178995.

| Token | Token address | Launch time (UTC) | Launch wallet | Tokens received | Minutes until 90% was gone | Basescan |
| --- | --- | --- | --- | ---: | ---: | --- |
| ABR | `0x30aa886c6581d26c843f4cad5101d6bac78c0571` | 2026-11-30 07:39 | `0x4f2c49c54cf28549a222188fc9c5456092035fd7` | 99,999,999,998.54 | 15.0 | [token](https://basescan.org/token/0x30aa886c6581d26c843f4cad5101d6bac78c0571), [launch tx](https://basescan.org/tx/0x1ce123b579caabbc723dd9c28d6b42185314d8ccb023baec6378478fe40697bf) |
| ABR | `0xe57e9ab74a8058634d49b4c03911bf70968e5b12` | 2026-11-30 07:23 | `0x4f2c49c54cf28549a222188fc9c5456092035fd7` | 100,000,000,000 | 14.3 | [token](https://basescan.org/token/0xe57e9ab74a8058634d49b4c03911bf70968e5b12), [launch tx](https://basescan.org/tx/0x96d9fe2768be18520e051ae65ae175f454f605039974690ec67cb7c496fdeac2) |
| NOTF | `0x41916ac9e9c830551eac79ad21778e19e87b257a` | 2026-11-30 06:36 | `0x6e5b274c1ca82665dad87990a00dcfb407e6745b` | 33,665,455,694.41 | 13.7 | [token](https://basescan.org/token/0x41916ac9e9c830551eac79ad21778e19e87b257a), [launch tx](https://basescan.org/tx/0x8911fa7feac96dc363a33fe2f019f8c10078d462ada7743a81227144ff6cca2c) |

Launches flagged in the last 24 hours: 3. Latest scan: launches checked: 33. Launches with a dev buy: 3. Launches flagged: 3.

## Launch wallets flagged more than once (last 7 days)

| Launch wallet | Flagged launches | Token addresses (newest first) |
| --- | ---: | --- |
| [`0x4f2c49c54cf28549a222188fc9c5456092035fd7`](https://basescan.org/address/0x4f2c49c54cf28549a222188fc9c5456092035fd7) | 2 | `0x30aa886c6581d26c843f4cad5101d6bac78c0571`, `0xe57e9ab74a8058634d49b4c03911bf70968e5b12` |

Based on the saved scan history, which covers about 48.0 of the last 168 hours. Launches outside the scanned blocks are not counted.

## Coverage

- Requested window: last 24 hours, blocks 64135796 to 64178995.
- This report merges 1 scan(s) that read logs in this window. Flagged launches are kept in `history/flagged.jsonl` (one line per token) and each scan's block range in `history/scans.jsonl`.
- Full window covered by the merged scans.
- Latest scan: full window served (base-rpc.publicnode.com).
- Rule: the launch wallet is the sender of the launch transaction. Tokens received are the token Transfers to it from a non-zero address in that transaction. Outgoing Transfers from it in the 1,800 blocks after the launch block are summed in order; the first block where the total reaches 90% of what it received is reported. Minutes assume 2 seconds per block.
