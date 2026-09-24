# Technical Reference

How the skill works under the hood. (User-facing commands: [[Command
Reference]]. Trust model: [[Security]].)

## The proposal envelope (`xrpl-proposal/3`)

`xrpl-trade` never submits. It writes a JSON envelope containing the
**complete, autofilled, unsigned transaction** plus metadata. The approval
hash covers:

- `network`, `account`, `action`, `created_at`, `policy_version`
- the **canonical XRPL binary** of the transaction
  (`xrpl.core.binarycodec.encode` — the same bytes the ledger will execute)

Approving the hash = approving those exact bytes. Anything tampered with —
including the envelope file itself — fails verification in the signer.

## Signer verification pipeline

For `xrpl-sign --hash H --approve`, in order:

1. **Envelope integrity** — parse, check format is `xrpl-proposal/3`
   (older formats rejected; rebuild with current `xrpl-trade`), verify
   the approval hash over the canonical binary.
2. **Envelope invariants** — envelope account == transaction `Account`;
   action matches transaction type; buy/sell orientation matches the real
   `TakerPays`/`TakerGets` fields; `Account`, `Fee`, `Sequence`,
   `LastLedgerSequence` present; no signature material in the proposal;
   `created_at` within bounds (rejects far-future and >24h-old proposals).
3. **Field schemas** — strict per-transaction-type allowlists. `Paths`,
   `SendMax`, `DeliverMin`, `Memos`, partial-payment flags: rejected.
4. **Numeric sanity** — NaN/Infinity rejected before any limit comparison.
5. **Derived summary** — pair, side, amounts, price are computed *from the
   transaction inside the signer*. There is no summary field to tamper with.
6. **Exact-pair enforcement** — the (base, base-issuer, quote,
   quote-issuer) tuple must match `~/.xrpl/approved.json` exactly.
   Issuers come from the transaction JSON, so a raw issuer string can't
   bypass the allowlist.
7. **Spend limits** — per-asset `{per_tx, per_day}` from `spend_limits`.
   Rolling 24h window, reservations held under a file lock so concurrent
   signers can't double-spend the daily budget. **No entry = blocked.**
8. **Book-deviation check** (offers) — limit price within
   `max_deviation_bps` of a depth-weighted reference built from up to 10
   levels *per side*. Requires both bid and ask present, funded depth ≥
   `min_book_depth` per side, spread ≤ `max_spread_bps`. Thin, one-sided,
   or wide books fail closed.
9. **Offer lifetime** — `Expiration` required, bounded by
   `max_offer_lifetime_seconds`.
10. **Destination policy** (payments) — allowlisted `(address,
    destination_tag)` only; X-address/tag conflicts rejected;
    `RequireDestTag` destinations refuse untagged payments, failing closed
    on lookup errors.
11. **Seed-address match** — the seed's derived address must equal the
    proposal account.
12. **Protected files** — policy, allowlist, state, lock, and audit files
    must be owner-only `0600`.
13. **Crash-safe submit** — sign → bind the spend reservation to the
    signed hash + `LastLedgerSequence` → append audit log → submit →
    `submit_and_wait` for the **validated** result.

## Spend reservations (ambiguity-safe)

A reservation is created at signing and stays **reserved** until the
validated ledger result proves what happened:

- validated success → reservation confirmed (counts toward the rolling day)
- proven non-inclusion (e.g. expired past `LastLedgerSequence`) → released
- unknown (crash mid-flight) → stays reserved; never double-spent, never
  released early

A startup sweep reconciles stale reservations against the ledger, so a
crash can't silently free budget that was actually spent.

## Policy schema (v3)

```jsonc
{
  "policy_version": 3,
  "network_lock": "testnet",          // or "mainnet" — the emergency brake
  "max_fee_drops": 1000,
  "spend_limits": {
    "XRP": { "per_tx": "25", "per_day": "100" },
    "RLUSD.rMxCKbEDwqr76QuheSUMdEGf4B9xJ8m5De": { "per_tx": "40", "per_day": "150" }
    // assets without an entry are BLOCKED (fail closed)
  },
  "destination_allowlist": [],        // [{address, destination_tag}] — empty = no payments
  "allowed_tx_types": ["OfferCreate", "OfferCancel", "TrustSet", "Payment"],
  "max_deviation_bps": 1000,          // 10% from book reference
  "max_spread_bps": 1000,
  "min_book_depth": "5",              // quote units per side
  "max_offer_lifetime_seconds": 86400,
  "proposal_ttl_seconds": 86400       // 24h
}
```

Asset keys are `"XRP"` or `"CURRENCY.issuer"`. RLUSD's currency code is
hex160-encoded per the 5-character rule (handled internally).

## Audit log

`~/.xrpl/audit.log` — one JSON line per signed transaction: proposal hash,
validated result, network. Never secrets. Pair it with `reconcile --hash`
to rebuild history.

## File layout

```
~/.xrpl/
  config.json        address + network (from `xrpl-trade setup`; NO seed)
  policy.json        the policy above (0600)
  approved.json      your vetted pairs
  proposals/        pending proposal envelopes (24h TTL)
  state.json        spend reservations + rolling windows (0600)
  audit.log         signed-transaction history (0600)
```

Skill layout: `bin/xrpl-trade` (proposer), `bin/xrpl-sign`
(policy-gated signer), `bin/xrpl_common.py` (envelopes, policy, allowlist,
limits), `tests/`.

## Test suite

- `tests/test_v04.py` — **78 adversarial logic tests**, no network:
  envelope tampering, orientation flips, smuggled fields, NaN/Infinity,
  limit bypasses, race-condition reservations, book-edge cases.
- `tests/test_e2e_testnet.py` — **21 end-to-end checks on testnet**:
  propose → approve → sign → persist → validated result, fully isolated in
  a temporary HOME (never touches the operator's real `~/.xrpl`).

Run: `python -m pytest tests/` from the repo root.
