# SubQuery v20.0.0 - Data Changes

> Values in the Polymesh SubQuery indexer that keep their field but change meaning, encoding or coverage from v19.7.1 to v20.0.0 - canonical event arguments, padded ids, claim ids and scopes, memos, POLYX, keys and permissions, settlement, assets, agent actions, governance, multisig proposals and confidential assets.

These changes keep a field's name but change what it holds. A query that still runs against v20.0.0 can return different values, so check this list for every field you read.

## Event and call arguments

`Event.args` and `Extrinsic.args` replace `Event.attributesTxt`, `Event.eventArg_0`–`eventArg_3` and `Extrinsic.paramsTxt`. They hold every argument in one canonical JSON encoding, keyed by name. This is not `toHuman()` text:

| Value | Encoding |
| --- | --- |
| Integers, balances | Decimal strings in base units, never JSON numbers (`"1000000"` is 1 POLYX) |
| Moments | Decimal strings of milliseconds. Call `Number()` before `new Date()`. |
| Accounts | SS58 addresses |
| Identities, asset ids, hashes, memos, other fixed-size bytes | `0x` hex |
| Tickers | Text without trailing NUL padding, or `0x` hex when not text |
| Bytes and text | Text when valid UTF-8 without NULs, otherwise `0x` hex |
| Structs | Objects keyed by camelCase field name |
| Tuples, lists, sets | Arrays |
| Enums | `{ "Variant": value }`, or the bare variant name when it carries no value |
| Options | The value, or `null` |
| Results | `{ "ok": value }` or `{ "err": value }` |
| Maps | Arrays of `[key, value]` pairs |
| Calls | `{ "section", "method", "args" }` |

Points to watch:

- **Keys follow the runtime that emitted the event.** Each event's fields are named as that runtime's metadata names them, so a field renamed in an upgrade has a different key before and after it. An event whose fields have no names in any runtime is keyed by position (`"0"`, `"1"`, …).
- **Arguments hold the chain's values, not the index's ids.** For example, an `instructionId` inside `args` is `"14958"`, while the `Instruction` row's id is `"0000014958"`. See [Padded ids](#padded-ids).
- **`args` is null when an argument didn't decode as its declared type.** An `IndexerAnomaly` row records which argument failed.
- **To find an entity's events, use `Event.refs`, not `args`.** `refs` is indexed. `args` is not, so an `args` filter must also filter on `moduleId` and `eventId` (and, on `Extrinsic`, `callId`). See the [example](./040-query-migration.mdx#filtering-on-an-event-argument).

The special-purpose `Event` columns are gone too. Read the equivalent value from `args`:

| v19.7.1 column | v20.0.0 |
| --- | --- |
| `claimType`, `claimScope`, `claimIssuer`, `claimExpiry` | `args` of the identity claim events, or the `Claim` row |
| `corporateActionTicker` | `refs` (`asset:` / `ticker:`), or the `CorporateAction` row |
| `fundraiserOfferingAsset` | `refs`, or the `Sto` row |
| `transferTo` | `args`, or the `AssetTransaction` / `PolyxEntry` row |

## Large numbers and dates

- **Numbers that can exceed 32 bits are strings.** `Instruction.endBlock`, `Instruction.endAfterBlock` and `OffChainReceipt.uid` were `Int` in v19.7.1 and are `BigInt` in v20.0.0, which GraphQL returns as a string. Receipt numbers above 2<sup>53</sup> keep every digit, so don't convert them with `Number()`.
- **Dates stop at 30 December 9999.** The chain accepts later moments than a date can hold, for example as an expiry. The index stores any of them as `9999-12-30T18:30:00` UTC.

## Padded ids

`Instruction`, `Venue`, `Proposal` and `Authorization` ids are zero-padded to 10 digits, so that ordering by id is numeric: `"0000014712"`, not `"14712"`. Any filter or lookup on these ids must use the padded form, including relation ids such as `Leg.instructionId` and `ProposalVote.proposalId`. Pad user input with `id.padStart(10, "0")`.

`Investment.stoId` is now the offering's id, `asset/number`, instead of the offering's number alone.

## Claims

- **A claim's id includes its issuer.** Claims from different trusted issuers with the same target, type and scope are separate rows. v19.7.1 merged them, so claim counts can rise. Re-issuing a claim replaces the row it re-issues.
- **A Custom claim without a scope** has a null `scope` and the id `target/issuer/Custom/<customClaimTypeId>`.
- **From chain v7.0, an asset-scoped claim's `scope.value` is the asset id**, as the chain holds it, not the ticker. Read the asset from `scope.assetId`.
- **`InvestorUniqueness`, `InvestorUniquenessV2` and `NoData` claims are not indexed.** The v6.0 upgrade deleted them from the chain.
- **Claims from the genesis config are indexed.** A revoked claim keeps the time it was revoked in `revokeDate`.
- Compliance requirements are stored in one form whatever runtime set them, and are replaced when changed. A claim condition's value is stored as text. 5.0's transfer managers are recorded as transfer conditions, and two conditions that share a statistic are kept as separate rows.

## Memos and text

- **Memos are decoded as UTF-8.** Non-ASCII text now decodes correctly. A memo that is binary, or contains a NUL or control character, is the `0x`-prefixed hex of all 32 bytes. This applies to every memo column, including those on `AssetTransaction`, `PolyxEntry`, `Instruction` and `ConfidentialSettlement`. In event and call `args`, memos stay as hex.
- **Text set before metadata v14 keeps its spaces.** Asset names, document names and similar text are stored as the chain holds them, whichever runtime set them.
- **An asset created with no funding round name** has `fundingRound: ""`.

## POLYX

- **The same staking event name means a lock before v8 and a hold after it.** Before v8 the indexer derives the staking lock from `staking.ledger.total`. From v8 it reads hold reasons, and the legacy staking lock is dropped when v8 stops freezing it.
- **Fees are charged to the account the runtime charged.** That includes a subsidiser, found among every subsidy offer its user had. Fees before runtime 5.4.0, which the chain took without an event, are reconstructed as that runtime computed them.
- **Slashes credit their reporters' share.** Treasury disbursements debit the treasury pallet account. A transfer on hold is booked into the destination's free balance.
- **`BridgeEvent.amount` is in base units**, as every other POLYX amount is. v19.7.1 stored whole POLYX and dropped the fraction, so a bridged 10,669.55599 POLYX was `10669` and is now `10669555990`. Divide by 1,000,000 to show POLYX.
- **A write with no event of its own**, such as a fee taken without an announcement, takes the extrinsic's closing `ExtrinsicSuccess` or `ExtrinsicFailed` event as its `createdEvent`.

## Identities, keys and permissions

- **Permissions are stored in one form whatever runtime set them.** Rows from before chain v7.0 hold the map form: `IdentityKey.permissions.transactions`, `AgentGroup.permissions`, the `data` of `JoinIdentity` and `RotatePrimaryKeyToSecondary` authorizations, and the permissions of every built-in group in `AssetAgentHistory`.
- **Account rows survive key changes.** A bare account is linked to the identity its key record names. An account first seen on a ledger, election or Ethereum transaction path is created by the event that reached it.
- **Child identities are retired at the v8 boundary.** The `ChildIdentity` entity is removed.
- **An authorization targets either an identity (`to`) or an account (`toAccount`).** The targeted account is created if it doesn't exist. An offer ends when the chain no longer holds it, and `AuthorizationRetryLimitReached` is indexed as `RetryLimitReached`.
- **The POLYX limit in an `AddRelayerPayingKey` authorization's `data`** is a decimal string in base units. v19.7.1 gave a number, or hex for large limits.
- **A portfolio's custodian is cleared** once custody returns to the owner.

## Settlement

- **An instruction has one party per identity.** An account-level holder is recorded under its identity's party, not as a party of its own. A holder with no identity is reported as an `IndexerAnomaly` rather than made a party.
- **`InstructionAffirmation` is one row per holder.** It is created `Pending` with the instruction, holds the holder in `portfolioId` or `accountId`, and returns to `Pending` on a withdrawal. A mediator's row has the id `instructionId/mediator/did` and stays, as `Pending`, when withdrawn.
- **A rejection writes no affirmation.** Read `Instruction.rejectedBy` and `rejectedBySigner`. `AffirmStatusEnum.Rejected` is removed.
- **`InstructionEvent.identity` is the caller** for affirm, withdraw and automatic-affirm events.
- **Behaviour of earlier runtimes is recorded as it happened.** Instructions that runtimes before 6.0 failed without an event are failed. Receivers that 6.0 pre-approved without an event are recorded as automatically affirmed. Each pre-v6 transfer is filed under its own instruction, and a pre-6.0 leg whose ticker is not an asset is off-chain.
- **A new venue has the signers it was created with.**

## Assets and holdings

- **`Asset.holderCount` counts NFT collection holders too.**
- **Asset ids are normalised, and `Asset.assetId` is added.** Chain v7.0's migration from tickers to asset ids is applied to asset ids, claims, ticker links, authorizations and permission maps as the chain holds them. A ticker reservation follows its registration through the asset's creation and owners.
- **NFT controller transfers from chain v8.1.3** are labelled `ControllerTransferTo` when the chain's next event says so.
- **A pre-v6 over-debit is applied as the chain applied it.**
- **Funding totals:** from chain v6, `Funding.totalFundingAmount` is the running total of the round, summed from its earlier `Funding` rows. On a seeded index it counts from the start block.
- **Offering amounts:** `Sto.tiers` holds `price`, `remaining` and `total` as decimal strings (`"123"`, not `"123n"`). An investment is taken from the offering's tiers, and `raisingAsset` is null for an off-chain raising asset, whose ticker is in `raiseToken` / `raisingTicker`.
- **A distribution's remaining amount falls** as benefits are claimed.
- **Distribution tax and payments match what the chain paid.** Withheld tax is rounded to the nearest base unit, not down. From chain v5.0, `DistributionPayment.amountAfterTax` is rounded down to a whole unit when the currency is indivisible, so a benefit of 10 units taxed at 1% is `9000000`, not `9900000`.
- **A repeated NFT id is listed once** in the `AssetTransaction` of a move within one identity.
- **Custom asset types:** `Asset.customType` links an asset to its registered custom type. An NFT collection can name a type id that isn't registered yet. `Asset.type` and `customType` are null until it is, and `customTypeId` holds the id.
- **Default trusted claim issuers list what they are trusted for.** `TrustedClaimIssuer.trustedFor` is JSON text: `{"any":null}` for every claim type, or a list such as `{"specific":[{"accredited":null},{"custom":10}]}`, where a custom claim type is given by its id.
- **Metadata values keep every byte.** `AssetMetadata.value` and `NftMetadata.value` are text when the bytes are valid UTF-8 without NULs, and otherwise the `0x` hex of all of them.
- **A metadata lock can end without an event.** `AssetMetadata.isLocked` stays true after a timed lock ends, so compare `lockedUntil` with the current time.
- **Agents:** an asset's creator is its Full agent, both before chain v3.2, which emitted no event, and later unless the creating extrinsic says otherwise. From chain v7.4, an asset's previous owner leaves its agents.

## Agent actions

`AssetAgentAction` replaces `TickerExternalAgentAction`. It records what an asset's agents did, and which actions it covers has changed:

- **Issuing and redeeming are recorded on every runtime**, as `Issued` and `Redeemed` in the `asset` pallet, and `IssuedNFT` and `RedeemedNFT` in the `nft` pallet. v19.7.1 recorded no issuing or redeeming from chain v6.0 on, and never recorded it for NFTs.
- **`eventId` names the action, not always the event.** From chain v6.0, issuing emits `AssetBalanceUpdated`, so an `Issued` action has a `createdEvent` whose `eventId` is `AssetBalanceUpdated`.
- **Also newly recorded:** creating an asset or an NFT collection, NFT controller transfers, setting transfer conditions, reclaiming a distribution, freezing holders or NFTs, forced transfers, and linking or unlinking a ticker.
- **Benefits an agent pushes to a holder are recorded. Benefits that holders claim for themselves are not.** v19.7.1 recorded both.
- **No longer recorded, because no agent did them:** asset pre-approvals (`PreApprovedAsset`, `RemovePreApprovedAsset`), ballot votes (`VoteCast`), affirmation exemptions (`AssetAffirmationExemption`, `RemoveAssetAffirmationExemption`), `VenueUnauthorized`, checkpoints created by a schedule, and the `IdentifiersUpdated` that is part of creating an asset. All of them are still in `events`.

The table is much larger as a result: about 57,000 rows on Mainnet, nearly all of them NFTs issued and redeemed. Filter on `eventId` or `palletName` to leave those out.

## Governance, multisigs and staking

- **`MultiSig.creator` is separate from its admin**, and `creator` and `creatorAccount` are nullable. Chain v7.0's and v8.0's multisig migrations are applied, and a signer stays invited while an offer of its place stands.
- **A community PIP's deposit counts as its proposer's aye vote.** `Proposal.owner` is nullable. The deposit itself is the chain storage `pips.deposits(pipId, proposer)`.
- **`StakingEvent` gains `eraIndex` and `validator`.** A staking reward records which validator's payout paid it. A CDD-expiry unbond takes its identity from the stash.
- **A reward paid to a `Controller` payee names the account.** From chain v8.0, `StakingEvent.rewardDestinationAccountId` is the controller that was paid. v19.7.1 left it null.
- **Bonded and unbonding amounts** are in `AccountBalance.bonded`. Unbonding chunks, controller, payee and validator preferences are not copied into the index. Read them from the chain.

## Multisig proposals

**Parameters.** `MultiSigProposal.params` is in the [canonical encoding](#event-and-call-arguments), not `toHuman()` text:

| Value | v19.7.1 | v20.0.0 |
| --- | --- | --- |
| `proposals[].args` | JSON string, snake_case keys: `"{\"value\":\"100,000,000,000,000\"}"` | Object, camelCase keys: `{ "value": "100000000000000" }`. Null if an argument couldn't be decoded. |
| `expiry` | `"1,760,917,851,000"` | `"1760917851000"`, and as a date in `MultiSigProposal.expiresAt` |
| Batch proposal | `isBatch: true` | `isBatch: true`, and `batchCall` names the batch call, such as `batch_all` |
| Bridge proposal | Every transaction in the extrinsic, in `bridge` | Its own transaction only, as a `bridge.handle_bridge_tx` call in `proposals`. `isBridge` is true and `isBatch` is false. |

`proposals` is null when the indexer can't tell which call made the proposal. An `IndexerAnomaly` row records why.

**Status.**

- **`Invalidated` is new.** From chain v7.0, adding or removing a signer, or changing the signatures required, stops all voting on the multisig's existing proposals. v19.7.1 left those proposals `Active`.
- **`Approved` is removed.** From chain v7.0 a proposal is executed as soon as it is approved, so it goes straight to `Success` or `Failed`.
- **An expired proposal stays `Active`**, because the chain emits no event when it expires. A proposal is open while it is `Active` and `expiresAt` is null or in the future. See the [example](./040-query-migration.mdx#open-proposals-of-a-multisig).
- **`failureReason` says why an execution failed**, as `{ errorType, details }`. It is null for proposals executed before chain v7.0, which didn't report the error.

## EVM transactions

`EvmTransaction.revertReason` names the error: `{ "errorType": "identity.AlreadyLinked", "details": "One secondary or primary key can only belong to one DID" }`. v19.7.1 held the undecoded error as JSON text, such as `{"Module":{"index":"7","error":"0x00000000"}}`.

## Confidential assets

- **Auditor and mediator keys are one set.** `ConfidentialAsset.encryptionKeys` holds every key the asset's new legs are encrypted to, and the chain doesn't record which key belongs to an auditor and which to a mediator. `mediators` lists the accounts that must affirm. Both are the asset's current values. Existing settlements keep the keys they were created with.
- **Account state updates are indexed from chain v8.2.1.** There are no `ConfidentialAccountStateUpdate` rows for earlier account states. See the [example](./040-query-migration.mdx#confidential-account-state-updates).
- **Some chain v8.2 events are stored as events only.** Per-NFT freezes (`NFTsFrozenStatusUpdated`), confidential asset freezes (`AssetFrozen`, `AssetUnfrozen`), required claims (`RequiredClaimSet`, `RequiredClaimRemoved`) and fee account updates (`FeeAccountStateUpdated`) don't change any other entity. Read them from `events`. The confidential freeze events have the same names as the `asset` pallet's, so filter on `moduleId` too.

## Coverage of seeded indexes

An index started after genesis has no history before its start block, so lifetime totals such as `AccountBalance.totalReceived` are counted from the start block. Facts the chain doesn't keep, such as who created a row, are empty on seeded rows. `IndexOrigin.relativeFields` lists every such field. See [Running the Indexer](./020-running-the-indexer.mdx#from-a-later-block-seeded-start).
