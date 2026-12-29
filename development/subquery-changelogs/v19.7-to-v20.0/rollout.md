# SubQuery v20.0.0 - Endpoints and Rollout Dates

> The public SubQuery GraphQL endpoints for v19 and v20 on Testnet and Mainnet, the dates each network's current URL switches to v20 and v19 is retired, and what to do before then.

This page lists the public SubQuery GraphQL endpoints that Polymesh runs for indexer v19 and v20, and the dates on which each network moves from one to the other. It is part of the [v19.7.1 → v20.0.0 changelog](./010-overview.mdx).

v20.0.0 breaks the GraphQL schema, and [SDK v32](#sdk-and-rest-api), which supports it, cannot query v19. You therefore have to change your SDK and your endpoint together. To let you do that at a time you choose, both versions run side by side for a fixed period on each network.

## Endpoints

Each network has three URLs. Two are pinned to one version and never change what they serve. Only the current URL moves to v20, once, on the switch date.

| Network | URL                                                                                   | Serves                               | Available                |
| ------- | ------------------------------------------------------------------------------------- | ------------------------------------ | ------------------------ |
| Testnet | [testnet-graphql-v20.polymesh.live](https://testnet-graphql-v20.polymesh.live/)       | v20                                  | Now, permanently         |
| Testnet | [testnet-graphql.polymesh.live](https://testnet-graphql.polymesh.live/)               | v19 until the switch date, v20 after | Permanently              |
| Testnet | [testnet-graphql-v19.polymesh.live](https://testnet-graphql-v19.polymesh.live/)       | v19                                  | Until the Testnet sunset |
| Mainnet | [mainnet-graphql-v20.polymesh.network](https://mainnet-graphql-v20.polymesh.network/) | v20                                  | Now, permanently         |
| Mainnet | [mainnet-graphql.polymesh.network](https://mainnet-graphql.polymesh.network/)         | v19 until the switch date, v20 after | Permanently              |
| Mainnet | [mainnet-graphql-v19.polymesh.network](https://mainnet-graphql-v19.polymesh.network/) | v19                                  | Until the Mainnet sunset |

Each URL is also served without the network prefix: `graphql-v20.polymesh.live`, `graphql.polymesh.live` and `graphql-v19.polymesh.live` on Testnet, and the same names under `polymesh.network` on Mainnet.

To check which version an endpoint serves, query `subqueryVersions { nodes { version } }`.

## Changes since v20.0.0-alpha.5

This changelog describes `v20.0.0-alpha.6`. If you have already moved to v20 on `v20.0.0-alpha.5`, check these breaking changes. An endpoint has them once it reports `20.0.0-alpha.6` or later.

| Area | Change in v20.0.0-alpha.6 |
| --- | --- |
| Metadata keys | `GlobalMetadataKey` is now `MetadataKey`, which also holds local keys. A global key's id is `Global/<keyId>`, not `<keyId>`. `spec` is split into `url`, `description` and `typeDef`. |
| Asset metadata | `AssetMetadata.scope`, `keyId` and `name` are now on its `key`. `AssetMetadata.keyId` is the `MetadataKey` row's id. A key with nothing set has no `AssetMetadata` row. |
| Agent groups | `AgentGroupMembership` and `Identity.agentGroups` are removed. Read `groupType` and `customGroup` on `AssetAgent`. `AgentGroup.members` lists `AssetAgent` rows. |
| Agent actions | `AssetAgentAction` gains issuing, redeeming and other actions, and loses those that no agent did. See [Agent actions](./050-data-changes.mdx#agent-actions). |
| Large numbers | `Instruction.endBlock`, `Instruction.endAfterBlock`, `OffChainReceipt.uid`, `Proposal.executionScheduledAt` and `Proposal.expiresAt` are returned as strings. |

It also adds NFT metadata (`NftCollectionKey`, `NftMetadata`), `TrustedClaimIssuer.trustedFor` and `Asset.customType`, and corrects `AssetMetadata.isLocked`, which showed some unlocked values as locked.

If you run your own indexer, index again from an empty database to move from `v20.0.0-alpha.5` to `v20.0.0-alpha.6`.

## Dates

All dates are Tuesdays. Testnet moves four weeks ahead of Mainnet, so you meet any break where it costs least.

| Milestone                                                     | Date             |
| ------------------------------------------------------------- | ---------------- |
| v20 endpoints and the SDK v32 beta available: start migrating | Now              |
| Target date for the stable SDK v32.0.0 and REST API v10.0.0   | 5 January 2027   |
| **Testnet switch:** the current Testnet URL serves v20        | 26 January 2027  |
| **Testnet sunset:** the pinned Testnet v19 URL is retired     | 2 February 2027  |
| **Mainnet switch:** the current Mainnet URL serves v20        | 23 February 2027 |
| **Mainnet sunset:** the pinned Mainnet v19 URL is retired     | 9 March 2027     |

Until the switch, every v19 response carries `Deprecation` and `Sunset` HTTP headers with these dates and a link to this page. After a sunset, the retired URL returns an error that names the v20 URL and links to this changelog.

## What to do

| Your situation   | What to do                                                                                                       | URL changes |
| ---------------- | ---------------------------------------------------------------------------------------------------------------- | ----------- |
| Ready to upgrade | Upgrade to SDK v32 and point it at the v20 URL, at any time before your network's switch date.                   | One         |
| Need more time   | Point at the pinned v19 URL before the switch date, then move to SDK v32 and the v20 URL before the sunset date. | Two         |
| Take no action   | Your middleware reads fail on the switch date, when the current URL starts serving v20.                          | -           |

If you query the GraphQL API directly, update your queries with [Schema Changes](./030-schema-changes.mdx) and [Query Migration](./040-query-migration.mdx) first.

## SDK and REST API

| SDK                 | SubQuery v19 | SubQuery v20 |
| ------------------- | ------------ | ------------ |
| v31.1.0 and earlier | ✅           | ❌           |
| v32.0.0             | ❌           | ✅           |

A mismatch is not refused when the SDK connects. Every method that reads the middleware fails instead, with a `MiddlewareError`. Methods that only read the chain keep working. See the [SDK v32 changelog](https://github.com/PolymeshAssociation/polymesh-sdk/blob/develop/changelogs/v32.0.0-next.md) for the full migration checklist.

If you use the [REST API](/development/tooling/rest-api), upgrade it to v10.0.0, which is built on SDK v32, before you change its middleware URL.

## Running your own indexer

These dates apply only to the endpoints Polymesh runs. If you run your own indexer, see [Running the Indexer](./020-running-the-indexer.mdx). A v20 index needs a new database, indexed from genesis or seeded at a start block, so allow time for it to sync before you switch.
