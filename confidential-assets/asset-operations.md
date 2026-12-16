# Asset Operations

> Create confidential assets, register accounts, and mint balances with a proof service

This page explains how to create a confidential asset, register confidential accounts for that asset, and mint balances.

What you can do here:

- Create a confidential asset with issuer-embedded compliance hooks (auditors and/or mediators)
- Register confidential accounts for that asset (asset-specific state commitments)
- Mint supply while keeping prior balances private

## Prerequisites

- A Polymesh DID and signing key to submit transactions
- A proof service (e.g., WASM library or remote prover) with your confidential account and encryption keys loaded
- The auditor encryption keys and mediator accounts the asset will use (at least one of either)
- The claims governance requires for each role: the `AssetCreator` claim on the issuer's DID, the `Auditor` claim on each auditor key's DID, and the `Mediator` (or, if none is set, `Auditor`) claim on each mediator's DID. On Mainnet the claims come from the trusted issuer named there. See [Role Access by Network](/confidential-assets/role-access)

## 1) Create a confidential asset

Define the asset and its compliance configuration, then publish it on-chain.

- Capture asset details (name, symbol, decimals, optional metadata).
- Assign compliance participants: auditors for retrospective visibility and/or mediators for prospective control. Each auditor is an encryption public key. Each mediator is a registered confidential account (its account public key) paired with an encryption public key.
- An asset needs at least one auditor or mediator (`NoAuditorsOrMediators`) and can have at most two in total, counting auditors and mediators together. The valid combinations are one or two auditors, one or two mediators, or one of each; anything larger fails with `AssetStateInvalid`.
- Submit `createAsset` with the name, symbol, decimals, mediators, auditors and optional data. No proof is needed.
- On success, the chain emits `AssetCreated` with the new asset ID and records the issuer → asset → compliance keys mapping for future lookups.

Outcomes:

- Asset exists on-chain with its compliance hooks baked in.
- The asset's details are public: the issuer's identity, the name, symbol, decimals and data, and the auditor and mediator keys. No balances or future transactions are revealed.

## 2) Register your account for the asset

Confidential accounts are asset-specific: the same key can register many assets, but each asset gets its own state commitment. This keeps proving scoped to the asset you are using.

- Prerequisites: your confidential account is registered on-chain and confidential account keys are available to the proof service.
- Generate a **register-account-asset proof** that proves ownership of the account keys and initializes a zero balance for the chosen asset.
- Submit `registerAccountAssets` with the proof. The call returns nothing; read the new leaf index and commitment from the `AccountStateUpdated` event, build the leaf path from the account curve tree, and cache both locally.

Outcomes:

- The account is linked to the asset. The asset registration of the confidential account is publicly visible.
- A zero-balance commitment for that asset is inserted into the curve-tree accumulator; nothing about balances is revealed.

## 3) Mint supply (issuer only)

Minting increases supply for the issuer while keeping prior balances confidential.

- Prerequisites: issuer's account-asset state and leaf path available to the proof service.
- Produce a **minting proof**: spend the old state, reveal a nullifier for it, and create a new state commitment with the increased balance.
- Submit `mintAsset` with the proof; persist the updated state and leaf path for future actions.

Outcomes:

- Minting is public: the `AssetMinted` event publishes the asset, the minted amount, the new total supply and the issuer's confidential account public key.
- The issuer's new confidential balance is committed on-chain, and the spent state is prevented from reuse via its nullifier. The issuer's balance before the mint stays hidden.

## 4) Update auditor and mediator keys (issuer only)

The issuer can replace an asset's auditor and mediator key sets with `updateAssetKeys`. The same registration and role-claim checks as asset creation apply. The asset's leaf is rewritten and `AssetStateLeafUpdated` is emitted.

- Settlements created before the update keep the keys they were created with.
- A settlement leg that reveals its asset is checked against the asset's current keys.
- A settlement leg that hides its asset is proven against an asset root, so a proof built on a root from before the update stays valid until that root expires, up to 24 hours later.

## 5) Freeze the asset (issuer or governance)

`setAssetFrozen` stops new settlements of the asset without affecting settlements already in progress, minting, registration or key updates. See [Freezing a confidential asset](/confidential-assets/compliance-and-regulation#freezing-a-confidential-asset).

## Operational tips

- Keep encrypted backups of account-asset state (commitments, leaf paths, counters) after each successful transaction.
- When using a remote proof service, encrypt seeds/state in transit and at rest.
