# Developer Tools

> The libraries and apps for building on Polymesh Confidential Assets - the @polymesh/dart-wasm TypeScript bindings, the Confidential Assets UI reference app, and indexer support for confidential account state.

# Confidential Assets Developer Tools

Confidential asset operations need zero-knowledge proofs built on the client, from keys only the client holds. These tools build those proofs, show a complete working app, and index what the chain records about confidential accounts.

| Tool                                                         | What it is                                                           | Status            |
| ------------------------------------------------------------ | -------------------------------------------------------------------- | ----------------- |
| [`@polymesh/dart-wasm`](#polymeshdart-wasm)                  | TypeScript bindings for DART: keys, proofs and account states        | Beta (1.0.0-beta) |
| [Confidential Assets UI](#confidential-assets-ui)            | A web app and reference implementation of `@polymesh/dart-wasm`      | Testnet           |
| [SubQuery indexer v20](#indexing-confidential-account-state) | Indexes confidential asset keys, mediators and account-state updates | Pre-release       |

## `@polymesh/dart-wasm`

[`@polymesh/dart-wasm`](https://www.npmjs.com/package/@polymesh/dart-wasm) is the WebAssembly build of the DART library, with TypeScript declarations. It builds keys, proofs and account states. It doesn't talk to the chain: query storage and submit extrinsics with the chain client you already use, such as Polkadot.js, and pass each proof as its extrinsic's argument.

Until 1.0.0, install it with the `beta` tag. The `latest` tag is an empty placeholder.

```bash
npm install @polymesh/dart-wasm@beta
```

The package needs Node.js 22 or later. It contains a Node.js build, a bundler build and a web build with the same API. The README in the [repository](https://github.com/PolymeshAssociation/confidential-assets-wasm) explains which import loads which build, how to configure webpack or Vite, and the rules every integration must follow. Start with its quickstart.

Keys are derived from a BIP-39 recovery phrase. Each account index gives a separate confidential account, so one phrase can hold many accounts. The account's asset state is the only record of its confidential balance. Store it after every transaction, and keep the recovery phrase so the state can be rebuilt from the chain if it is lost.

## Confidential Assets UI

The [Confidential Assets UI](https://github.com/PolymeshAssociation/confidential-assets-ui) is a web app for confidential assets and the reference implementation of `@polymesh/dart-wasm`. Every proof is generated in the browser. It covers:

- **Keys and accounts:** recovery phrases, several accounts from one phrase, and password-encrypted key files.
- **Assets:** creation with auditors and mediators, registration, minting, freezing and key changes.
- **Transfers:** multi-leg, instant and draft settlements, with sender, receiver and mediator affirmations.
- **Account state recovery:** a lost or outdated asset state is rebuilt from the key and the chain, and checked against chain storage before it is saved.
- **Observer view:** the public record of confidential transfers, read without a wallet. With a key selected, it shows what that key can decrypt next to the public record.
- **Auditor and mediator console:** every leg a key can read, and a mediator's pending decisions.

A hosted instance runs on Testnet at [testnet-confidential.polymesh.live](https://testnet-confidential.polymesh.live/). On Testnet every [role](/confidential-assets/role-access) is open, so you can create an asset and act as its auditor or mediator without a claim.

:::warning Keys from earlier builds
Keys and saved states from builds made before DART v1 don't work in the current release. Create new keys if you made them with an earlier build.
:::

## Indexing confidential account state

From v8.2.1 the chain emits `AccountStateUpdated` and `FeeAccountStateUpdated` for every account-state update, so an indexer can follow account state without decoding proofs. See [Account-state update events](/development/changelogs/v8.1-to-v8.2.1/confidential-assets#account-state-update-events).

SubQuery indexer v20 indexes these updates, with the action behind each one, as well as confidential asset encryption keys, mediators and shared keys. A wallet can use it to find its own updates quickly when it rebuilds lost state. The Confidential Assets UI works without an indexer, but some features need one. See the [v20 changelog](/development/subquery-changelogs/v19.7-to-v20.0) and its [public endpoints](/development/subquery-changelogs/v19.7-to-v20.0/rollout).
