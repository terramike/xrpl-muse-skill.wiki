# Security

The honest version. This skill is *hardened*, not *magic*.

## The platform boundary

`--approve` is an **assertion**, not evidence of human approval. v0.4 is
mainnet-ready **only** when all three hold:

1. **Real user confirmation per signing.** The agent framework must require
   genuine human confirmation for each `xrpl-sign --approve` — a typed
   command in a transcript is not consent by itself.
2. **Vault-gated seed.** `XRPL_SEED` is released to the signer only on that
   genuine confirmation. The seed is never a hand-exported shell variable
   sitting in the environment.
3. **Signer behind a boundary.** The signer binary and the policy file live
   behind a vault, a separate OS identity, or a privileged signing service
   the agent cannot rewrite.

Without all three, this is a hardened **testnet** tool. The design states
this plainly because the alternative — implying the software alone makes
mainnet safe — would be a lie.

## What the skill protects against

| Threat | Mitigation |
|---|---|
| Agent goes rogue / prompt injection | Agent never sees the seed; can't sign; proposals need human `--approve` |
| Tampered proposal (edited amount, swapped side) | Approval hash covers the canonical tx binary; signer re-verifies |
| Confused-deputy buy/sell flip | Orientation derived from `TakerPays`/`TakerGets` inside the signer |
| Smuggled fields (partial payments, memos, paths) | Strict per-type field schemas |
| Fat-finger limit price | Book-deviation check vs. depth-weighted reference, fail-closed |
| Daily budget bypass via concurrency | File-locked reservations, ambiguity-safe until validated |
| Dusting / spam payments | Destination allowlist, empty by default |
| Lost funds to exchanges | `RequireDestTag` enforced, fail-closed on lookup errors |
| Stale approvals | 24h proposal TTL; bounded offer lifetimes |
| Accidental secret exposure | `0600` enforcement on all state files; seed never in envelopes/logs |

## What it does NOT protect against

- **You.** If a human approves a bad hash, the skill obeys. Review the
  ceremony output every time.
- **A compromised machine.** If the OS is owned, the seed is reachable.
  The `0600` checks catch accidents, not attackers.
- **Issuer risk.** A token's issuer can freeze or rug. `inspect-token`
  shows you the flags; it can't make a token safe.
- **Market risk.** Limit orders are not stop-losses. Prices move.

## Advisory: pre-`c3273e59` buy/sell inversion

Versions before commit `c3273e59` contained an offer-orientation bug: a
buy could be constructed with inverted `TakerGets`/`TakerPays`. It was
caught by inspecting a mainnet proposal (not by `tesSUCCESS` — submission
success alone doesn't prove direction). Lesson encoded in the test suite:
**always dry-run and verify orientation after touching offer code.**
Fixed in v0.2+; the v0.4 signer additionally derives orientation from the
transaction itself.

## Disclosure policy

Security issues: open a GitHub issue or contact the maintainer privately
for anything sensitive. Please don't file automated scanner noise —
read the [[Technical Reference]] first; most "findings" are the documented
trust model working as intended.

## Operating advice

- Start on testnet. Stay there until the ceremony is muscle memory.
- Trade from a dedicated, limited-funds wallet.
- Set spend limits you'd be comfortable explaining to a friend.
- Keep the policy file boring: small caps, short offer lifetimes,
  tight deviation bounds.
- No autonomous trading. Ever. The skill has no scheduler, no watcher,
  no auto-approve — keep it that way.
