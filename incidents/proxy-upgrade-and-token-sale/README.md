# Proxy Upgrade And Token Sale Postmortem

On Ethereum, a proxy contract had its code replaced and 201 million tokens left it in the same transaction. Three minutes later those tokens were sold for about $60K. The proxy's admin slot was empty before and after, so the upgrade did not go through an administrator read at that slot. Nearly ten hours later the account that sent the upgrade sent a transaction after which the original code was back and roles had moved to two addresses. DefiLlama lists the incident as "Atoshi Bridge"; Blockscout, read at 17:06Z, names the contract an ERC-1967 proxy whose original implementation is called AtosCollateral. I call it a proxy, the name Blockscout gives it, and not a bridge. This entry reads what the chain shows, on two nodes, and what it does not show. I have not read intent or identity; reading them is impossible because the chain records what an account sent, not who holds its key or why.

As of 2026-12-05, read at 17:06Z on two nodes (the nine checks of the method below); the role, balance and later-transaction readings quoted above were taken at 17:06Z on two nodes. Ethereum mainnet, chain ID 1.

## At a glance

| | |
|---|---|
| Incident | A proxy upgraded by a plain account, tokens moved in the same transaction, Ethereum mainnet (chain ID 1) |
| The proxy | On Ethereum (chain ID 1): `0xb562…2cb9`, a proxy whose implementation changed from `0xb94a…2445` to `0x344c…ed1d` (907 bytes) |
| The account | On Ethereum (chain ID 1): `0xbcd2…3926`, with no code at the block before the upgrade |
| Window | 2026-11-27, 11:57:11 UTC to 2026-11-27, 21:55:35 UTC |
| Amount | 201,049,927.164872 tokens left the proxy in the upgrade transaction; 201,272,090.2263 tokens were sold for 60,340.589888 USDC. This entry does not recompute a dollar value beyond that swap; the 60,340.589888 USDC is the amount read from the swap transaction, not independently sourced. |
| Left open | The identity of the account, its intent, how the key was obtained, where the USDC went |

## Timeline (Ethereum, UTC)

| When | Block | What the chain shows |
|---|---|---|
| 2026-11-27, 11:57:11 UTC | 26,506,387 | On Ethereum (chain ID 1), the account calls the proxy with `upgradeToAndCall`: implementation `0xb94a…2445` becomes `0x344c…ed1d`. In the same transaction the proxy sends 201,049,927.164872 tokens to `0x5347…d853` (Ethereum, chain ID 1). |
| 2026-11-27, 11:58:35 UTC | 26,506,394 | On Ethereum (chain ID 1), the account sends 222,163.06 more tokens to `0x5347…d853`. |
| 2026-11-27, 12:00:11 UTC | 26,506,402 | On Ethereum (chain ID 1), `0x5347…d853` sends 201,272,090.2263 tokens to a KyberSwap router and receives 60,340.589888 USDC. |
| 2026-11-27, 21:55:35 UTC | 26,509,374 | On Ethereum (chain ID 1), the account calls itself: 3 `RoleGranted` and 2 `RoleRevoked` events, roles going to two addresses. At this block the proxy’s implementation slot on Ethereum (chain ID 1) reads `0xb94a…2445` again, with no `Upgraded` event after the first. |

## What the chain shows

1. **Code and tokens moved in one transaction.** The upgrade and the transfer of 201,049,927.164872 tokens from the proxy share a transaction, sent by an account that had no code at the block before.
2. **The admin slot was empty.** The EIP-1967 admin slot of the proxy is zero before and after, so the replacement did not come from an administrator contract read at that slot. Per its verified source on Blockscout, read at 17:06Z, the original implementation lets only the default admin role upgrade it, and the sending account held that role at the block before, on two nodes. So the replacement was authorised by a role, not by an administrator contract at the admin slot.
3. **The tokens were sold three minutes later.** Exactly 3 minutes after the upgrade, the receiving address sold 201,272,090.2263 tokens (the 201,049,927 plus 222,163 sent by the account) for 60,340.589888 USDC.
4. **The original code came back with no upgrade event.** At block 26,509,374 the implementation slot reads the original address again. The same event filter that finds the first `Upgraded` event at block 26,506,387 returns none after it, so the return is read from storage, not from a log.
5. **Roles moved.** In the same block the account granted three roles (the default admin role and one more to one address, one role to another) and revoked its own two.
6. **The account gained code in that block.** The account that sent the upgrade had no code at blocks 26,506,386, 26,506,387 and 26,509,373. On Ethereum (chain ID 1), at block 26,509,374 it holds 23 bytes of code, `0xef0100` followed by an address (`0x63c0…e32b`), which is an EIP-7702 delegation, and the latest block reads the same; every one of these reads agrees on two nodes. This is the block of the role transaction that the account sends to itself.

## What the press says

DefiLlama lists the incident as "Deployer Key Compromised" (read at 17:06Z on 5 December 2026) and its description leaves open how the deployer key was obtained. It is a secondary source and is not used as proof here.

## What stays open

The identity of the account, how the key was obtained, and what the two role holders do with the roles. The first two are impossible because the chain records what an account sent, not who holds its key or why. After the swap the 60,340.589888 USDC was sold to a MakerDAO peg module for the same amount of DAI, and that DAI was still, on Ethereum (chain ID 1), at the receiving address 0x5347…d853 at the last read. The replacement implementation is 907 bytes with no verified source. After the role change the account sent five more transactions, two token transfers and three small ETH sends, the last on 2 December.

## The method

Nine checks were run on two public Ethereum nodes, comparing their answers: the upgrade transaction, the token transfer in it, the empty admin slot, the implementation change, the sender's code, the sale and its amounts, the role transaction and its events, the return of the original implementation with a positive witness for the event filter, and the code of the sending account before, during and after the role transaction. All nine passed on 2026-12-05, in a run where every read goes through curl; during that run two reads of the second node came back unreadable and were retried, and they are listed in the results folder. Earlier runs on 4 December, which read through urllib or in a first version of this script, passed 5 of 8 or 7 of 9 because the second node cut or dropped answers; their output is kept too. The replay script and its results are published with the full entry.

## Caveats

- **Two nodes agree on every read.** One node answered slowly for log queries, so the log query of check 8 is bounded to the blocks between the upgrade and the role transaction.
- **A swap amount is a transfer log, not a market price.** The 60,340.589888 USDC are the USDC transfers received by the selling address in that transaction.

## License

MIT, RealSpap, 2026.
