# Role Access by Network

> The claims each network requires before an identity can create confidential assets, audit or mediate, and how to get them on Mainnet, Testnet and development chains

Three confidential-asset roles can require an identity claim: creating an asset, auditing and mediating. Each network sets its own requirements, so whether you can create an asset depends on the network you use. This page says what each network requires today and how to meet it. For how the chain checks a requirement, see [Role gating](/confidential-assets/compliance-and-regulation#role-gating).

## Why roles are required

Confidential assets hide amounts, balances and, where a leg hides its asset, which asset moved. They are built for regulated assets, which must still meet regulatory reporting requirements. Role requirements make that possible. Unlike a mixer, where no one answers for what moves through it, every confidential asset has an issuer whose identity has been checked, and only checked parties can audit or mediate it. Holders stay private from the public, but not from their asset's auditors.

- **Asset creators.** An issuer decides who can see and control every transfer of its asset. Requiring a claim means each confidential asset comes from an identity that a trusted party has checked. Private transfers then can't be used for assets from an issuer no one is accountable for.
- **Auditors.** An auditor can decrypt every leg of the assets it audits: amounts, and the sender and receiver accounts. Requiring a claim means only checked parties receive that view of holders' transactions. It also means an issuer can't name an unknown key as its auditor to look supervised.
- **Mediators.** A mediator can hold up or reject transfers. Requiring a claim means only checked parties have that control over holders' assets.

The requirements are set by governance and can differ per network. A network can open a role to everyone, as Testnet does for experimentation, or require a claim from the issuers it trusts, as Mainnet does. Holders need no role: anyone with an onboarded identity can hold, send and receive a confidential asset.

## What needs a role

| Role           | Whose identity (DID) is checked                      | When                                                                                    |
| -------------- | ---------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `AssetCreator` | The issuer, who signs `create_asset`                 | When the asset is created                                                               |
| `Auditor`      | The identity that registered each auditor key        | When the asset is created or its keys are updated, and when a shared key is distributed |
| `Mediator`     | The identity of each mediator's confidential account | When the asset is created or its keys are updated                                       |

If a network sets no `Mediator` requirement, mediators must meet the `Auditor` requirement instead.

Everything else needs no role: registering a confidential account, registering for an asset, minting, sending, receiving, affirming and claiming. Claims are checked when an asset's auditor and mediator keys are written, not when a transfer settles. A key already named on an asset keeps working after its claim lapses, until the asset's keys are changed.

A call that fails a check is refused with `MissingRequiredClaim`.

## The claim

Each role's requirement is one claim and a list of up to 2 trusted issuers. The default claim, used on Mainnet and on development chains, is:

| Role           | Claim                                                       |
| -------------- | ----------------------------------------------------------- |
| `AssetCreator` | `KnowYourCustomer` with scope `Custom("DART:AssetCreator")` |
| `Auditor`      | `KnowYourCustomer` with scope `Custom("DART:Auditor")`      |
| `Mediator`     | `KnowYourCustomer` with scope `Custom("DART:Mediator")`     |

An identity meets a requirement while it holds that exact claim, unexpired, from one of the role's trusted issuers. With no requirement, the role is open to everyone. With an empty list of trusted issuers, the role is closed to everyone.

## By network

### Mainnet

Roles are **required**. Each role's claim must be issued by the trusted claim issuer, the identity `0x0500000000000000000000000000000000000000000000000000000000000000`, controlled by Polymesh Labs Ltd.

To get a role, contact Polymesh Labs Ltd at [support@polymesh.network](mailto:support@polymesh.network) and complete identity verification. Polymesh Labs then adds the claim to your DID with `identity.addClaim`. An asset issuer needs the `AssetCreator` claim. Auditors and mediators need their claim on the identity behind their key or account, not on the asset issuer's. Without the claim, creating an asset, or naming the auditor or mediator, fails with `MissingRequiredClaim`.

### Testnet

The roles are **open**. Governance removed all three requirements after the v8.2 upgrade, so any onboarded identity can create assets and act as an auditor or mediator. No claim is needed.

### Development chains

The roles are **required** with the default claims, and the trusted issuer is the first Governance Council member's identity. On a local development chain that identity is Alice's: `//Alice` is a key of it. Use Alice to add each claim to the DID that needs it:

```ts
import { ApiPromise, Keyring, WsProvider } from '@polkadot/api';

const api = await ApiPromise.create({
  provider: new WsProvider('ws://localhost:9944'),
});
const alice = new Keyring({ type: 'sr25519' }).addFromUri('//Alice');

const did = '0x…'; // the identity that needs the roles
const roles = ['AssetCreator', 'Auditor', 'Mediator'];

const calls = roles.map(
  (role) =>
    api.tx.identity.addClaim(
      did,
      { KnowYourCustomer: { Custom: `DART:${role}` } },
      null
    ) // null: no expiry
);
await api.tx.utility.batchAll(calls).signAndSend(alice);
```

Add only the roles the identity needs. In Polkadot.js Apps, the same call is **Developer → Extrinsics → `identity.addClaim`**, signed by Alice.

## Check a network's requirements

The requirements are public chain storage. In Polkadot.js Apps, open **Developer → Chain state** and query `confidentialAssets.requiredClaims` for each role:

- No value: the role is open.
- A claim with an empty `trustedIssuers` list: the role is closed.
- A claim with trusted issuers: the role needs that claim from one of them.

To check an identity's claim, query `identity.claims` with the identity, the claim type `KnowYourCustomer`, the issuer's DID and the scope.
