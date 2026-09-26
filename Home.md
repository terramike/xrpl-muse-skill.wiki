# xrpl-muse-skill

Trade and manage NFTs on the XRP Ledger through a strict **propose → review → sign** flow. The current security remediation is being reviewed in [draft PR #1](https://github.com/terramike/xrpl-muse-skill/pull/1); it is not a released version.

`xrpl-trade` builds proposals and never signs. `xrpl-sign` verifies the proposal, checks the policy, and signs only with an exact full-hash approval. The command-line flag `--approve` is not proof of human approval; Muse must enforce genuine confirmation and gate credentials in the deployed runtime.

## Current security work

The v0.8 remediation branch adds named account/network profiles, profile and policy digest binding in `xrpl-proposal/5`, strict profile/policy validation, and full 64-character approval hashes. Mainnet wallet provisioning, backup, and giveaway credentials are vault-only. Local testnet credentials are separately stored, network-tagged, and identity-checked.

Other fixes include fail-closed accounting recovery and migration, ambiguity-safe transaction reservations, validated ledger checks for NFT operations and RegularKey authorization, sanitized external display text, and an independently reviewed stage digest before NFT upload credentials or Pinata are accessed. See [[Security]] and [[Technical Reference]] for details.

The branch also adds `xrpl-trade doctor` for local diagnostics and updates installer packaging and security documentation. The actual Muse vault boundary and deployed signer/dependency protection remain **unverified**, so mainnet release stays blocked until those properties are checked in Muse itself.

## Start here

- New to the skill? Start with [[User Guide]] and use testnet first.
- Need an operation? See [[Command Reference]] or [[Command Overview]].
- Want copyable examples? See [[Prompt Library]].
- Security posture and known limitations: [[Security]].
- Technical formats, state, and recovery: [[Technical Reference]].
- Troubleshooting: [[FAQ]].

## Testnet quickstart

```bash
git clone https://github.com/terramike/xrpl-muse-skill.git
cd xrpl-muse-skill
./install.sh
xrpl-trade setup
xrpl-sign init-policy
xrpl-trade faucet --network testnet
```

Review the entire proposal ceremony before approving its exact **full 64-character hash**. Do not paste a seed into chat or a shell. Do not use mainnet until Muse's real confirmation, vault injection, and protected signer deployment have been verified.

## Muse focus

Muse is the primary target because its secure credential vault can provide the intended credential boundary. Other agents may run read-only and proposal commands, but they do not inherit that security; each other runtime would need its own independently verified vault and approval boundary before any mainnet use.

*The remediation branch is under review; mainnet readiness is not claimed.*
