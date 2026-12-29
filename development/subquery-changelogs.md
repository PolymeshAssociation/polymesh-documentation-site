# SubQuery Changelogs

> Changelogs for the Polymesh SubQuery indexer, covering GraphQL schema changes, data changes, and upgrade guidance for consumers and operators.

These changelogs document changes to the [Polymesh SubQuery indexer](/development/tooling/subquery) that its users have to act on: entities and fields that are renamed or removed, values whose meaning or encoding changes, and what an operator must do to upgrade a deployment. They are written for anyone who queries the indexer's GraphQL API directly and for anyone who runs their own indexer.

If you only reach the indexer through the [Polymesh SDK](/sdk-docs/) or the [REST API](/development/tooling/rest-api), upgrade them to a release that supports the indexer version you connect to. Their own changelogs cover any change to their API.

Routine releases, such as bug fixes and new chain support that leave the schema compatible, are described only in the [GitHub release notes](https://github.com/PolymeshAssociation/polymesh-subquery/releases). A release gets a page here when it breaks the schema or needs operators to do something.

## Releases

- **[v19.7.1 → v20.0.0](./v19.7-to-v20.0/)**: the schema redesign. Every entity records the event that created and last updated it. POLYX is a double-entry ledger matched to chain balances. Asset holdings are kept at portfolio and account level, with one row per NFT. Identity keys are time-bounded memberships. Corporate actions, checkpoints, ballots, eras, validators, slashes and NFT metadata are newly indexed. Chain v8.2.1 is supported, including the account state updates that confidential wallets recover from. An index can start from any block. This release breaks the schema in many places and needs a new database, indexed again from genesis or seeded at a start block.
