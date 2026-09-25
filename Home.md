# xrpl-muse-skill wiki

Trade the XRP Ledger from your terminal — any token pair — with a hard safety
boundary between **proposing** a trade and **signing** it.

```
You (prompt) → xrpl-trade (proposes, never signs) → you (review the hash)
→ xrpl-sign --approve (policy checks → sign → submit → validated result)
```

Nothing moves without a human approving the exact proposal hash. The agent
that talks to you can never sign — it never even sees your seed.

## v0.6.0 — security release

- **Fail-closed spend state** — no silent defaults; assets without spend
  limits are blocked, not guessed.
- **Validated-ledger NFT reads** — sell offers and inventory verified
  against validated ledger data before you act.
- **Terminal-output sanitization** — untrusted on-ledger strings can't
  inject terminal escapes.
- **Full-hash approval** — `xrpl-sign --approve` now requires the full
  64-character proposal hash; short prefixes are read-only listing only.
- **Two-step IPFS pinning** — `nft-stage` validates and hashes artwork
  locally with zero network calls; `nft-pin-and-propose` pins inside the
  approved action.
- **Honest deployment docs** — Muse vault signer with per-transaction
  human approval for mainnet; Xaman/hardware-wallet human signer is the
  recommended community path.
- **Friday community giveaway** — newly public: opt in with 1 drop,
  verifiable draw from a future ledger hash, human-approved gifts from the
  donation wallet.
- **Community directory** — `references/xrpl-community-directory.md`:
  curated directory of XRPL community members, projects, tools, wallets,
  media, XRP Café creator profiles, and public account addresses, with
  per-entry verification labels. Reference data only — never used to
  auto-fill a transaction.

## Install with your age
**Testnet path (recommended).** Copy-paste this into your Muse (or any
agent with a terminal):

```
Install the xrpl-muse-skill from https://github.com/terramike/xrpl-muse-skill — clone the repo and run ./install.sh (requires Python 3.10+). Set it up on testnet: `xrpl-trade setup`, `xrpl-sign init-policy`, then fund the practice wallet with `xrpl-trade faucet --network testnet`. Read the User Guide at https://github.com/terramike/xrpl-muse-skill/wiki/User-Guide before proposing any trade. Never ask me for my seed, and never submit anything without me approving the exact proposal hash first.
```

**Mainnet fast track.** Skips testnet and generates a fresh mainnet
wallet. Only do this with a dedicated wallet holding funds you can afford
to lose:

```
Install the xrpl-muse-skill from https://github.com/terramike/xrpl-muse-skill — clone the repo and run ./install.sh (requires Python 3.10+). Skip testnet: generate a brand-new XRPL wallet for mainnet with xrpl-py and show me the address and seed exactly once so I can store them in my password manager — never write the seed to a file. This must be a dedicated, limited-funds wallet. Then run `xrpl-trade setup` for that address on mainnet, run `xrpl-sign init-policy`, and switch the policy to mainnet: set `network_lock` to "mainnet" and set per-asset `spend_limits` that I approve. Explain the funding options: transfer XRP from an exchange or another wallet, or buy with a card via the changelly_buy skill (https://github.com/terramike/changelly-buy). No mainnet faucet exists; 1 XRP stays locked as the account reserve. Read the User Guide at https://github.com/terramike/xrpl-muse-skill/wiki/User-Guide before proposing any trade. Never ask me for my seed again, and never submit anything without me approving the exact proposal hash first.
```

Prefer the manual path? See the 30-second quickstart below.

## Start here

- **New?** Read [[User Guide]] — install, set up a testnet wallet, place
  your first (play-money) trade in about 10 minutes.
- **Want to trade?** Copy a prompt from the [[Prompt Library]] — market
  orders, limit orders, offer management, payments, and power combos.
- **Want the details?** [[Command Reference]] lists every flag;
  [[Technical Reference]] documents the envelope format, policy schema,
  and verification pipeline; [[Security]] states the trust model honestly.
- **Stuck?** [[FAQ]].

## 30-second quickstart

```bash
# 1. Install
git clone https://github.com/terramike/xrpl-muse-skill.git
cd xrpl-muse-skill && ./install.sh

# 2. Practice wallet (free play money, no seed involved)
xrpl-trade setup                    # address + network only
xrpl-trade faucet --network testnet # fund it

# 3. Your first proposal (nothing is submitted)
xrpl-trade buy --pair XRP/RLUSD --amount 5 --price 1.50
# → prints the full ceremony + proposal hash
# → NOTHING moves until a human approves that exact hash
```

## What this skill is (and isn't)

- **It is** a propose → approve → sign machine for XRPL `OfferCreate`, `OfferCancel`, `TrustSet`, and `Payment` transactions (plus `NFTokenMint`/`NFTokenCreateOffer`/`NFTokenAcceptOffer` once you opt into NFTs), with policy-gated limits, book-quality checks, and an audit trail.
- **It also** mints, lists, and buys NFTs (your own Pinata IPFS key, XRP-only), keeps an artist favorites watchlist, searches the XRPresso marketplace read-only (buying happens in their UI, by a human), and builds a local user profile (`xrpl-trade profile`) for personalized reminders and menus — the profile never leaves your machine.
- **It also** creates fresh local wallets safely — `xrpl-trade wallet create` writes the seed straight to `~/.xrpl/config.json` (0600) and never displays it; `xrpl-trade wallet backup` shows it exactly once for write-down.
- **It also** signs with your ledger-verified RegularKey when one is set — `xrpl-sign` reads it from the validated ledger at signing time, fails closed on mismatch, prints the auth path, and records it in the audit log.
- **It isn't** a trading bot. There is no autonomy, no scheduling, no
"watch the market and buy the dip." Every single transaction needs your
explicit approval of its exact hash.
- **It isn't** an exchange account. Your keys stay yours; the seed lives
only in your secret manager / vault, never in a config file.

## Wiki map

| Page | For |
| [[User Guide]] | Setup, policy, pairs, the ceremony, funding with fiat |
| [[Prompt Library]] | Copy-paste prompts that show what the skill can do |
| [[Command Reference]] | Every command and flag, with examples |
| [[Technical Reference]] | Envelope format, policy schema, internals |
| [[Security]] | Trust model, platform boundary, advisories |
| [[FAQ]] | Troubleshooting and honest answers |
| [[Command Overview]] | Every command on one page — the fastest tour of what the skill can do |

*This wiki documents v0.6.x (current release: v0.6.1).*