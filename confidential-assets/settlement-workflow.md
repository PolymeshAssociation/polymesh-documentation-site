# Settlement Workflow

> Settlement lifecycle and transaction workflows for confidential assets

# Confidential Assets: Settlement Workflow

This page describes the lifecycle and mechanics of confidential settlements (transfers) on Polymesh. For related setup and asset flows, see [Onboarding & Accounts](/confidential-assets/onboarding-accounts) and [Asset Operations](/confidential-assets/asset-operations).

## Overview

Confidential settlement is intentionally multi-phase to align with regulated-market requirements and architectural constraints:

- **Creation (publish)**: Encrypted legs and a settlement proof are recorded; no balances change.
- **Affirmations (consent)**: Sender and receiver explicitly affirm; a mediator, if required, affirms or rejects.
- **Claim (credit)**: Receiver claims to credit value into finalized balance; counters update accordingly.

Why this design?

- **Receiver affirmation**: Mirrors institutional securities workflows where receivers must accept obligations before credit.
- **Non-interactivity**: Parties act asynchronously; senders can initiate while receivers are offline.
- **Concurrency handling**: Pending counters prevent state conflicts and make Proof of Balance workable.
- **Compliance gating**: Mediators provide prospective control when asset policy requires it.

## Roles in a Settlement

Confidential settlements involve clearly defined roles:

- **Sender:** Affirms the leg that transfers value. When affirmed, their spendable balance is debited and the pending counter increases.
- **Receiver:** Explicitly affirms acceptance of value; later claims to credit the incoming amount into the finalized balance.
- **Mediator (optional):** Active compliance participant who must affirm or reject when required by asset policy; gates execution.
- **Auditor (optional):** Passive compliance participant who can decrypt asset-specific leg details for retrospective verification; does not gate execution.

This dual model (mediators vs. auditors) provides prospective control and retrospective visibility without sacrificing on-chain confidentiality.

## Settlement Lifecycle

At a high level, a confidential transfer/settlement has three phases:

1. **Creation**: publish the encrypted legs and a settlement proof.
2. **Affirmations**: sender/receiver (and optionally mediator) record their decision.
3. **Claim/finalization**: the receiver claims and credits the value.

Why split it this way?

- Receiver affirmation is a real-world requirement for institutional securities-style transfers.
- The protocol must support asynchronous parties (senders and receivers do not need to be online at the same time).

### Lifecycle (detailed)

```mermaid
flowchart TD
    A[Create Settlement] --> B[Status: Pending]
    B --> C{Affirmations}
    C -->|Sender Affirms| D[Balance Deducted<br>Counter +1]
    C -->|Receiver Affirms| E[Counter +1]
    C -->|Mediator Affirms| F[Mediator OK]

    D & E & F --> G{All Required Affirmed?}
    G -->|No| C
    G -->|Yes| H[Settlement Executes]

    H --> I[Receiver Claims Assets<br>Counter -1]
    H --> J[Sender Updates Counter<br>Counter -1]

    I & J --> K[Finalized]

    C -->|Mediator Rejects| L[Settlement Rejected]
    C -->|Sender or Receiver<br>Reverts| L
    L --> M{Anyone Else Affirmed?}
    M -->|No| K
    M -->|Yes| N[Each Affirmed Party Reverts<br>Sender: Balance Restored<br>Counter -1]
    N --> K
```

### Core flow diagram

```mermaid
sequenceDiagram
  participant C as Settlement Creator
  participant CH as Polymesh Chain
  participant S as Sender
  participant R as Receiver
  participant M as Mediator
  participant PS as Proof Service

  Note over C,CH: Create settlement (publish only)
  C->>CH: Query asset registry (auditor/mediator keys)
  C->>CH: Query asset curve-tree root
  C->>PS: Build legs + SettlementProof(root, registry)
  PS-->>C: SettlementProof bytes
  C->>CH: createSettlement(proof)
  CH->>CH: Record pending settlement
  CH-->>C: Emit SettlementCreated event with id

  Note over S,CH: Sender discovery + affirmation
  S->>CH: Fetch settlement metadata(id) + encrypted leg
  S->>S: Try decrypt with encryption key
  S->>CH: Query account curve-tree root + leaf path
  S->>PS: SenderAffirmationProof(oldState, leafPath, leg)
  PS-->>S: SenderAffirmationProof
  S->>CH: senderAffirmation(proof)
  CH->>CH: Debit finalized
  CH->>CH: Counter +1
  CH->>CH: Update accumulator

  Note over M,CH: Mediator action (if required)
  M->>CH: Fetch encrypted leg
  M->>M: Try decrypt with encryption key
  M->>PS: MediatorProof(accept|reject)
  PS-->>M: MediatorAffirmationProof
  M->>CH: mediatorAffirmation(proof)

  Note over R,CH: Receiver discovery + affirmation
  R->>CH: Fetch encrypted leg
  R->>R: Try decrypt with encryption key
  R->>CH: Query account curve-tree root + leaf path
  R->>PS: ReceiverAffirmationProof(oldState, leafPath, leg)
  PS-->>R: ReceiverAffirmationProof
  R->>CH: receiverAffirmation(proof)

  CH-->>CH: Execute when all required parties affirmed

  Note over R,CH: Receiver claim (credit)
  R->>CH: Query updated root + leaf path
  R->>PS: ReceiverClaimProof(leafPath, leg)
  PS-->>R: ReceiverClaimProof
  R->>CH: receiverClaim(proof)
  CH->>CH: Credit finalized
  CH->>CH: Counter -1
  CH->>CH: Update accumulator

  Note over S,CH: Sender counter update (PoB helper)
  S->>CH: Query updated root + leaf path
  S->>PS: CounterUpdateProof(leafPath)
  PS-->>S: CounterUpdateProof
  S->>CH: senderUpdateCounter(proof)
  CH->>CH: Counter -1
  CH->>CH: Update accumulator

  alt Mediator rejects
    Note over S,CH: Sender revert (restore)
    S->>CH: Query updated root + leaf path
    S->>PS: SenderRevertAffirmationProof(leafPath, leg)
    PS-->>S: SenderRevertAffirmationProof
    S->>CH: senderRevertAffirmation(proof)
    CH->>CH: Restore balance
    CH->>CH: Counter -1
    CH->>CH: Update accumulator
    Note over R,CH: Receiver revert (if the receiver affirmed)
    R->>PS: ReceiverRevertAffirmationProof(leafPath, leg)
    PS-->>R: ReceiverRevertAffirmationProof
    R->>CH: receiverRevertAffirmation(proof)
    CH->>CH: Counter -1
    CH->>CH: Update accumulator
  end
```

## Creating a Settlement

A settlement is created by defining the transaction legs (sender, receiver, asset type, and value) and generating proofs that ensure both cryptographic validity and regulatory compliance. The creator (who may be a separate entity from the sender or receiver) publishes:

1. **Encrypted leg data** — Encrypted for multiple parties: the sender, receiver, and any designated auditors/mediators retrieved from the on-chain regulatory list. This enables selective visibility for compliance oversight without revealing details to the public. The leg holds one entry per auditor/mediator encryption key and one per mediator, so the number of entries is public even when the asset is hidden (see [What a hidden leg still shows](/confidential-assets#what-a-hidden-leg-still-shows)).

2. **Zero-Knowledge Settlement Proof** — A non-interactive zero-knowledge proof (NIZK) demonstrating:
   - **Ciphertext well-formedness:** All encrypted values (identities, amounts, asset types) are correctly constructed.
   - **Regulatory consistency:** The asset type and its compliance rules match the on-chain regulatory registry.
   - **Value integrity:** The transfer amount is positive and within system bounds.

By default the proof uses accumulator membership to hide which specific asset type is being transferred, maintaining unlinkability while still verifying regulatory compliance. A leg can instead reveal its asset, in which case the chain checks it against the asset's current keys and records the leg's mediators.

**Limits:** A settlement can have at most 10 legs (`SettlementTooManyLegs`). Creating a settlement for a [frozen asset](/confidential-assets/compliance-and-regulation#freezing-a-confidential-asset) fails with `AssetIsFrozen` when the leg reveals its asset. A leg that hides its asset cannot be proven against the frozen asset leaf (the chain reports `InvalidProof`), but a proof built on an asset root from before the freeze is accepted until that root expires, up to 24 hours later.

**Chain Recording:** The settlement reference is the hash of the settlement proof, so the creator knows it before submitting; a settlement whose reference already exists is refused with `SettlementAlreadyExists`. Upon validation, the chain records the settlement in a pending state. Importantly, no balances are deducted yet—the sender's funds remain spendable until they explicitly affirm the settlement. The settlement remains "in transit" awaiting affirmations from required parties (sender, receiver, and mediator if applicable), enabling asynchronous participation where parties need not be online simultaneously.

## Find and decrypt a settlement

All parties to a settlement (sender, receiver, mediator, auditor) must first discover the settlement and decrypt the relevant leg details to verify their involvement and inspect the transaction terms before taking action.

**Discovery and decryption process:**

- Fetch settlement by ID from chain (received from another party or discovered via on-chain scan), pull encrypted legs.
- Attempt decryption with your account or encryption keys (sender/receiver/mediator/auditor).
- If decryption succeeds, you are a party to this settlement; save the settlement ID or decrypted leg details locally for verification and proof generation.
- **Verify the details:** Inspect the sender, receiver, asset type, amount, and any regulatory conditions before deciding to affirm or reject.

### Verifiability and Privacy (Decrypting Leg Data)

Leg payloads are encrypted so only designated parties can read them (sender, receiver, and asset-specific mediator and auditor keys). A public registry maps assets to their mediator and auditor keys, enabling:

- **Scoped visibility:** Authorized parties can decrypt and inspect the leg details for assets they oversee.
- **Public confidentiality:** Observers cannot read private values; they only see commitments, nullifiers, and proof validity.

This design preserves privacy on the public ledger while supporting per-asset auditability and optional prospective control via mediation.

:::note

Account balances are not included in leg ciphertexts. Balances are represented as commitments and validated via zero-knowledge proofs, so even authorized decryption of a leg does not reveal a participant's overall balance.

:::

## Sender affirmation

After discovering and decrypting the settlement (see [Find and decrypt a settlement](#find-and-decrypt-a-settlement)), the sender verifies the leg details and submits an affirmation proof to commit their assets to the transfer.

**Effect on balance and counter:**

- The sender's **spendable balance is immediately reduced** by the transfer amount.
- The **pending counter increases by 1**, placing the debited amount in a pending state.
- This prevents double-spending: the same assets cannot be committed to multiple settlements until the original settlement is finalized or reverted.

**Process:**

- Preconditions: account registered on-chain; access to account keys; locally cached account-asset state.
- Build account leaf path (root + curve tree path) and prepare the decrypted leg.
- Proof service produces a **sender affirmation proof** that: (a) spends the old state, (b) debits amount, (c) emits a nullifier, (d) increments counter.
- Submit the `senderAffirmation` transaction to persist the updated state (new commitment/index).

A leg with a zero amount can also be affirmed. The balance is unchanged, but the account state moves to a fresh commitment, which is a way to refresh an account commitment without a transfer.

In the underlying construction, the sender proves membership of their old committed state in the accumulator, reveals a nullifier for the old state, and posts a new commitment reflecting the update.

## Receiver affirmation

After discovering and decrypting the settlement (see [Find and decrypt a settlement](#find-and-decrypt-a-settlement)), the receiver verifies the leg details and decides whether to affirm (accept) the incoming transfer. A receiver has no reject action: a receiver who does not affirm leaves the settlement pending, and one who has affirmed can revert before execution, which rejects the settlement (see [Receiver revert](#receiver-revert)).

**Process:**

- Preconditions: account registered on-chain; access to account keys; locally cached account-asset state, leaf path, decrypted leg.
- Proof service produces a **receiver affirmation proof** that increments the pending counter (no balance change).
- Submit the `receiverAffirmation` transaction to store the updated state.

The affirmation step records consent and increments the counter, enabling the receiver to claim the value after settlement execution.

## Mediator affirmation or rejection

After discovering and decrypting the settlement (see [Find and decrypt a settlement](#find-and-decrypt-a-settlement)), the mediator inspects the leg details and decides whether to affirm (permit) or reject the settlement based on regulatory policy.

- Uses the mediator's account key and, in a leg that hides its asset, its encryption key. No account balance state is involved.
- Proof service produces a **mediator affirmation proof** with `accept=true` (approve) or `accept=false` (reject).
- Submit `mediatorAffirmation`. A rejection rejects the whole settlement; every sender and receiver that had already affirmed must then revert before it is finalized.

Until mediation is complete, the settlement remains pending.

## Receiver claim

After the settlement has been executed (all required parties have affirmed), the receiver submits a **claim** proof that credits the incoming value into their finalized balance and reduces the pending counter.

- Inputs: updated leaf path, decrypted leg, account state.
- Proof service generates the **claim proof** to credit the incoming amount and decrement the counter.
- Submit `receiverClaim`; persist new state.

This separation is important: it allows regulated "accept/reject first, credit later" semantics.

## Sender counter update

- After execution, sender can generate a **counter update proof** to decrement the counter (no balance change) and make future PoB proofs cheaper.
- Submit `senderUpdateCounter`; persist new state.

## Sender revert

- A sender who has affirmed can generate a **sender revert proof** to restore the debited amount and decrement the counter, while the settlement is `Rejected` or still `Pending`.
- Submit `senderRevertAffirmation`; persist new state.
- Reverting while the settlement is `Pending` rejects the settlement. After execution a revert fails with `SettlementAlreadyExecuted`.

## Receiver revert

- A receiver who has affirmed can generate a **receiver revert proof** to decrement the counter (no balance change), while the settlement is `Rejected` or still `Pending`.
- Submit `receiverRevertAffirmation`; persist new state.
- Reverting while the settlement is `Pending` rejects the settlement. After execution a revert fails with `SettlementAlreadyExecuted`.

## Counter mechanics (PoB relevance)

- Affirmations add to the pending counter; claims/reverts/counter-updates subtract from it.
- Lower counters shrink the footprint of later Proof of Balance proofs by reducing pending legs that must be referenced.

### Counter System Summary (Impact by Role)

| Role         | Action                         | Impact on Balance | Impact on Counter |
| ------------ | ------------------------------ | ----------------- | ----------------- |
| **Sender**   | Affirm                         | −Amount           | +1                |
| **Sender**   | Revert (after affirming)       | +Amount           | −1                |
| **Sender**   | Update Counter (after execute) | —                 | −1                |
| **Receiver** | Affirm                         | —                 | +1                |
| **Receiver** | Revert (after affirming)       | —                 | −1                |
| **Receiver** | Claim Assets (after execute)   | +Amount           | −1                |
| **Mediator** | Affirm or Reject               | —                 | —                 |

Counters make PoB proofs accountable to pending obligations while keeping transaction history private.

## Reversion and counter update

These operations maintain flexibility and efficiency: reversion lets senders and receivers undo their affirmations of rejected or pending settlements, and returns the sender's funds (see [Sender revert](#sender-revert) and [Receiver revert](#receiver-revert)), while counter updates finalize completed legs one at a time and keep the counter low (see [Sender counter update](#sender-counter-update)).

## Querying On-Chain Settlement Information

Applications and authorized participants can inspect settlement state via chain queries. Typical queries include:

- **Settlement state:** Returns the current status (`Pending`, `Executed`, `Rejected` or `Finalized`) for a given settlement reference.
- **Encrypted legs:** Returns the encrypted leg payloads by index; only authorized keys can decrypt.
- **Memo:** Returns any optional memo attached to the settlement.
- **Pending affirmations:** Returns how many affirmations are still required before execution.
- **Pending finalizations:** Returns how many post-execution steps (claims or counter updates) remain before finalization.

These queries enable UIs and services to track lifecycle progression without revealing confidential values.

To follow account state rather than settlements, index the `AccountStateUpdated` and `FeeAccountStateUpdated` events. Each one is emitted for every new leaf in the account or fee-account curve tree, with the leaf index, the new commitment and an `update_action` that names the operation (registration, mint, sender or receiver affirmation, counter update, claim, revert, instant affirmation, fee top-up or fee payment). Actions that consume an earlier state include its nullifier. They replace the deprecated `AccountStateLeafInserted` and `FeeAccountStateLeafInserted` events, which are still emitted.

:::note Finalized settlements are pruned
Once a settlement is finalized only its `Finalized` status is kept, permanently, so the settlement proof cannot be replayed. Its encrypted legs, memo, affirmation status and counters are removed. Read or store anything you need before finalization. Rejected settlements are also finalized and pruned once their pending steps (sender and receiver reverts) are complete.
:::

## Batchability and Multi-Party Transactions (MPT)

Polymesh Confidential Assets let several proofs be submitted in one transaction. Each proof in a batch is still a separate proof with its own nullifier and accumulator membership proof, so batching reduces the number of transactions, not the proving work.

### Supported batching patterns

- **Settlement with affirmations (`batchedSettlement`):**

  - Creates a settlement and, optionally, includes sender and receiver affirmation proofs for its legs in the same transaction.

- **Mixed proof batches (`submitBatchedProofs`):**

  - Carries up to 10 proofs (`MaxBatchedProofs`; more fail with `TooManyProofs`). Each can be a settlement creation, a sender, receiver or mediator affirmation, a sender counter update, a sender or receiver revert, a receiver claim, an instant settlement, or an instant sender or receiver affirmation.
  - The batch is atomic: if any proof fails, the whole call fails.

- **Atomic instant settlements (`executeInstantSettlement`):**

  - One proof creates a settlement and carries, for every leg, an instant sender affirmation, an instant receiver affirmation and an accepting affirmation from each of the leg's mediators. The settlement must be finalized in the same call.
  - This creates and fully affirms a settlement in one transaction, assuming off-chain coordination of commitments.
  - Unlike the normal multi-phase flow, instant settlements update balances for both parties without changing counters (sender balance decreases, receiver balance increases, both counters remain unchanged as the complete settlement executes in a single transaction).
  - The standalone `instantSenderAffirmation` and `instantReceiverAffirmation` calls can be used only for the last pending affirmation of a settlement; otherwise they fail with `NotLastPendingAffirmation`.

:::note Protocol design features not available on-chain
The protocol design also describes multi-leg account state transitions: one sender proof that debits several legs in a single state transition, one receiver proof that affirms several incoming legs, aggregated reversions, and batched counter updates and pending-balance updates (PBU) that share one membership proof. These are **not available** on-chain. On-chain, every affirmation, claim, revert and counter-update proof covers exactly one leg.
:::

### Important properties

- **Independent leg tracking:** Each leg's per-party affirmation status (sender affirmed, receiver affirmed, mediator decision, etc.) is tracked independently on-chain. This granular tracking allows the system to record which parties have acted on each leg. However, if any leg in a settlement is rejected (e.g., by a mediator), the entire settlement is rejected. Whether remaining legs can be reversed or claimed depends on the settlement's overall status.
- **Per-party decryption responsibilities:** Batching does not compromise participant privacy. Each receiver must still independently discover and decrypt only the legs intended for them using their unique encryption key; unauthorized parties cannot see other participants' leg details even within a batch.
- **Fewer transactions, same proofs:** Batching reduces the number of transactions submitted. Each action in a batch keeps its own proof, nullifier and accumulator membership proof, so proving work is not shared between actions.

## Operational considerations for batching

Batching improves efficiency but introduces practical nuances you should account for:

- **Concurrency safety:**

  - Only the holder of an account's secret key can produce a proof that updates its state, but any signed account can submit that proof: the owner, another party to the settlement, or a relayer. The signer does not need to be a party. The exceptions are `registerAccounts`, `registerAccountAssets`, `mintAsset`, `registerFeeAccounts` and `topupFeeAccounts`, which must be signed by a key of the identity that owns the account (for minting, the asset's issuer).
  - Another user's settlement cannot invalidate your pending proof (e.g., your receiver affirmation proof), because each account-asset state changes only through proofs made with that account's secret key.
  - The chain stores a window of recent accumulator roots so a proof against a slightly older root remains valid during broadcast, improving reliability with relayers and enabling asynchronous multi-party affirmations.

- **Linkability trade-off:**

  - Proofs submitted in one transaction are visibly submitted together, by the same signer, which links them (amounts and identities remain hidden).
  - If maximum privacy is required, submit them separately; if cost and simplicity are the priority, batch them.

- **Batches are bound to their submitter:**

  - Every proof submitted through `batchedSettlement`, `submitBatchedProofs` or `executeInstantSettlement`, including nested settlement, instant-settlement and affirmation proofs, must be generated with a context derived from the account that will sign the transaction: the SCALE encoding of `(b"polymesh/dart/submission/v1", 2u8, signer_account_id)`, available in Rust as `pallet_confidential_assets::non_relayer_batch_proof_context`. Proofs built without it fail with `InvalidProof`.
  - Another account therefore cannot submit your batch, or lift a proof out of it and submit it on its own. Relayer batches are bound to the fee payment instead (see [Anonymous Fees](/confidential-assets/anonymous-fees#relayer-submission-rules)). Direct, non-batched calls such as `createSettlement` or `senderAffirmation` use no context.

- **Fee proof priority (relayer flow):**

  - The fee proof is verified first. If it fails, the transaction is rejected immediately, preventing unfunded, complex batches from consuming resources.

- **Integrity of batched proofs:**
  - Each proof in a batch is verified as it would be on its own, with the batch's submission context.
