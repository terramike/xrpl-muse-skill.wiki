# FAQ

## Getting started

**Why does everything default to testnet?**
Because testnet XRP is free (see `xrpl-trade faucet`) and mistakes there
cost nothing. Flip `network_lock` to `mainnet` only when you've done the
[[User Guide]] mainnet checklist.

**Where's my seed stored?**
Nowhere in the skill. The signer reads `XRPL_SEED` from the environment —
your secret manager or vault provides it at signing time, after you
confirm. If anyone tells you to paste a seed into chat or a config file,
that's a scam.

**Do I need the [Changelly buy skill](https://github.com/terramike/changelly-buy)?**
No — it's an optional companion. If your wallet already has XRP, skip it.
If not, it generates a card-buy link so you can fund the wallet first.
(See [[Prompt Library]] → Power combos.)

## Proposals & approvals

**I ran `buy` — did it trade?**
No. `xrpl-trade` only *proposes*. Check `xrpl-sign --list` — your proposal
sits there, unapproved, doing nothing, until a human runs
`xrpl-sign --hash <hash> --approve`. It expires after 24h.

**Why was my proposal rejected at signing?**
Common reasons: price too far from the book (`max_deviation_bps`), book
too thin/one-sided/wide, asset has no `spend_limits` entry, pair not in
`approved.json`, payment to a non-allowlisted destination, or the proposal
is older than 24h. The signer prints the specific reason — see
[[Command Reference]] for the full reject list.

**Can I approve by hash prefix?**
Yes — `reconcile` and `--hash` accept unambiguous prefixes. But read the
full ceremony output before approving, not just the prefix.

## Limits & assets

**Why can't I trade RLUSD?**
Fail-closed design: assets without a `spend_limits` entry are **blocked**,
not defaulted. Add explicit per-tx/per-day caps for RLUSD (with its full
issuer) in your policy when you're ready.

**How do the daily limits work?**
True rolling 24h windows per asset, enforced with file-locked reservations.
A reservation stays reserved until the *validated* ledger result proves
what happened — a crash can't silently free spent budget.

**What's the max fee?**
`max_fee_drops` (default 1000 drops = 0.001 XRP). Anything pricier is
rejected.

## Offers & fills

**My limit order didn't fill. Why?**
A limit order only fills if the market reaches your price. "Buy 5 XRP two
cents under market" *rests* on the book by design — that's the point. All
offers carry an expiry (default 1h, max 24h); check `xrpl-sign --list` and
re-propose if it lapsed.

**It said `tesSUCCESS` — am I done?**
`tesSUCCESS` at submission is *provisional*. The signer waits for the
validated ledger result and reports that. Use `reconcile --hash` any time
to fetch the final outcome.

**How do I see my open offers?**
`xrpl-sign --list` shows pending (unapproved) proposals. For live offers
resting on the book, cancel with `cancel --seq <offer-sequence>`.

## Destinations & tags

**Why did my payment get blocked?**
Payments only go to `(address, destination_tag)` pairs in your
`destination_allowlist` — empty by default. Add the destination
deliberately, with its tag.

**Do I really need the destination tag?**
If the destination is an exchange (or any account with `RequireDestTag`),
yes — without it your funds can be lost in their omnibus wallet. The
signer refuses untagged payments to such destinations, even failing closed
when the tag lookup itself errors.

## Philosophy

**Can the agent trade on its own?**
No. There is no autonomy, no scheduling, no market-watching, no
auto-approve. Every transaction needs a human approving its exact hash.
That's the entire point of the skill — see [[Security]].

**Which networks are supported?**
`mainnet`, `testnet`, `devnet` via `--network`. Policy default is
testnet-locked; the faucet only works on testnet/devnet.

**Something's wrong — where do I look?**
1. The signer's rejection message (it's specific).
2. `xrpl-trade reconcile --hash <hash>` for the validated outcome.
3. `~/.xrpl/audit.log` for what was actually signed.
4. [[Technical Reference]] for how the piece in question works.
