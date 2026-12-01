# Chain Changelogs

> Runtime-level changelogs for Polymesh chain releases, covering breaking changes, new features, and migration guidance for node operators and integrators.

These changelogs document runtime-level changes between Polymesh chain releases: new and modified extrinsics, events, errors, and storage, plus the integration impact and migration guidance for each. They are aimed at anyone building or operating against the chain API directly (node operators, exchanges, custodians, indexers) rather than only through the [Polymesh SDK](/development/tooling/sdk).

Each release covered here has its own section with a topic breakdown, since the audiences that care about a given change (an exchange parsing balance events, a validator operator, a smart contract developer) usually only need one or two of the pages.

For SDK-level changes, see the [Polymesh SDK docs](/sdk-docs/) (each SDK version has its own Changelogs section) — this section covers the chain runtime itself, which the SDK builds on top of.

## Releases

- **[v7.4 → v8.0](./v7.4-to-v8.0/)** — major release: standard-library-aligned Balances pallet, staking/validator pallet split, accounts holding native asset balances directly, `pallet-revive` smart contracts, DID-only onboarding, and a new (Testnet-only) Confidential Assets pallet.
- **[v8.0 → v8.1.3](./v8.0-to-v8.1.3/)** — minor release: native assets exposed to EVM code through precompiles — ERC-20 for fungible assets (with partial ERC-3643 and ERC-7943 coverage), ERC-721 for NFT collections, and a general-purpose runtime precompile — plus holder-level asset freezing, NFT approvals, ETH wallets as subsidy beneficiaries and MultiSig signers, a Grandpa warp-sync fix, and the validation and weight fixes of v8.1.2 and v8.1.3.

  Mainnet's first v8.1.x runtime is **v8.1.3**; v8.1.0, v8.1.1 and v8.1.2 were Testnet and Develop releases. If you already run v8.1.2, [What changed in v8.1.3](./020-v8.0-to-v8.1.3/087-v8.1.3-fixes.mdx) is the delta. From v8.1.1, read [What changed in v8.1.2](./020-v8.0-to-v8.1.3/085-v8.1.2-fixes.mdx) first.

- **[v8.1.3 → v8.2.1](./v8.1-to-v8.2.1/)** — minor release: Confidential Assets on Mainnet with DART v1.0.1, claim-gated roles, shared encryption keys, an asset-level freeze, account-bound batch proofs and account-state update events; a `WorkerModules` pallet that lets governance upgrade proof-verification modules without a node release; per-NFT freezes and full ERC-7943 support on both asset precompiles; and stricter MultiSig, settlement, agent and committee validation. Testnet Confidential Assets integrations must be rebuilt for DART v1.0.1.

  Mainnet's first v8.2.x runtime is **v8.2.1**; v8.2.0 was a Testnet and Develop release. If you already run v8.2.0, [What changed in v8.2.1](./030-v8.1-to-v8.2.1/080-v8.2.1-changes.mdx) is the delta.
