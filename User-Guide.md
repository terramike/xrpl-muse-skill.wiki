# User Guide

## Install

```bash
git clone https://github.com/terramike/xrpl-muse-skill.git
cd xrpl-muse-skill
./install.sh          # copies the skill into your workspace, installs deps
```

Or download the release zip from the
[releases page](https://github.com/terramike/xrpl-muse-skill/releases) —
same contents, no git needed.

Requirements: Python 3.10+, `pip install -r requirements.txt`
(pinned in `requirements-locked.txt`; `xrpl-py==5.2.0`).

## Set up (testnet first — always)

```bash
xrpl-trade setup
# Stores your address + network. It NEVER asks for your seed.

xrpl-sign init-policy
# Writes ~/.xrpl/policy.json — testnet-locked, sane defaults.
```

Fund your practice wallet with free testnet XRP:

```bash
xrpl-trade faucet --network testnet
```

Then place a play-money trade (see [[Prompt Library]] for ideas). Nothing
you do on testnet can touch real funds.

## The ceremony (every transaction, every time)

**Step 1 — propose.** The agent (or you) runs `xrpl-trade`. It builds the
transaction, autofills it against the live network, and prints the full
ceremony: account, network, assets *with issuers*, amounts, limit price,
max spend, fee, sequence, and expiry. It saves a **hash-bound proposal
envelope** and stops. Nothing is submitted. The proposer never sees your
seed.

```bash
xrpl-trade buy --pair XRP/RLUSD --amount 5 --price 1.52
# → proposal a2c72140d080ca0f…  (NOTHING submitted)
```

**Step 2 — you review.** Read the printed ceremony. Check the pair, the
side, the amount, the price. The hash identifies *that exact transaction* —
approving it means approving those exact terms.

**Step 3 — approve and sign.** Only a human passes `--approve`, for that
exact hash:

```bash
xrpl-sign --hash a2c72140d080ca0f --approve
# → envelope verified → policy enforced → signed → submitted
# → waits for the VALIDATED ledger result → appended to the audit log
```

Without `--approve`, `xrpl-sign` only *checks* the proposal against policy
and prints a summary. It never signs.

> `--approve` is an assertion, not proof. The skill is mainnet-safe only
> when your platform guarantees a real human confirmed each signing — see
> [[Security]] for the full boundary.

## Configure your policy (`~/.xrpl/policy.json`)

Created by `xrpl-sign init-policy` (v3). The fields that matter most:

| Field | What it does | Default |
|---|---|---|
| `network_lock` | The emergency brake. `"testnet"` until you deliberately change it | `testnet` |
| `spend_limits` | Per-asset `{per_tx, per_day}` caps. **Assets with no entry are blocked** — fail closed | XRP 25 / 100 |
| `destination_allowlist` | `(address, destination_tag)` pairs allowed to receive payments. Empty = no payments | `[]` |
| `max_fee_drops` | Max transaction fee | 1000 drops |
| `max_deviation_bps` | Limit price must be within this of the book reference | 1000 (10%) |
| `max_spread_bps` | Book spread wider than this → order rejected | 1000 |
| `min_book_depth` | Minimum funded depth per side (quote units) | 5 |
| `max_offer_lifetime_seconds` | Offers can't live longer than this | 86400 |
| `proposal_ttl_seconds` | Proposals expire after this | 86400 (24h) |

**Raise limits deliberately.** The example policy lets XRP move (25/tx,
100/day) and blocks everything else until you add per-asset caps. That's
the safe default — RLUSD and other IOUs stay blocked until *you* decide
their limits. `xrpl-sign migrate-policy` upgrades older policy files,
keeping a backup.

All policy/state files must be owner-only (`0600`) or the signer refuses
to run.

## Approved pairs (`~/.xrpl/approved.json`)

Copy `approved.example.json` to `~/.xrpl/approved.json` and add the pairs
you've vetted. The signer enforces **exact-pair matching** — token
combinations not listed are denied, and issuers are matched from the
transaction itself (tickers mean nothing on XRPL; the issuer *is* the
identity).

```bash
xrpl-trade pairs   # list your approved pairs
```

Bare `buy`/`sell` commands default to `XRP/RLUSD` when no `--pair` is given.

## Your seed

The signer reads it **only** from the `XRPL_SEED` environment variable,
provided by your secret manager or vault at signing time. It is never in a
config file, never in chat, never in the proposal envelope. Keep it that
way.

## Fund with fiat (optional)

No XRP yet? If you've installed the optional companion
[`changelly_buy`](https://github.com/terramike/changelly-buy) skill, it
generates a card-buy link
(buy XRP with a credit/debit card via Changelly). It's link generation
only — outside the propose → approve → sign boundary, never touches your
seed. Once the XRP lands in your wallet, trade it here. See the
[[Prompt Library]] for the funding prompt.

## Going to mainnet — checklist

1. Practice on testnet until the ceremony feels boring.
2. Trade from a **dedicated, limited-funds** wallet — never your life savings.
3. Set `network_lock` to `mainnet` deliberately, in the policy file.
4. Set per-asset `spend_limits` that reflect what you can afford to lose.
5. Meet the [[Security]] platform boundary: real human confirmation per
   signing, seed released by the vault only on that confirmation, signer +
   policy behind a boundary the agent can't rewrite.

Without those, stay on testnet. The skill will tell you the same thing.
