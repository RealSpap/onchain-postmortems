# More about this repository

Moved here from the README so that its first screen stays short.

The counts and amounts on this page match `data/incidents.json` (read at 20:09Z on 1 December 2026).

## What this repository is

Forensic reconstructions done on-chain. 71 of the 72 entries rebuild the exploit
from raw chain data (`eth_getLogs`, decoded transaction receipts,
`eth_call` reads) rather than from press summaries (the exception is tectonic-cronos: per Cronos's report the chain was rolled back past that attack). When press or
DefiLlama gets a number, scope, or label wrong, this repo shows the
on-chain proof; when a dollar figure could not be recomputed, the Index
says so and marks it †.

## My own mistakes, dated

A research repository is only as good as its corrections. [CORRECTIONS.md](../CORRECTIONS.md) lists what this repository got wrong in its own earlier text, with the date of each fix and the folder concerned, then the gaps found against press and DefiLlama figures. A wrong figure here is a finding, and I want to hear about it: [CONTRIBUTING.md](../CONTRIBUTING.md).

## The 5 biggest losses

Full history is 73 incidents across 9 months with an incident; these are the largest, by
loss. Full table, sortable by month: [INDEX.md](../INDEX.md).

| Protocol | Loss ($) | Chain | Mechanism | Link |
|---|---|---|---|---|
| Drift Protocol | † 295,706,375 | Solana | Pre-signed durable-nonce Squads multisig approvals hijacked the program's admin key | [drift-protocol-durable-nonce-admin-hijack/](../incidents/drift-protocol-durable-nonce-admin-hijack/) |
| Kelp DAO (rsETH / LayerZero DVN) | ≈ 273,377,225 | Ethereum | Compromised LayerZero RPC nodes plus a DDoS-forced DVN failover passed a forged message through a 1-of-1 verifier | [kelpdao-rseth-layerzero-rpc-spoofing/](../incidents/kelpdao-rseth-layerzero-rpc-spoofing/) |
| Bitget hot wallet drain (Ethereum leg) | ≥ 126,417,066 | Ethereum | Spoofed withdrawal requests signed by Bitget's own hot wallets; the Ethereum leg of a $387.5M four-chain theft | [bitget-hot-wallet-spoofed-withdrawals/](../incidents/bitget-hot-wallet-spoofed-withdrawals/) |
| Liquid Network | ≥ 46,568,719 | Bitcoin + Liquid | Range-proof cache-key collision let a peg-out register as fully backed | [liquid-rangeproof-cache/](../incidents/liquid-rangeproof-cache/) |
| COLDCARD (Weak Seed RNG) | ≥ 37,996,965 | Bitcoin | Build-flag bug silently swapped the hardware RNG for a weak software PRNG for 5+ years | [coldcard-rng-seed-theft/](../incidents/coldcard-rng-seed-theft/) |

Drift's figure is Drift's own stated total; a sample of the outflow
(USDT and USDS legs) matches Drift's per-asset figures to within 0.002%,
but the total is not fully recomputed here.

## How to read an incident

1. Start with [INDEX.md](../INDEX.md): every incident by year and month, with its loss, chain, category and mechanism.
2. Open the incident folder under [`incidents/`](../incidents/). Its `README.md` is the write-up: an "at a glance" block, the method, the caveats.
3. Check the numbers yourself: `reconstruct_exploit.py` re-queries the chain, `resultats_*.txt` is the saved output it should match, and `registre_hypotheses.csv` lists every claim with the test that would falsify it.
4. The marks in the Index: **≥** known floor, **≈** recomputed, **†** sourced, not recomputed. More in [docs/method.md](method.md) and [docs/limits.md](limits.md).

## Contribute

Five first tasks are in [CONTRIBUTING.md](../CONTRIBUTING.md). The short version:

- **A figure is wrong, or a statement is unfair:** open an issue with the "A figure is wrong" form, or write privately (see [SECURITY.md](../SECURITY.md)).
- **An incident is missing:** open an issue with the "Suggest an incident" form: protocol, date, chain and, if you have it, a transaction hash.
- **Replay an entry or send a fix:** `python3 tools/check_readme_consistency.py` and `python3 tools/check_structure.py` must pass before a pull request.

New incidents are announced as GitHub releases (Watch, then Custom, then Releases), or through the plain [Atom feed](https://github.com/RealSpap/onchain-postmortems/releases.atom), no account needed.

## Monthly digests

One file per month, published once the month closes: headline loss
total, breakdown by root-cause technique, the three biggest incidents,
and a full linked table.

- [November 2026](../digests/2026-11.md): no incident dated November, 72 incidents in the dataset
- [October 2026](../digests/2026-10.md): 6 incidents, at least $1.1M
- [September 2026](../digests/2026-09.md): 26 incidents, at least $190.0M
- [August 2026](../digests/2026-08.md): first edition, 26 incidents, at least $48.9M

Full history: [`digests/`](../digests/)

## Structure

- **Root:** `README.md`, `INDEX.md` (every incident), `CORRECTIONS.md`, `CHANGELOG.md`, `SECURITY.md`, `CONTRIBUTING.md`, `CITATION.cff`, `LICENSE`.
- **`incidents/`:** one folder per incident, with its write-up, its script, its registry of hypotheses and the raw output.
- **`tools/`:** replay checks, the incident finder, the dataset export, the structure check.
- **`data/`:** the dataset, machine-readable. **`digests/`:** monthly roundups.
- **`docs/`:** method, limits, and the by-type index.
- **Old paths:** the old incident folders and script names at the root are short redirects to `incidents/` and `tools/`, kept so links published before the move keep working; they are listed in `tools/structure.json`.


Same author: [@RealSpap on X](https://x.com/RealSpap),
[multisig-overlap-showcase](https://github.com/RealSpap/multisig-overlap-showcase)
(signers shared between protocols),
[defi-admin-key-risk-showcase](https://github.com/RealSpap/defi-admin-key-risk-showcase)
(single-key admin cases, checked by hand) and
[authority-risk-oracle-showcase](https://github.com/RealSpap/authority-risk-oracle-showcase)
(who can change a contract and how fast; testnet).
