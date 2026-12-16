# Compliance & Regulation

> Auditors, mediators, PoB, and operational controls

# Compliance & Regulation in Confidential Assets

Polymesh Confidential Assets are designed for regulated assets. Instead of treating compliance as an afterthought, they introduce **asset-specific access hooks** that can support retrospective audit and prospective control while keeping the public ledger confidential.

## Roles

| Feature                  | Auditors                                                                                                      | Mediators                                                                       |
| ------------------------ | ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| **Role in Lifecycle**    | Passive compliance entities, named publicly per asset.                                                        | Active participants in the transaction lifecycle, named publicly per asset.     |
| **Function**             | Can decrypt and inspect encrypted transaction details for a specific asset type (retrospective auditability). | Must explicitly affirm or reject transfers when required (prospective control). |
| **Impact on Settlement** | Do not delay settlement; enable post-facto checks.                                                            | Settlement remains pending until affirmed/rejected.                             |

Notes:

- **Asset-specific:** Auditors/mediators are designated per asset type.
- **Public keys:** Each asset's auditor and mediator keys are published on-chain (in the `AssetCreated` and `AssetUpdated` events and in chain storage), and each key is mapped to the identity that registered it. Mediator decisions are public events. In a leg that hides its asset, observers cannot tell which auditor or mediator keys were used, but they can count them; see [What a hidden leg still shows](/confidential-assets#what-a-hidden-leg-still-shows).
- **Scoped visibility:** They decrypt encrypted payloads for the assets they are assigned to.
- **Key-privacy requirement:** Polymesh publishes an on-chain record mapping asset types to their auditor/mediator keys. If ciphertexts revealed which key was used, an observer could identify the asset type. The protocol therefore requires encryption schemes that hide both the message and which key was used (key-privacy), preventing asset-type leakage while keeping transaction amounts confidential. It does not hide the number of keys, so a leg's shape still narrows its asset to those with the same number of encryption keys and mediators.

## Role gating

Governance (Root) can require a claim before an identity takes one of three roles. Each requirement is a claim (type, scope and value) and a list of up to 2 trusted claim issuers; an identity meets it while it holds a matching, unexpired claim from one of them.

| Role           | Checked when                                                                                                            |
| -------------- | ----------------------------------------------------------------------------------------------------------------------- |
| `AssetCreator` | The issuer creates a confidential asset                                                                                 |
| `Auditor`      | An asset is created or its keys are updated (for the identity owning each auditor key), and a shared key is distributed |
| `Mediator`     | An asset is created or its keys are updated (for the identity owning each mediator account)                             |

- `confidentialAssets::set_required_claim(role, claim, trusted_issuers)` sets a requirement, and `remove_required_claim(role)` removes it. With no requirement a role is open to everyone; with an **empty** issuer list it is closed to everyone.
- If no `Mediator` requirement is set, mediators must meet the `Auditor` requirement.
- An identity that fails a check gets `MissingRequiredClaim`.

The roles are configured per network:

| Network            | Roles                                                                                                                                                                                       |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Mainnet            | Gated by the default claim, `KnowYourCustomer` scoped to `Custom("DART:<Role>")`, trusting the identity `0x0500000000000000000000000000000000000000000000000000000000000000` as the issuer. |
| Testnet            | Open. Governance removes the requirements, so anyone can create assets and act as an auditor or mediator for experimentation.                                                               |
| Development chains | Gated by the default claim, trusting the first Governance Council member as the issuer.                                                                                                     |

To get a role on each network, see [Role Access by Network](/confidential-assets/role-access).

### Shared auditor and mediator keys

`confidentialAssets::distribute_encryption_key` registers a new encryption key to the caller and proves that its secret has been encrypted to up to 5 recipient encryption keys, so several parties can hold one auditor or mediator key. The caller and every recipient must meet the `Auditor` requirement, and each key can only be distributed once. A mediator's encryption key must be the mediator account's own key, or a shared key distributed to it.

## Receiver Affirmation

Receivers explicitly accept incoming assets before the incoming value becomes spendable. A receiver who does not affirm leaves the settlement pending; one who has affirmed can revert before execution, which rejects the settlement.

Why this matters:

- It matches how regulated transfers often work: the receiver may assume legal/tax obligations.
- It prevents “forced delivery” of assets.
- It implies **multi-step settlement**: you need at least a sender-side action and a receiver-side action before a transfer is fully finalized.

## Proof of Balance (PoB)

:::note Implementation Status
Proof of Balance is **not yet available**: the chain has no Proof of Balance call. The counters and counter-update transactions it relies on are live.
:::

Proof of balance (PoB) lets a verifier ask: “What is your balance for asset X?” without requiring the prover to reveal their full transaction history.

PoB is needed because receiver affirmation creates _in-between_ states: balances may be split between a finalized balance and pending legs.

### Approach 1: Auditor-assisted

- Prover reveals (and proves) finalized balance and pending counter to the asset's auditor.
- Prover points to relevant legs; auditor decrypts those legs (for that asset) and checks totals.

### Approach 2: Generic PoB

Allows proving balance to any verifier without auditor decryption.

- If all finalized + pending legs are referenced, the verifier can link those legs together.
- Counter-update transactions reduce counters associated with finalized legs so PoB can reference fewer historical items and leak less linkage.

## Operational Controls

### Freezing a confidential asset

`confidentialAssets::set_asset_frozen(asset_id, frozen)` freezes or unfreezes a whole confidential asset. The asset's issuer or Root can call it; Root takes precedence, so an issuer cannot lift or replace a Root freeze (`AssetFrozenByRoot`).

A freeze stops **new settlements** of the asset: creating a settlement or instant settlement with a leg that reveals the asset fails with `AssetIsFrozen`. A settlement proof that hides the asset cannot use the frozen asset leaf, and a proof built on a post-freeze root fails with `InvalidProof`, although proofs against an asset root from before the freeze remain usable until that root expires, up to 24 hours later. Settlements created before the freeze can still complete, and the issuer can still mint, register accounts and update keys.

:::note Future Features

The following operational controls are planned for future releases and are not currently implemented in Polymesh Confidential Assets.

:::

### Account freezing

Prevent further updates (or gate them) for an account/asset context in exceptional cases by proving the targeted account state without revealing its private values.

### Forced transfer (clawback / key loss recovery)

Support policy-driven recovery flows:

- **Key loss recovery:** re-encrypt value under a newly generated key.
- **Clawback:** enable issuer-controlled recovery flows under policy.
