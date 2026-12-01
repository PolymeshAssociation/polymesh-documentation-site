# Non-Fungible Assets

> NFT Implementation

## Overview

The Non-Fungible Token (NFT) pallet extends the Asset pallet, allowing users to create NFT collections, issue unique tokens, and redeem (i.e. burn) existing non-fungible tokens. Documentation for the NFT crate can be found [here](https://docs.polymesh.live/pallet_nft/index.html).

NFTs on Polymesh are always managed as collections, each associated with a unique asset. **Before you can register local metadata keys or create an NFT collection with local keys, you must first create the asset itself as described in the [Asset Creation](/core/assets#asset-creation) section.** The asset must be of type `NonFungible`. Once the asset exists, you can register any required local metadata keys, and only then proceed to create the NFT collection. See [Asset Creation](/core/assets#asset-creation) for a step-by-step overview.

## NFT Collection

All non-fungible tokens are linked to a unique NFT collection, which is tied to an [Asset](/core/assets#asset-creation) and user-defined metadata.

### Collection Metadata Keys

Before creating an NFT collection, you must define [metadata](/core/assets/metadata) keys that specify the properties each NFT in the collection must have. **Registering local metadata keys requires that the asset has already been created.** These collection keys serve several purposes:

1. **Required Properties**: Each NFT in the collection must provide values for all defined collection keys.
2. **On-chain Data**: Values are stored directly on-chain for transparency and smart contract usage.
3. **Immutable Structure**: Collection keys and their values cannot be modified after creation of the collection or individual NFT.

To set up collection keys:

1. Register metadata keys after creating the asset but before creating the NFT collection, or identify appropriate standardized global metadata keys.
2. All required collection keys must be registered before collection creation.
3. The number of keys must not exceed MaxNumberOfCollectionKeys.
4. Keys can be registered individually or in batches.

### Creating an NFT Collection

To successfully create an NFT collection, the `create_nft_collection` function must be called, and the following conditions must be met:

- If the asset already exists, it must be of type `NonFungible`, and the caller must have the appropriate permission for the asset. If the asset does not exist, `create_nft_collection` will also create one non-fungible asset using the values passed as `nft_type`.
- This must be the first collection associated with the given `AssetId` (i.e. only one collection per Asset ID is allowed).
- The number of metadata keys associated with the collection must be less than or equal to `MaxNumberOfCollectionKeys`.
- All metadata keys must be registered before the collection is created. When using local metadata keys, you must call `create_asset` and `register_asset_metadata_local_type` before `create_nft_collection`.

Once the transaction succeeds, a unique ID is tied to the NFT collection, in addition to the Asset ID, which identifies the underlying asset details.

### Issuing an NFT

After creating the collection, tokens can be issued with the `issue_nft` function. For an NFT to be issued successfully, the following conditions must hold:

- An NFT collection associated with an `AssetId` must exist.
- The caller must have the appropriate permission for the `Asset`.
- The `AssetHolderKind` (`Account`, `DefaultPortfolio`, or `UserPortfolio`) passed to `issue_nft` selects the destination, and must be valid for the caller's DID.
- All metadata keys specified in the NFT collection must have a value set when issuing the token. Issuing a token with metadata keys not defined in the collection will fail.
- Each metadata value must be within the asset metadata value length limit (`AssetMetadataValueMaxLength`, 8,192 bytes). A longer value fails with `asset::AssetMetadataValueMaxLengthExceeded`.

Once the transaction succeeds, a unique non-fungible token is linked to the specified account or portfolio.

### Redeeming an NFT

A non-fungible token can be redeemed by calling the `redeem_nft` function. To successfully redeem an NFT, the following conditions must hold:

- An NFT collection associated with `AssetId` must exist.
- The caller must have the appropriate permission for the `Asset`.
- The `nft_id` of the token must exist in the caller's portfolio.
- The token must not be locked into a settlement instruction, the holder must not be frozen for the collection, and the token must not be [frozen](#freezing-individual-nfts) for the holder (`nft::NFTIsFrozen`).

Once the transaction succeeds, the non-fungible token will no longer exist on chain and be removed from the caller's portfolio. Any metadata values attached to the token are removed with it.

`redeem_nft` also takes an optional `number_of_keys`, an assertion about how many metadata values the redemption will remove. Supplying a value lower than the collection's key count fails the call with `nft::NumberOfKeysIsLessThanExpected`. Because every NFT carries exactly one value per collection key, the safe value to pass is the collection's key count — or omit the argument and skip the check.

The fee scales with the number of metadata keys the collection defines, since those are the values the redemption clears.

### Freezing Individual NFTs

An issuer or agent of the collection can freeze **individual NFTs** for a holder with `nft::set_nfts_frozen(holder, nfts, frozen)`. This complements the coarser freezes: freezing the whole collection (`asset::freeze`) and freezing a holder for the whole collection (`asset::set_holder_frozen`). See [Freezing and Unfreezing Assets](/core/assets#freezing-and-unfreezing-assets).

- `holder` is an account key or a portfolio. `nfts` names the collection and the NFT ids, without repeats. `frozen` is `true` to freeze and `false` to unfreeze.
- The call emits `nft::NFTsFrozenStatusUpdated`.
- **The freeze belongs to the holder, not to the NFT.** It can be set before the holder receives the NFT, and applies when the NFT arrives. It does not follow the NFT to a new holder.
- Freezing requires every NFT to exist and the holder to be valid. Unfreezing does not, so a freeze left on a redeemed NFT or a deleted portfolio can always be cleared.

While an NFT is frozen for its holder, it cannot be transferred, settled, spent through an approval, moved to another portfolio, locked into a settlement instruction or redeemed. Transfers fail with `nft::InvalidNFTTransferNFTIsFrozen`, portfolio moves with `portfolio::InvalidTransferNFTIsFrozen`, and locking or redeeming with `nft::NFTIsFrozen`. The freeze is reported by the transfer reports used to pre-check a transfer.

A freeze applied after an instruction was affirmed still blocks the instruction's execution. Rejecting the instruction releases the NFT's lock as usual.

**Controller transfers** (`nft::controller_transfer` and `nft::controller_transfer_to`) still move a frozen NFT, and remove its freeze, emitting `NFTsFrozenStatusUpdated` with `frozen = false` before the transfer events.

On the [NFT precompile](/development/smart-contracts/precompiles/non-fungible-asset), the same freeze is available for account holders as ERC-7943's `setFrozenTokens` and `getFrozenTokens`.

## NFTs and the Settlement Pallet

Polymesh's [Settlement](/settlement#overview) engine fully supports NFTs, and transfers of non-fungible tokens follow the same process as fungible assets. This means that all compliance rules defined for the underlying asset must be respected for a successful transfer of an NFT.

For a direct account-to-account transfer of specific NFTs without going through the settlement instruction/affirmation cycle, use `nft::transfer_nft(nfts, to, memo)`, or the more general [`transfer_funds`](/settlement#direct-transfers-transfer_funds) which also accepts portfolios on either side.

### NFT Approvals

An NFT holder can authorise another account to move an NFT on their behalf, without transferring custody first. This is the non-fungible counterpart to fungible allowances (`asset::approve`), and it comes in two forms:

- **Per-token:** `nft::approve(asset_id, nft_id, spender)` authorises one account (the _spender_) to transfer one specific NFT. Passing `None` as the spender clears the approval.
- **Collection-wide:** `nft::set_approval_for_all(asset_id, operator, approved)` authorises one account (the _operator_) to transfer any of the caller's NFTs in that collection.

An operator approval is granted by an individual holder over their own NFTs, and is recorded per `(holder, operator, collection)`. It is not an issuer-level role over the collection, and it gives the operator no rights over NFTs held by anyone else.

An operator can do two things:

- **Transfer any of that holder's NFTs in the collection**, without needing a per-token approval. Unlike a per-token approval, an operator approval is not consumed by a transfer.
- **Set per-token approvals on that holder's behalf**, naming a third account as the spender for a single NFT.

So the accounts that can set a per-token approval on an NFT are the account key currently holding it, and any operator that holder has approved for the collection.

**An NFT has at most one approved spender.** Each `approve` replaces the previous approval rather than adding to it, and any authorised caller — the holder or any of their operators — can replace or clear an approval set by someone else. This differs from fungible allowances and from operator approvals, where each grantee is tracked separately and several can be active at once.

An approved spender moves the NFT with [`transfer_funds`](/settlement#direct-transfers-transfer_funds), passing the holder as `from`. Doing so consumes the approval.

A per-token approval is **cleared whenever the NFT changes hands**, by any route — including a transfer by the holder themselves. Collection-wide operator approvals persist until explicitly revoked.

## Metadata Specifications

NFTs support both collection-level and individual NFT metadata. Polymesh provides standardized approaches for handling metadata:

### On-chain vs Off-chain Storage

Unlike other chains and standards (e.g., EIP-721), Polymesh encourages metadata to be stored directly on-chain for:

- Greater transparency
- Reduced reliance on external systems
- Direct reference by smart contract business logic

However, off-chain storage options are also supported through standard URI specifications.

### Standardized Global Metadata Keys

Polymesh defines the following global metadata keys to enable standardized processing by third-party dApps. Additional standardized keys can be added through the onchain governance process:

1. **Token URI**: Points to off-chain JSON metadata
2. **Base Token URI**: Collection-wide base URI for token metadata
3. **Image URI**: Points to off-chain NFT image
4. **Base Image URI**: Collection-wide base URI for NFT images

### Token URI Specification

The Token URI of an NFT points to an off-chain JSON blob containing metadata. It can be specified through:

- Individual NFT's `tokenUri` global metadata key
- Collection's `baseTokenUri` global metadata key with optional `{tokenId}` substitution

Resolution process:

1. Use individual `tokenUri` if set
2. Otherwise, use `baseTokenUri` with `{tokenId}` substitution
3. If `baseTokenUri` lacks `{tokenId}`, append `/{tokenId}`

The referenced JSON should follow this schema:

```json
{
  "title": "Token Metadata",
  "type": "object",
  "properties": {
    "name": {
      "type": "string",
      "description": "Identifies the asset this token represents"
    },
    "description": {
      "type": "string",
      "description": "Describes the asset this token represents"
    },
    "properties": {
      "type": "object",
      "description": "Arbitrary properties. Values may be strings, numbers, objects, or arrays."
    }
  }
}
```

### URI Resolution Process

Both Token and Image URIs follow a consistent resolution process:

1. Individual URI
   - Check token-specific URI first (`tokenUri`/`imageUri`)
   - Use if explicitly set for the individual NFT

   Example Individual URIs:

   ```js
   tokenUri: 'https://metadata.polymesh.network/tokens/abcdefg123';
   imageUri: 'https://images.polymesh.network/tokens/abcdefg123.png';
   ```

2. Collection Base URI
   - Fall back to collection's base URI (`baseTokenUri`/`baseImageUri`)
   - Substitute the `{tokenId}` placeholder if present
   - Append the token id directly to the end of the value if no placeholder exists — no separator is inserted, so include any trailing `/` you need in the base URI itself

   Example Base URIs:

   ```js
   baseTokenUri: "https://metadata.polymesh.network/collection/{tokenId}"
   baseImageUri: "https://images.polymesh.network/collection/v1/{tokenId}.png"
   baseImageUri: "https://images.polymesh.network/collection/v1/"  # token id appended directly, so keep the trailing slash
   ```

:::note Notes

- Collection metadata keys are immutable after collection creation
- Values must be set for all the collection's metadata keys
- Image and token URI resolution follows the same priority order
- When using an image URI it is recommended to include the applicable file extension

:::

## Further Reading

- [Asset Management](/core/assets)
- [Fungible Assets](/core/assets/fungible)
- [Asset Metadata](/core/assets/metadata)
- [Asset Agents & Permissions](/asset-agents)
- [Ownership Transfer](/core/assets/ownership-transfer)
- [Settlement](/settlement)
