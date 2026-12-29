# SubQuery v20.0.0 - Schema Changes

> Reference of every GraphQL schema change in the Polymesh SubQuery indexer from v19.7.1 to v20.0.0 - removed, renamed and new entities, field changes per entity, enum changes and renamed collections.

This page lists every change to the GraphQL schema between v19.7.1 and v20.0.0. For worked examples, see [Query Migration](./040-query-migration.mdx). For values that keep their field but change meaning, see [Data Changes](./050-data-changes.mdx).

## How relation changes appear in GraphQL

Many columns that held an id as a plain string are now relations. In the generated API, a relation field `x` returns the related entity, and its id is exposed as the scalar `xId`. Whether a query breaks depends on the column's name:

- **A column that was already named `…Id` keeps working.** `Leg.assetId`, `Authorization.toId`, `Sto.raisingAssetId`, `TransferComplianceExemption.exemptedEntityId` and `AssetMandatoryMediator.identityId` are still there as scalars. The relation (`asset`, `to`, `raisingAsset`, `exemptedEntity`, `identity`) is new.
- **A column that wasn't named `…Id` now returns an object.** For example `Leg.from`, `Identity.primaryAccount`, `TrustedClaimIssuer.issuer` and `AssetTransaction.fromAccount`. Select and filter on `fromId`, `primaryAccountId`, `issuerId` or `fromAccountId`, or select fields through the relation: `from { did }`.

## Changes to every entity

| Removed | Replacement |
| --- | --- |
| `createdBlock`, `updatedBlock` | `createdEvent { block { … } }`, `updatedEvent { block { … } }`. Append-only entities have `createdEvent` only. |
| `datetime`, where an entity copied it | `createdEvent { block { datetime } }`. `StakingEvent` keeps its `datetime`. |
| `eventIdx`, where an entity copied it | `createdEvent { eventIdx }` |
| `extrinsicIdx`, where an entity copied it | `createdEvent { extrinsic { extrinsicIdx } }` |
| `orderBy: CREATED_BLOCK_ID_*` | `orderBy: CREATED_EVENT_ID_*`. Event ids are zero-padded `block/eventIdx`, so they sort chronologically. |
| `Block.<entities>ByCreatedBlockId`, `Block.<entities>ByUpdatedBlockId` | Filter the entity through its event, for example `assets(filter: { createdEvent: { block: { blockId: { equalTo: 123 } } } })`. `Block.id` is the zero-padded block number, so filter on the numeric `blockId`. |

Every entity that is updated in place now has both `createdEvent` and `updatedEvent`. Rows written before block 1, and rows seeded at a later start block, link to a synthetic `Event` with module `seeding` and event `Seeded`.

## Removed entities

| Entity | Replacement |
| --- | --- |
| `PolyxTransaction` | `PolyxEntry`: one signed entry per account side of each movement. Running balances are in `AccountBalance`. |
| `PortfolioMovement` | `AssetTransaction` with `isInternalTransfer: { equalTo: true }`. Fungible and NFT movements differ in which of `amount` and `nftIds` is null. |
| `NftHolder` | `AssetHolder` (per identity, with `nftCount`) and `Nft` (one row per token, linked to its `holding`) |
| `AccountHistory` | `IdentityKey`: each key's membership of an identity over a block range |
| `Permissions` | `IdentityKey.permissions` for the interval. A key's current permissions are on its active `IdentityKey` row (`validToBlockId` is null). |
| `ChildIdentity` | None. Child identities are retired at the v8 boundary. |
| `ClaimScope` | `Claim.scope`, filtered with `{ contains: … }` |
| `TransferManager` | `TransferCompliance`. 5.0's transfer managers are recorded as transfer conditions. |
| `AssetPreApproval` | `InstructionAffirmation.isAutomaticallyAffirmed` for what an instruction did. Whether a receiver must affirm is the runtime API `settlementApi.getReceiverAffirmationRequirement(receiver, assetId)`, and a pre-approval alone is the chain storage `asset.preApprovedAsset(did, assetId)`. |
| `EvmAccountMapping` | `accounts(filter: { evmAddress: { equalTo: $h160 } })`. Whether an address is mapped is the chain storage `revive.originalAccount(h160)`. |
| `AgentGroupMembership` | `AssetAgent.groupType` and `customGroup`. `AgentGroup.members` now lists `AssetAgent` rows, so read `identityId` where you read `member`. |
| `FoundType`, `Debug` | None. Internal entities. |
| `MediatorKey` (type) | `ConfidentialAssetMediator` for the accounts and `ConfidentialAssetEncryptionKey` for the keys. Which key a mediator was paired with is no longer recorded. |
| `BridgeTx` (type) | The `handle_bridge_tx` call in `MultiSigProposal.params.proposals` |

## Renamed entities

| v19.7.1 | v20.0.0 | Notes |
| --- | --- | --- |
| `TickerExternalAgent` | `AssetAgent` | `caller` is renamed `identity`. Filter on `identityId`, not `callerId`. `groupType` and `customGroup` added: the group the agent is in now. |
| `TickerExternalAgentHistory` | `AssetAgentHistory` | `type` is the `AgentHistoryType` enum instead of a string. No `updatedEvent`. |
| `TickerExternalAgentAction` | `AssetAgentAction` | `caller` keeps its name. `eventId` names the action, which can differ from the `eventId` of its `createdEvent`. See [Agent actions](./050-data-changes.mdx#agent-actions). |

The collection queries follow: `tickerExternalAgents`, `tickerExternalAgentHistories` and `tickerExternalAgentActions` become `assetAgents`, `assetAgentHistories` and `assetAgentActions`.

## New entities

| Entity | What it records |
| --- | --- |
| `PolyxEntry` | One row per account side of each POLYX movement: signed `amount`, `amountAbs`, `pool` (`Free` or `Reserved`), `kind`, `direction`, the counterparty, and the account's free, reserved and frozen balances after it. Entries of one movement share `movementId`. |
| `AccountBalance` | Each account's current POLYX balance (`free`, `reserved`, `frozen`, `total`, `transferable`, `bonded`), its locks and holds, and lifetime totals. Keyed by address. Query at a past block with `blockHeight`. |
| `IdentityKey` | A key's membership of an identity: `role` (`PrimaryKey` or `SecondaryKey`), `permissions`, `validFromBlock`, `validToBlock`, and why it started and ended |
| `Holding` | One holder's balance of one asset, at portfolio level or, for v8 account-level holders, account level (`holderKind`). Includes `frozen` and `nftCount`. |
| `Nft` | One row per NFT, with its current `holding`, approvals, and the events that minted and burned it |
| `NftApproval`, `NftOperatorApproval` | v8 per-token and per-collection NFT approvals |
| `AssetAllowance` | v8 ERC-20-style spending allowances between accounts |
| `AssetAgent`, `AssetAgentHistory`, `AssetAgentAction` | Renamed from `TickerExternalAgent*` (see above) |
| `MetadataKey` | Every metadata key with its definition: `scope` (`Global` or `Local`), `keyId`, `name`, `url`, `description` and `typeDef`, and the `asset` a local key belongs to. The id is `Global/<keyId>` or `<assetId>/Local/<keyId>`. |
| `AssetMetadata` | An asset's own value for a metadata `key`, with its lock and expiry. A key that the asset has set nothing for has no row here, only its `MetadataKey`. |
| `NftCollectionKey` | Each metadata key that every token of an NFT collection is minted with a value for |
| `NftMetadata` | Each token's value for one of its collection's keys, such as its image or a trait. It stays after the token is burned. |
| `CustomAssetType` | Registered custom asset types: id and name |
| `CorporateAction` | Corporate actions, with record date, targets, default withholding tax and per-identity tax overrides |
| `CorporateBallot`, `CorporateBallotVote` | Shareholder ballots and their votes |
| `Checkpoint`, `CheckpointSchedule` | Asset checkpoints, and the schedules that create them |
| `Era`, `ValidatorEra` | Staking eras, and each elected validator's stake, commission, blocked flag and points per era |
| `Slash` | A stash slashed, placed against its offending validator and era |
| `Subsidy` | Relayer subsidies (paying keys before v8), with the allowance remaining after the fees they paid |
| `ConfidentialAssetEncryptionKey` | Each key that a confidential asset's new legs are encrypted to. Auditors' and mediators' keys are one set, as the chain holds them. |
| `ConfidentialAssetMediator` | Each confidential account whose affirmation the asset's new legs need |
| `ConfidentialSharedKeyRecipient` | Each encryption key that a shared key was distributed to, from chain v8.2 |
| `ConfidentialAccountStateUpdate` | Each new confidential account state from chain v8.2.1: the action that produced it, the nullifier it spent, its curve tree leaf, and its settlement leg where it has one. Registrations and mints also name the account and asset. |
| `ChainUpgrade` | Each runtime upgrade the index saw, one row per spec version |
| `IndexOrigin` | The single row `origin`: start block, its hash and runtime, and which fields depend on history before it. See [seeded starts](./020-running-the-indexer.mdx#from-a-later-block-seeded-start). |
| `IndexerAnomaly` | Something the indexer could not read or reconcile, with its kind, event and detail |

## Field changes on existing entities

The table leaves out the changes to every entity listed [above](#changes-to-every-entity), and new collections, which are listed [below](#new-collections). "Relation" means the field returns an entity. Its id is the scalar `…Id`. See [How relation changes appear in GraphQL](#how-relation-changes-appear-in-graphql).

| Entity | Change |
| --- | --- |
| `Account` | `permissions` removed: read the active `IdentityKey`'s `permissions`. `eventId` removed. `keyRole` added (`PrimaryKey`, `SecondaryKey`, `MultiSigSigner`, `Unlinked`). |
| `AgentGroup` | `asset` relation added. `members` lists `AssetAgent` rows. |
| `Asset` | `isUniquenessRequired` removed. `assetId`, `holderCount`, `nftCollectionId` and `customType` added. `holderCount` counts NFT collection holders too. `nftCollectionId` is the chain's id of the asset's NFT collection. `customType` is null for a built-in type. |
| `AssetHolder` | `nftCount` added. `AssetHolder` is now the per-identity total for fungible and NFT assets alike. |
| `AssetMandatoryMediator` | `identity` relation added (`identityId` unchanged). `addedBy` is nullable. |
| `AssetTransaction` | `fromAccount` and `toAccount` are `Account` relations: read `fromAccountId` and `toAccountId`. `isInternalTransfer`, `memo` and `address` added, absorbing `PortfolioMovement`. A scheduled transaction, which had a null `extrinsicIdx`, now has a null `createdEvent { extrinsic }`. |
| `Authorization` | `to` (`Identity`) and `toAccount` (`Account`) relations. `toId` unchanged. `toKey` removed: a key's authorization is `toAccountId`, an SS58 address. |
| `BridgeEvent` | `recipient` is an `Account` relation: read `recipientId`. `amount` is in base units, not whole POLYX: see [Data Changes](./050-data-changes.mdx#polyx). |
| `Claim` | `updatedEvent` added. The id includes the issuer. See [Data Changes](./050-data-changes.mdx#claims). |
| `ConfidentialAccount` | `account` renamed `publicKey`. `encryptionKey` is a relation: read `encryptionKeyId`. |
| `ConfidentialAccountAsset` | `identity`, `counter` and `initialUpdate` added. `counter` and `initialUpdate` are set for registrations from chain v8.2.1. |
| `ConfidentialAsset` | `auditors` removed: read `encryptionKeys { nodes { encryptionKeyId } }`, which holds the mediators' keys too. `mediators` is now a collection: read `mediators { nodes { accountId } }`. |
| `ConfidentialSettlement` | `assetRootBlock` is nullable |
| `Distribution` | `corporateAction` relation added. `payments` lists its payments. |
| `DistributionPayment` | `eventId` removed |
| `Event` | `attributesTxt`, `eventArg_0`–`eventArg_3`, `claimType`, `claimScope`, `claimIssuer`, `claimExpiry`, `corporateActionTicker`, `fundraiserOfferingAsset` and `transferTo` removed. `args` and `refs` added. See [Data Changes](./050-data-changes.mdx#event-and-call-arguments). |
| `EvmTransaction` | `fromAddress` removed: `fromAccount` is an `Account` relation, so read `fromAccountId`. `revertReason` is an object, `{ errorType, details }`, not JSON text. |
| `Extrinsic` | `paramsTxt` removed. `args`, `batchFailed` and `events` added. |
| `FundraiserTierJson` | `price`, `remaining` and `total` are decimal strings (`"123"`, not `"123n"`) |
| `Identity` | `primaryAccount` is an `Account` relation: read `primaryAccountId`. `secondaryAccounts`, `heldNfts`, `children` and `eventId` removed. |
| `Instruction` | `endBlock` and `endAfterBlock` are `BigInt`, returned as strings. `legCount`, `rejectedBy` and `rejectedBySigner` added |
| `InstructionAffirmation` | `identity` and `account` are relations: read `identityId` and `accountId`. `portfolios` removed: one row per holder, with `portfolioId` or `accountId`. `affirmedBy` and `signer` added. |
| `InstructionEvent` | `identity`, `portfolio` and `account` are relations: read `identityId`, `portfolioId` and `accountId`. `signer` added. |
| `InstructionParty` | `identity` is a relation: read `identityId`. `portfolios` removed. |
| `Investment` | `sto` relation, so `stoId` is the offering's id (`asset/number`) instead of its number. `offeringAsset` and `raisingAsset` relations (`offeringAssetId`, `raisingAssetId` unchanged). `raisingAsset` is null for an off-chain raising asset. |
| `Leg` | `asset` is a relation and nullable: `assetId` is null for an off-chain leg, whose ticker is in `ticker`. `from` and `to` are `Identity` relations: read `fromId` and `toId`. `fromAccount`, `toAccount`, `fromPortfolio` and `toPortfolio` are relations: read their `…Id`. |
| `MultiSig` | `address` removed: `account` is an `Account` relation, so read `accountId`. `creator` and `creatorAccount` are nullable. |
| `MultiSigAdmin` | `identityId` removed: `admin` is an `Identity` relation, so read `adminId` |
| `MultiSigProposal` | `creatorAccount` is an `Account` relation: read `creatorAccountId`. `expiresAt` and `failureReason` added. |
| `MultiSigProposalParams` | `bridge` removed and `batchCall` added. `expiry` is a decimal string of milliseconds without separators. See [Multisig proposals](./050-data-changes.mdx#multisig-proposals). |
| `MultiSigSigner` | `signerAccount` relation added |
| `OffChainReceipt` | `uid` is a `BigInt`, returned as a string. `signer` is an `Account` relation: read `signerId` |
| `Portfolio` | No field changes apart from the common ones |
| `Proposal` | `balance` removed: read the chain storage `pips.deposits(pipId, proposer)`. `owner` is nullable. `snapshotId`, `skippedCount`, `executionScheduledAt`, `expiresAt` and `closedEvent` added. `executionScheduledAt` and `expiresAt` are block numbers, as `BigInt`. |
| `ProposalVote` | `account` is an `Account` relation: read `accountId` |
| `SingleProposal` | `args` is an object in the [canonical encoding](./050-data-changes.mdx#event-and-call-arguments), not a JSON string, and is nullable |
| `StakingEvent` | `stashAccount` removed: `stash` is an `Account` relation, so read `stashId`. `rewardDestinationAccount` is an `Account` relation: read `rewardDestinationAccountId`. `eraIndex` and `validator` added. |
| `Sto` | `raisingAsset` relation (`raisingAssetId` unchanged), null for an off-chain raising asset. `tiers` amounts are decimal strings. |
| `TransferComplianceExemption` | `exemptedEntity` relation (`exemptedEntityId` unchanged) |
| `TrustedClaimIssuer` | `issuer` is an `Identity` relation: read `issuerId`. `trustedFor` added: the claim types the issuer is trusted for, as JSON text. See [Assets and holdings](./050-data-changes.mdx#assets-and-holdings). |

## Enum changes

| Enum | Change |
| --- | --- |
| `BalanceTypeEnum` | Removed. Use `PolyxEntry.pool`, `kind` and `direction`. |
| `PortfolioMovementTypeEnum` | Removed with `PortfolioMovement` |
| `TransferRestrictionTypeEnum` | Removed with `TransferManager` |
| `AffirmStatusEnum` | `Rejected` removed, `Pending` added. A rejection is `Instruction.rejectedBy`. |
| `ClaimTypeEnum` | `InvestorUniqueness`, `InvestorUniquenessV2` and `NoData` removed. The v6.0 upgrade deleted these claims. |
| `AuthorizationStatusEnum` | `RetryLimitReached` added |
| `MultiSigProposalStatusEnum` | `Approved` removed, `Invalidated` added |
| `EventIdEnum`, `CallIdEnum`, `ModuleIdEnum` | Values added for events, calls and pallets up to chain v8.2.1, and `seeding` / `Seeded` for the synthetic seed event |
| New | `AccountKeyRole`, `AgentGroupType`, `AgentHistoryType`, `AnomalyKind`, `ConfidentialAccountStateUpdateKind`, `CorporateActionKind`, `EntryDirection`, `HoldReason`, `HolderKind`, `IdentityKeyRole`, `MetadataScope`, `MovementKind`, `PolyxPool`, `TargetTreatment` |

## Renamed collections

Collections that point at an entity used to get names generated from the column, such as `claimsByTargetId`. Where v20 declares a collection, the declared name replaces the generated one. Collections of removed entities are gone.

| Entity | v19.7.1 | v20.0.0 |
| --- | --- | --- |
| `Identity` | `claimsByTargetId` | `claims` |
| `Identity` | `claimsByIssuerId` | `claimsIssued` |
| `Identity` | `assetsByOwnerId` | `assetsOwned` |
| `Identity` | `venuesByOwnerId` | `venues` |
| `Identity` | `portfoliosByCustodianId` | `custodiedPortfolios` |
| `Identity` | `assetTransactionsByFromIdentityId` | `transfersOut` |
| `Identity` | `assetTransactionsByToIdentityId` | `transfersIn` |
| `Identity` | `distributionPaymentsByTargetId` | `distributionPayments` |
| `Identity` | `investmentsByInvestorId` | `investments` |
| `Identity` | `stosByCreatorId` | `offeringsCreated` |
| `Identity` | `confidentialAccountsByCreatorId` | `confidentialAccounts` |
| `Identity` | `confidentialAssetsByCreatorId` | `confidentialAssets` |
| `Identity` | `secondaryAccounts` | `keys`, filtered to `role: SecondaryKey` and `validToBlockId: { isNull: true }` |
| `Identity` | `tickerExternalAgentsByCallerId` | `agentOf` |
| `Asset` | `assetTransactions` | `transactions` |
| `Asset` | `stosByOfferingAssetId` | `offerings` |
| `Asset` | `tickerExternalAgents`, `tickerExternalAgentHistories`, `tickerExternalAgentActions` | `agents`, `agentHistory`, `agentActions` |
| `Portfolio` | `assetTransactionsByFromPortfolioId` | `transfersOut` |
| `Portfolio` | `assetTransactionsByToPortfolioId` | `transfersIn` |
| `Instruction` | `assetTransactions` | `transfers` |
| `Distribution` | `distributionPayments` | `payments` |
| `Venue` | `stos` | `offerings` |

## New collections

- **`Account`:** `keyAssignments`, `holdings`, `legsOut`, `legsIn`, `transfersOut`, `transfersIn`, `polyxEntries`, `stakingEvents`, `validatorEras`, `validatorSlashes`, `authorizationsReceived`, `signerOf`, `subsidiesPaid`, `subsidiesReceived`, `allowancesGranted`, `allowancesReceived`, `nftApprovalsGranted`, `nftApprovalsReceived`, `nftOperatorApprovalsGranted`, `nftOperatorApprovalsReceived`
- **`Identity`:** `keys`, `holdings`, `instructionParties`, `authorizationsReceived`, `polyxEntries`, `distributions`
- **`Asset`:** `holdings`, `nfts`, `metadata`, `metadataKeys`, `collectionKeys`, `nftMetadata`, `distributions`, `corporateActions`, `checkpoints`, `checkpointSchedules`, `ballots`, `statTypes`, `transferCompliances`, `transferComplianceExemptions`, `agentGroups`, `fundings`, `allowances`, `nftApprovals`, `nftOperatorApprovals`
- **`Portfolio`:** `holdings`, `legsOut`, `legsIn`
- **`AssetHolder`:** `holdings`
- **`Nft`:** `metadata`, `approvals`
- **`MetadataKey`:** `assetValues`, `collectionKeys`, `nftValues`
- **`Leg`:** `offChainReceipts`
- **`Sto`:** `investments`
- **`Extrinsic`:** `events`
- **`ConfidentialAccount`:** `mediatorOf`
- **`ConfidentialAsset`:** `encryptionKeys`, `mediators`
- **`ConfidentialEncryptionKey`:** `accounts`, `assets`, `recipients`, `receivedKeys`
- **`ConfidentialLeg`:** `accountStateUpdates`
