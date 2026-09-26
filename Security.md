# Security

The skill contains substantial local safeguards. Those safeguards do not prove that the host agent cannot bypass them. The current remediation is in [draft PR #1](https://github.com/terramike/xrpl-muse-skill/pull/1), and **mainnet remains blocked pending verification of the deployed Muse boundary**.

## Muse and the credential boundary

Muse is the primary target because its secure credential vault can gate signing credentials. A safe deployment must show, in Muse itself, that genuine human confirmation is required for every operation; the vault injects the credential only for that approved operation; and the proposing agent cannot rewrite or replace the signer, its dependencies, profiles, policy, or accounting state.

The CLI's `--approve` flag is only an assertion. It does not prove that a person approved anything. `0600` permissions protect against other local users, not software running under the same user. `xrpl-trade doctor`, repository tests, and CI cannot attest the actual Muse vault behavior or deployment isolation. Until those checks are done, treat the skill as **testnet-only**.

Other bots may use read-only and proposal features, but without an independently verified secure credential and approval boundary they do not get Muse's intended mainnet protections.

## Current safeguards

- **Exact operation binding:** proposals use `xrpl-proposal/5`, binding the canonical transaction, account, network, action, profile fingerprint, and policy digest. Signing requires the full 64-character proposal hash. Profile, policy, or credential-context changes invalidate the approval.
- **Credential restrictions:** mainnet requires a named profile and vault-provided credential. Mainnet wallet creation/backup and local giveaway seed storage are refused. Testnet local credentials use separate typed files bound to network and account.
- **Strict validation:** profile and policy schemas reject unknown or invalid fields. Transaction schemas reject smuggled fields, invalid numbers, unsupported transaction types, and envelope inconsistencies before signing.
- **Ledger authorization:** the signer checks a validated ledger snapshot for an enabled master key or authorized RegularKey. NFT ownership and offer checks use validated ledger data; NFT display distinguishes issuer/minter from current seller.
- **Spend accounting:** reservations are locked and retained while transaction outcomes are ambiguous. Only validated results or proven non-inclusion with complete history coverage settle them. Corrupt state fails closed; recovery preserves source bytes and requires independently reviewed digests.
- **NFT upload approval:** stage artwork offline, review its full digest independently, then pass that exact digest to `nft-pin-and-propose --approve-stage`. Muse must bind the reviewed digest and stage ID to the approved operation; merely printing or passing a CLI digest is not proof of approval. The code checks the digest before Pinata credentials are read or uploads begin. Pinning is an external write and may leave unreferenced content if a later step fails.
- **Output and local files:** external display text is sanitized; protected files are checked for owner-only permissions. These checks do not defend against a compromised OS or a same-user process that can rewrite the program.

## Accounting recovery and migration

Never delete damaged state to get the signer running. Preserve it and reconstruct obligations using audit records and validated ledger history. `xrpl-sign recover-state` requires the source digest and a full digest for the reviewed replacement, keeps a backup, and refuses to omit known liabilities.

Use `xrpl-sign migrate-state` to move legacy accounting into a profile's stable account/network namespace. It locks source and destination, validates each entry, retains the original file, and writes an identity-bound migration receipt. It refuses an identity mismatch or unresolved migration state.

## Remaining release gate

The repository changes and Linux CI cannot verify these Muse deployment facts:

1. Every signing call is gated by genuine user confirmation of immutable operation inputs.
2. The vault releases credentials only for that approved operation and never exposes them to the proposing agent.
3. The signer, runtime dependencies, profile/policy files, and accounting state are protected from modification by the proposing agent.

Until an operator verifies these in the actual Muse environment, do not enable mainnet signing or describe the deployment as mainnet-ready. Testnet end-to-end success is not evidence of vault isolation.

## Validation

The remediation CI runs deterministic security tests on Linux. The manual faucet-only testnet suite covers payments and NFT mint/list/buy/bid/send/accept paths using temporary homes and testnet wallets. These tests use no mainnet credentials or funds and cannot substitute for Muse deployment verification.
