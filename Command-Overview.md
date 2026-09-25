## Command Overview

Every command in the skill, grouped by what it does. Commands marked **PROPOSE** build a transaction and stop — a human must approve the exact proposal hash before `xrpl-sign` will sign and submit it. Everything else is read-only and free to run.

## Trading

| Command | What it does | Needs approval |
| --- | --- | --- |
| `xrpl-trade buy --pair P --amount A --price P` | PROPOSE buying BASE with QUOTE at a limit price | Yes |
| `xrpl-trade sell --pair P --amount A --price P` | PROPOSE selling BASE for QUOTE at a limit price | Yes |
| `xrpl-trade cancel --seq N` | PROPOSE cancelling an open offer | Yes |
| `xrpl-trade send --to <addr> --amount A [--ccy C]` | PROPOSE sending XRP or an IOU | Yes |
| `xrpl-trade trustline --currency USD --issuer r… --limit 1000` | PROPOSE opening a trustline | Yes |
| `xrpl-trade quote --pair XRP/RLUSD` | Live order book: bid/ask/mid/spread | No |
| `xrpl-trade plan-trade --pair P --side {buy,sell} --amount A --price P` | Estimate fill, price impact, max spend | No |
| `xrpl-trade inspect-token --currency FUZZY --issuer r…` | Issuer risk: domain, transfer fee, freeze flags | No |
| `xrpl-trade pairs` | List your approved trading pairs | No |
| `xrpl-trade balance [address]` | XRP + trustline balances | No |
| `xrpl-trade reconcile --hash H` | Validated on-ledger outcome of a submitted tx | No |

Amounts are in BASE units; price is QUOTE per BASE. `--pair` resolves from your approved-pairs file, or pass explicit issuers.

## NFTs (v0.5)

| Command | What it does | Needs approval |
| --- | --- | --- |
| `xrpl-trade nft-mint --file art.png --name "…" [--royalty-bps 1000]` | Pin art + metadata to IPFS (your Pinata key), PROPOSE minting | Yes |
| `xrpl-trade nft-list --token-id <id> --price-xrp 25` | PROPOSE listing an owned NFT for sale (XRP, sell offer, expiry required) | Yes |
| `xrpl-trade nft-buy --offer-index <idx>` | Verify the sell offer from the ledger, then PROPOSE accepting it | Yes |
| `xrpl-trade nft-bid --token-id <id> --seller r… --price-xrp 5` | PROPOSE a buy offer (bid) — disabled by default, must be opted into | Yes |
| `xrpl-trade nft-inventory [address]` | List NFTs owned by an account | No |
| `xrpl-trade nft-send --token-id <id> --to <name-or-address>` | Gift/transfer an NFT via 0-XRP transfer offer (recipient accepts to claim) | Yes |
| `xrpl-trade nft-new` | New mints from your favorite artists, with prices and xrp.cafe links | No |

Royalty is 0–5000 bps (default 1000 = 10%) and immutable after mint.

## Favorites (v0.5)

| Command | What it does | Needs approval |
| --- | --- | --- |
| `xrpl-trade favorites add <name> <address>` | Watch an artist wallet (local file, no ledger) | No |
| `xrpl-trade favorites list` / `rename` / `remove` | Manage the watchlist | No |

## XRPresso discovery (v0.5.1)

Anonymous, read-only, no API key. Results carry deep links — you buy in XRPresso's UI.

| Command | What it does | Needs approval |
| --- | --- | --- |
| `xrpl-trade xrpresso listings [--q …]` | Search marketplace listings | No |
| `xrpl-trade xrpresso nfts [--q …] [--sort price_asc]` | XRPresso-native NFT listings | No |
| `xrpl-trade xrpresso auctions` | Live NFT auctions | No |
| `xrpl-trade xrpresso listing <id>` | Full detail for one listing | No |
| `xrpl-trade xrpresso stats` | Marketplace aggregates | No |
| `xrpl-trade xrpresso categories` | Listing category keys | No |

## Profile (v0.5.3)

Local onboarding — your display name, watch-only addresses, memberships, interests, and alert preferences. Stored in `~/.xrpl/profile.json` (owner-only `0600`) and never leaves your machine: no network, no proposals, no signing. Memberships drive reminders, alert settings drive price-move alerts, interests personalize menus. It never asks for a seed — seed-like input is refused with a warning and never stored.

| Command | What it does | Needs approval |
| --- | --- | --- |
| `xrpl-trade profile init` | Interactive questionnaire to build your profile | No |
| `xrpl-trade profile show` | Print the current profile | No |
| `xrpl-trade profile set <key> <value>` | `display_name`, `alerts.price_moves`, `alerts.threshold_pct` | No |
| `xrpl-trade profile add-address r…` / `remove-address` | Watch-only addresses (checksummed; seed-like strings refused) | No |
| `xrpl-trade profile add-membership <tag>` / `remove-membership` | Open membership tags (e.g. `xaodao`) | No |
| `xrpl-trade profile add-interest <tag>` / `remove-interest` | Open interest tags (e.g. `trading`) | No |
| `xrpl-trade profile clear` | Delete the profile | No |

## Setup & signing

| Command | What it does | Needs approval |
| --- | --- | --- |
| `xrpl-trade setup` | Store address + network (no seed, ever) | No |
| `xrpl-trade faucet` | Fund a fresh testnet/devnet wallet | No |
| `xrpl-sign --hash <prefix> --approve` | Sign + submit a proposal — only after the human has already approved that exact hash. The flag is not the approval; a CLI flag can never be human authorization | Human approval of the exact hash must already exist |
| `xrpl-sign init-policy` / `migrate-policy` | Write / upgrade the policy file | No |
