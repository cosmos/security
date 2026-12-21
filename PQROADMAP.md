# Technical Roadmap For Cosmos PQ Cryptography Enablement

## Summary

This document lays out in detail how we plan to get Cosmos chains onto post-quantum (PQ) cryptography. The purpose is to give all parties that depend on or develop with Cosmos clear expectations about the post-quantum migration, so that you can provide feedback/input on the remaining open questions/design decisions, plan your 2027 roadmaps, contribute as necessary, and manage expectations with your own users / partners.

As background context, this year we shipped ML-DSA-65 support in CometBFT and the Cosmos SDK, along with validator consensus key rotation. What's still needed is for user accounts to migrate easily without moving all tokens and redelegating, an ecosystem wallet that supports the new key type for users, changes to IBC so that interop keeps working while validators rotate, and thorough testing / performance optimization of everything (given larger signature sizes of ML-DSA-65 keys).

The mechanisms behind this migration also give chains cryptographic agility. Account re-keying and validator key rotation are not specific to ML-DSA-65: once they are in place, a chain that enables another key type in the future can move to it the same way, with user accounts keeping their addresses and validators keeping their operator addresses and delegations.

Due to disclosures and advisories made by top AI and software companies, we are designing for the whole ecosystem to migrate consensus and user accounts by the end of H1 2027. Cosmos Labs will coordinate most of its efforts around the Cosmos Hub and the chains connected to it through IBC.

### Timeline

![Timeline: EOY 2026 prep phase, Q1 2027 testing and performance optimization, Q2 2027 ecosystem migration, with a zoom-in on the Cosmos Hub migration steps from April to June](resources/pqroadmap/timeline.png)

These dates are targets. Q1 depends on what we find in testing, and Q2 depends on how quickly chains upgrade. The timeline could accelerate or extend accordingly.

### Responsibilities By Group

![What validators, exchanges and custodians, applications and user infrastructure, and chain builders need to do in each phase](resources/pqroadmap/responsibilities-by-group.png)

### Decisions and Open Items

**Settled:**

- ML-DSA-65 as the signature scheme for both validators and accounts.
- Accounts will migrate in place through account re-keying. Users keep their address, and nobody has to unstake or move funds.
- The Cosmos SDK v0.56 release family is the target for full-stack PQ-enablement. It means SDK v0.56 together with the matching versions of CometBFT, ibc-go, Hermes, tendermint-rs, CosmWasm, wasmd and Cosmos EVM (see the table under Full PQ Release Candidates).
- Cosmos Labs won’t backport anything beyond what has already been backported. The net result is release families before the upcoming Cosmos SDK v0.56 release family are not enough to be fully PQ-ready.
- Chains connected over IBC to a chain that has migrated do not have to migrate their own validators. They only need to be PQ-ready: the [Cosmos SDK v0.56 release family](#full-pq-release-candidates-cosmos-sdk-v056-release-family-available--early-q1), plus relayers that support ML-DSA-65 and size limits that fit the larger client updates (see [PQ Consensus Enablement and Validator Rotation](#pq-consensus-enablement-and-validator-rotation--throughout-q2)).
- Validators using remote signing (e.g. HSMs) are supported through [cosmos/kms](https://github.com/cosmos/kms).
- The target for migrating the Cosmos Hub to ML-DSA-65 is the end of H1 2027.
- Threshold signers are not supported at this time due to the complexity of supporting MPC for ML-DSA-65. This is something we can introduce later if there is demand.
- Cosmos EVM accounts will follow the upstream Ethereum roadmap for post-quantum security, so they may become PQ-secure in a later release than Cosmos SDK accounts.

**Open for feedback:**

- The details of account re-keying in [ADR-034](https://github.com/cosmos/cosmos-sdk/pull/27072), and what they break in your application or custody setup.
- The HD path for ML-DSA-65 keys, which will change as part of the Ledger work.
- Whether your chain can upgrade in Q2, and what would stop it.
- The importance of MPC to your key management operation
- Which other signature schemes you expect to need over time

**To be decided (see [Cosmos Hub Migration Deep Dive](#q2-2027--cosmos-hub-migration-deep-dive)):**

- Optimal validator set sizes.
- Block and transaction size limits.
- The order of steps on the Hub in Q2, pending testnet feedback.
- How to handle accounts that cannot or do not re-key, and when secp256k1 keys are retired.

### Call For Feedback

Read the parts that apply to you and tell us what would not work for your setup.

- **If you run a validator:** which signer or HSM you use, whether you use a remote signer, and whether anything would stop you from rotating keys. *We do not plan to support threshold signers in cosmos/kms at this time.*
- **If you are a custodian or an exchange:** whether your setup can sign the account re-keying message, including any MPC or HSM vendor or approach you depend on.
- **If you run a chain:** which CometBFT, SDK and ibc-go versions you are on, which relayer you use, and when you could upgrade.
- **If you build a wallet, explorer or app:** whether you can support ML-DSA-65 signing and account re-keying before Hub enablement, and what blocks you.
- **If you operate relayers:** which relayer and version you run, on which channels, and whether you can upgrade before Hub enablement.

**Send your feedback:** Please send feedback [through this form](https://docs.google.com/forms/d/e/1FAIpQLSfQ7eWu7oR4T86CRx1VG8zZvgRw0i4nnkZy-L7WnW4bzZpBqQ/viewform) by January 5th.

#### Testnet Participation on the Cosmos Hub

We also need real validator, wallet, and exchange setups on the testnets in February and March for the Cosmos Hub. Please let us know [if you would like to participate in the testnets using the same form](https://docs.google.com/forms/d/e/1FAIpQLSfQ7eWu7oR4T86CRx1VG8zZvgRw0i4nnkZy-L7WnW4bzZpBqQ/viewform).

### How We Will Keep You Updated

We will share a monthly update in the first week of each month, starting in January 2027. These updates will share any key progress and notable deviations from the timeline or approach as described below.

These updates will go to validator, exchange, custodian, and chain email lists as well as the dedicated [GitHub page we have created for the PQ Roadmap](https://github.com/cosmos/security/blob/main/PQROADMAP.md). The updates will also be shared on the [Cosmos Labs X account](https://x.com/cosmoslabs_io) and the dedicated working group Slack.

## EOY 2026 – Prep Phase

### Existing Behavior

Earlier this year, we added ML-DSA-65 as a supported signature type in CometBFT and for user accounts in Cosmos SDK v0.55, and created a corresponding SDK message type for validator key rotation. This work was done as a first step towards unblocking alternate key types in existing SDK networks, and is the cornerstone of our plans for post-quantum cryptography in the Cosmos ecosystem.

However, we have a few gaps that still need to be addressed in the software before chains can actively migrate. Namely, we need to close the gap on user account re-keying, which was not included in the previous release, and we need to make changes to IBC to ensure cross-chain interop is not disrupted during and after key rotations.

Below is our roadmap containing our intended technical direction along with rough timelines for each phase.

### Cosmos SDK User Account Re-Keying MVP

By the **end of the year**, we expect to fully close the loop (*shipped on main*) on user account re-keying intended to allow people to migrate to the ML-DSA-65 key type. Though we previously shipped validator key rotation, we opted not to define a built-in re-keying mechanism for user accounts, and we’re planning on changing that.

We evaluated three main options on the user side when thinking through how account re-keying should work.

First, we could do nothing (as we’ve done so far), which is the best option for gradual adoption. It preserves all existing on-chain and off-chain behavior with secp256k1 keys, and gives users the option to create new accounts with the ML-DSA-65 key type. Though this seemed like the right path at the time, the rapid advance of AI in mathematics and the inevitable progress of quantum computing have led us to conclude that the timeline for migration needs to be more urgent.

We can no longer design for optional opt-in, but need a solution for wholesale adoption, and although it’s technically possible for users to create new accounts and migrate funds themselves, it would necessitate large-scale unstaking and restaking, causing massive churn and potentially dangerous circumstances for chains. For these reasons, we decided that an on-chain key migration primitive needs to be built for user accounts.

Having established that we need a migration path for users' existing keys that doesn’t involve brand-new accounts, we are left with the fundamental problem of the SDK’s account assumptions. Cosmos chains generally assume that the account address of a user is equal to the hash of that account’s public key.

Our second option would be to keep this requirement going forward. That would mean a migration of all on-chain state associated with an account address to a net-new account address. This is functionally equivalent to the existing scenario, except that all SDK state associated with an existing account would need to be sent to a new account address.

We don’t like this option as the implementation of it is extremely complicated. There is no modular account lookup in the SDK. Many modules use the account address in the key portion of their module-specific key-value storage layer, and a migration message changing ownership of resources between two separate accounts would need to be built into every module, including those outside the SDK, in order to work. For this reason, we don’t think a backend state migration is a good approach.

The final option is to implement account re-keying. This already exists in some other blockchains and has an open ADR in the SDK from many years ago. The idea is to create a lookup that can be used when determining which keys are allowed to sign for an account address. This implies that the address of the signer is not always equal to the hash of the keypair which is doing the signing. The on-chain implementation of this is much simpler in comparison to the above option. It mainly exists as a permissions check in the AnteHandler for the x/auth module and a storage method for associating account addresses with the public key that is allowed to sign for them. This mechanism is not specific to ML-DSA-65. Because the address no longer depends on the key, an account can later be re-keyed to another key type the chain supports, without changing its address or moving funds.

However, this will likely require a lot of changes across the application space. Apps will now need to make a query for the proper account address of a key instead of being able to deterministically construct the proper address locally. We think this is the best tradeoff considering the risk of providing no migration primitive or the complexity of moving module state. This also closes the loop on the validator rotation feature by allowing validators to rotate their operator accounts, which are just regular user accounts associated with their identity and staking rewards.

We’re currently working on the user account re-keying spec definition in the SDK’s [ADR-034](https://github.com/cosmos/cosmos-sdk/pull/27072), so feel free to let us know if the proposed behavior changes in the application space present unacceptable barriers to adoption for your use case.

### SDK v0.55 Release Family Finalized

We have finalized all of the components of the [Cosmos SDK v0.55 release family](https://docs.cosmos.network/sdk/latest/release-family), so chains may begin upgrading to it if they haven’t already. Note that the Cosmos SDK v0.55 release family is not fully PQ-enabled. The first fully PQ-enabled release will be Cosmos SDK v0.56 (more below). But we strongly recommend chains use this time to update to v0.55 anyway because this will make next year’s PQ update much easier. The difference between v0.55 and v0.56 will only be what’s required for PQ.

## Q1 2027 – Testing and Performance Optimization

### Full PQ Release Candidates (Cosmos SDK v0.56 Release Family) Available – Early Q1

In **early Q1 2027**, we will publish a set of release candidates for Cosmos components that will support all features required for a complete transition to PQ consensus and PQ user accounts. This includes generation, verification, and usage of ML-DSA-65 keys for user and validator accounts, and account re-keying wherever necessary across Cosmos SDK, CometBFT, CosmWasm, and IBC. This release family is required to become PQ-ready, since IBC optimizations may require it. The full table is below. Together, these versions are the Cosmos SDK v0.56 release family.

| **Component** | **Planned Full PQ Version** |
|---|---|
| **Cosmos SDK** | v0.56.0 |
| **CometBFT** | v0.40.0 |
| **ibc-go** | v11.4.0 (or v12.0.0 if breaking changes are required) |
| **Hermes** | v1.14.0 |
| **tendermint-rs** | v0.42.0 |
| **wasmd** | v0.90.0 |
| **Cosmos EVM** | v0.9.0 |
| **cosmos/kms** | v0.1.0 |

*Minor notes:*

1. *ML-DSA-65 accounts are available in Cosmos SDK v0.55, but it doesn’t include account re-keying, so migrating a live network to PQ accounts for users is likely not practical with that release.*
2. *ML-DSA-65 signature verification is available in cometbft v0.40.0+ and v0.38.26+, so theoretically networks running release families could maintain IBC connections to PQ chains. But we believe that practically verifying cometbft signatures may also require optimizations to IBC that may or may not be breaking, so we don’t want teams to bet on prior release families being sufficient*
3. *This will include a compatible release of Cosmos EVM, but it may not have PQ-secure EVM accounts. We will be following the upstream Ethereum roadmap for making EVM accounts PQ-secure, which may happen later and, as a result, will come to Cosmos in a later release at a later date.*

### Client Libraries, Wallets and Infrastructure Updated – Mid Q1

If you have a user application in the Cosmos ecosystem, you will likely be most impacted by the ADR-034 account re-keying feature. This section outlines the changes we’re planning to application-level tools and libraries (e.g., wallets and client libraries) to facilitate the change.

#### PQ HD Path

We will standardize all key-generation tooling (Cosmos SDK, CosmJS, wallets, etc.) on a new HD path scheme parameter uniquely reserved for use by ML-DSA-65 keys (e.g., [Project Eleven's PQHD](https://pqhd.projecteleven.com/) as demonstrated [in this PR](https://github.com/cosmos/cosmos-sdk/pull/26872)). We will select whatever the industry-wide standard / best practice becomes among other networks selecting ML-DSA-65 for accounts.

#### A New PQ Wallet from Cosmos Labs Korea

Cosmos Labs Korea is developing a new open-source, non-custodial wallet with support for PQ accounts. The objective is to ensure that users have at least one supported wallet option capable of performing ML-DSA-65 account re-keying ahead of ML-DSA-65 enablement on the Hub.

The wallet will be released under an open-source license for Cosmos chains and other widely used networks. Private keys will be generated and stored exclusively on the user's device. The wallet will not rely on social login, multi-party computation (MPC), or cloud-based key backup. Neither Cosmos Labs Korea nor any affiliated entity will have access to users' private keys or the technical ability to sign transactions on their behalf or independently recover their accounts under any circumstances.

A beta release with ML-DSA-65 key support and account re-keying is planned for the testing period in February 2027, so that chains, developers and users can test it on the post-quantum testnets alongside the release candidates. A more complete release schedule and the list of supported networks will be published separately by Cosmos Labs Korea.

Users will be able to generate ML-DSA-65 keys in the wallet. Ledger support will follow once the Cosmos Ledger app is updated. The wallet will implement two simple safeguards to protect users against the risk of having a key compromised due to reuse:

- Abiding by the [PQ HD path scheme](#pq-hd-path) chosen above.
- Nudging users to create new seed phrases.

We encourage other wallets to do the same, and to support ML-DSA-65 signing and the ADR-034 re-keying message before ML-DSA-65 is enabled on the Hub. We will work with wallet providers directly.

#### CosmJS Library

CosmJS will need to support the new key type for both signing and verifying with ML-DSA-65 keys. This is a routine change which already has supported patterns, but the re-keying feature introduces some new behavior.

- **Facilitating re-keying:** We will provide a reference implementation for constructing the transaction that re-keys an account from a classical key to an ML-DSA-65 key. Portions of the re-keying message will need to be signed by the two accounts involved (the original key and the new key). The signatures will support the existing signing methods, Amino and Direct, so there won’t be any new primitives, but the construction of a correct message will be a combination of two transaction-like objects.
- **Supporting accounts after re-keying:** Apps will need to do a new account lookup in order to determine if the address they’re signing for is different from the hash of the public key. This assumption, which will not be valid for re-keyed accounts, is baked into various portions of CosmJS today and will be moved into helper functions, since the lookup is now required everywhere.

#### Ledger

Ledger support for ML-DSA-65 accounts will be built as well. We will coordinate with the Zondax team who maintain the Cosmos Ledger app. We don’t have a timeline for this yet.

We’ll release more details about the Ledger integration as they become available.

#### Mintscan and Other Block Explorers / Indexers

Mintscan will be upgraded to recognize ML-DSA-65 validator keys and re-keyed user accounts. Other block explorers, staking dashboards and related infrastructure providers will need to implement equivalent support to ensure that validator and account information remains correctly represented following migration. Indexers and data pipelines that derive addresses from public keys will need to look up the account's current key after re-keying.

### Testing and Performance Optimization – Mid-Late Q1

It will be crucial to have ecosystem-wide participation in the testing of these candidates in testnets and on the various validator infra setups. The bulk of **February and March** should be dedicated to testing on the chain level, the wallet level, account re-keying, validator key rotation and infra/signing support, etc. Any findings from this will be rolled into future release candidates until we have shown successful network operations on a large scale.

Specifically, we’ll be looking to ensure that global networks of ~180 validators can successfully produce blocks with transactions when their entire validator set and supporting API/non-validating nodes are using ML-DSA-65. This will require extensive testing because ML-DSA-65 validator signatures are ~50x larger than validator signatures today.

We will be conducting testing ourselves, but also looking to the community to get feedback on:

- Issues seen during operation at the individual validator level
- P2P behavior during normal and high traffic periods
- Chain behavior during and after key rotations for large, distributed validator sets
- Interop behavior when relaying for mixed key type validator sets and when handling the much larger block sizes

Depending on the results of the testing, there may be an iterative process of performance optimization on testnets with release candidates throughout February and March. We will coordinate most of our work around the Cosmos Hub and chains connected with the Hub through IBC.

In particular, we expect we will need to optimize IBC performance at minimum. Originally, when ibc-go was written, the size of the Ed25519 validator public keys did not present challenges in terms of space in transaction formats. This likely impacted the thinking around the contents of client updates since it was low-cost to include duplicate information in the form of validator pubkeys. However, on networks such as the Cosmos Hub, which has ~180 active validators, the new ML-DSA-65 format would cause IBC client update messages to be around 1.3 MB in the current format. This will break many things throughout the stack, including mempool transaction byte limits, as well as making relaying much more expensive in terms of the gas required to land updates.

Fortunately, there are a few easy redundancies in the client update format we can eliminate without sacrificing any of the security properties of the protocol. There are also more drastic changes we could make, such as sending Merkle proofs against the validator set Merkle tree instead of fully identifying via public key, but solutions in this direction would likely require modifications to CometBFT as well, and we intend to avoid making consensus-level changes unless we need to.

These are the types of performance optimizations that might be required in IBC and elsewhere across the stack to handle the impact of larger signatures. We will aim to complete this process by the end of Q1.

## Q2 2027 – Ecosystem Migration

### Final Releases Cut – Start of Q2

At the **beginning of Q2**, we should have high enough confidence in our release candidates to cut final releases for all of the above-mentioned software. Once this happens, we will coordinate between the core set of participating chains to facilitate version bumps and upgrades.

The **bulk of Q2** will likely involve facilitating and waiting for chain upgrades.

### PQ Consensus Enablement and Validator Rotation – Throughout Q2

![PQ-ready (stage 1, verification) comes before PQ-enabled (stage 2, migration); a chain becomes PQ-enabled only once every counterparty is PQ-ready](resources/pqroadmap/pq-ready-vs-pq-enabled.png)

***PQ-ready (verification).*** The chain can stay connected over IBC to counterparties whose validators use ML-DSA-65. It runs nodes with software from the Cosmos SDK v0.56 release family, including CometBFT and ibc-go versions that can decode and verify ML-DSA-65 validator keys; its `max_tx_bytes` and `block.max_bytes` admit the larger client update and misbehavior messages, and the relayers on its channels support ML-DSA-65. Becoming PQ-ready does not change the chain’s own validator keys.

***PQ-enabled (migration).*** The chain enables the ML-DSA-65 key type through consensus params, then its validators rotate and accounts re-key. Validators do not need to coordinate key rotation. Each validator can rotate on its own schedule.

The chain becomes PQ-secure at the consensus level once validators holding more than ⅔ of voting power sign with ML-DSA-65 keys.

A chain should not become **PQ-enabled** until every counterparty it intends to keep connected is **PQ-ready**. IBC counterparty chains do not need to migrate their own validators to stay connected to PQ-enabled networks. They only need to meet the PQ-readiness requirements described above.

![A PQ-enabled chain stays connected to PQ-ready chains but disconnects from chains that are not PQ-ready; PQ-ready and non-PQ-ready chains stay connected to each other](resources/pqroadmap/ibc-connectivity.png)

### User Account Migration – Throughout Q2

Users will be able to create new PQ accounts with the upcoming [wallet described above](#a-new-pq-wallet-from-cosmos-labs-korea), as well as any other ecosystem wallets that decide to support PQ keys. Users can sign with new ML-DSA-65 accounts on networks running Cosmos SDK v0.55 or newer, and can re-key existing accounts on networks running Cosmos SDK v0.56 or newer. In both cases, the network must enable the ML-DSA-65 key type (i.e., become **PQ-enabled** as described in [PQ Consensus Enablement and Validator Rotation](#pq-consensus-enablement-and-validator-rotation--throughout-q2)).

After creating a new key, the user will be able to decide whether and how to migrate their accounts. There are two mechanisms for migrating:

- **Manual state migration:** The user leverages their old key to send all relevant assets and permissions to a separate account controlled by their new PQ key. At the end of this process, the user has a new address.
- **Re-keying:** The user signs a transaction that gives their new PQ key permission to sign transactions on behalf of their existing account and optionally deprecates their old key. At the end of this process, the user has the same address. (See [Cosmos SDK User Account Re-Keying MVP](#cosmos-sdk-user-account-re-keying-mvp) above.)

Users may complete migration in any wallet that supports ML-DSA-65 and ADR-034 account re-keying. Migration is each user's own decision and action. Neither Cosmos Labs nor Cosmos Labs Korea will migrate accounts, or hold or move funds, on a user's behalf, and no particular wallet is required.

## Q2 2027 – Cosmos Hub Migration Deep Dive

We plan to coordinate the broader ecosystem transition around the Cosmos Hub. Given its status as one of the largest networks with roughly 180 active validators, alongside extensive IBC connectivity, most problems will show up on the Hub first. Connected chains should aim to be at least PQ-ready before the Hub's PQ-enablement proposal (see [Hub Migration Sequence](#hub-migration-sequence) below), with the Hub migration targeted for the end of H1 2027.

### Hub Migration Sequence

We expect the Hub to migrate in this order. Steps 1 and 3 will be submitted as governance proposals. Note that timing may adapt based on observations during Q1 testing.

1. **Become PQ-ready by upgrading to the Cosmos SDK v0.56 release family (April, or once final releases are cut).** The Hub upgrades through a standard governance proposal. Validator keys and user accounts do not change in this step.
2. **Verify counterparty readiness (April to May).** We will check that connected IBC chains meet the PQ-ready requirements.
3. **Become PQ-enabled through a governance proposal that enables ML-DSA-65 (May).** Counterparty chains must be PQ-ready before the proposal executes.
4. **Rotate validator keys (May to June).** Validators rotate their consensus keys on their own schedule. The Hub is PQ-secure at the consensus level only once validators holding more than ⅔ of voting power sign with ML-DSA-65 keys.
5. **Re-key user accounts (May to June).** Users, custodians and exchanges re-key their accounts to ML-DSA-65. Addresses and balances stay the same and no funds move.

### Impacts for Connected Chains

Chains connected to the Hub over IBC that want to stay connected need to be PQ-ready before the Hub's proposal to enable ML-DSA-65 takes effect (expected May). They do not need to rotate their own validator keys at that point. The specific requirements, including the [Cosmos SDK v0.56 release family](#full-pq-release-candidates-cosmos-sdk-v056-release-family-available--early-q1), relayer updates and transaction size limits, are in [PQ Consensus Enablement and Validator Rotation](#pq-consensus-enablement-and-validator-rotation--throughout-q2).

If a chain is not PQ-ready in time, its connection to the Hub breaks. An IBC light client reads the full set of the other chain's validator keys, including validators that did not sign. So once a single Hub validator rotates to an ML-DSA-65 key, light clients that have not been updated will reject Hub updates, and IBC transfers with the Hub stop until the chain upgrades.

After rotation, a Hub client update could exceed the 1 MB default transaction limit on many chains (see [Testing and Performance Optimization](#testing-and-performance-optimization--mid-late-q1)). We will publish recommended limits after the testnets.

### IBC Eureka (Cosmos Hub to Ethereum)

Separately, we will be working on upgrading the IBC Eureka bridge between the Hub and Ethereum to support ZK proofs for headers that contain ML-DSA-65 validator signatures. The existing bridge between the Cosmos Hub and Ethereum uses the SP1 prover over light client updates and only does ZK proof verification directly on Ethereum Mainnet.

This means the proofs that land on Ethereum do not directly contain the public keys of Hub validators, and there should be no size or gas usage impact on the Solidity components.

The main challenge for the zk-tendermint implementation is to work around the absence of ML-DSA-65 precompiles in the SP1 prover. In other words, we need to ensure that the speed of generating proofs for ML-DSA-65 signatures does not increase the time to bridge so much that user experience is impacted. Under the current proof-based design, rough initial benchmarks under ideal conditions show that proving a Hub header signed with ML-DSA-65 takes about 30 to 50% longer and uses about 8 to 10 times the prover gas.

### Considerations for Hub Validators

- **Key Rotation Scheduling:** Prepare infrastructure early to execute rotation shortly after the enablement proposal executes on-chain.
- **Remote Signing Constraints:** Remote signing setup is supported via cosmos/kms. Note that *we do not plan to support threshold signers in cosmos/kms at this time*.
- **Consensus Address Shifts:** Rotation changes your consensus address (`cosmosvalcons…`). Ensure internal alerting, monitoring systems, and telemetry tools are updated prior to executing rotation. Operator addresses (`cosmosvaloper…`) and active delegations remain unchanged.
- **Operator Account Re-Keying:** Operator accounts re-key to ML-DSA-65 via the standard user account re-keying flow.
- **Active Set Sizing:** Because signature overhead directly impacts block payload and client update sizes, we are actively evaluating adjustments to the active validator set size.
- **Testnet Requirements:** We expect validators to participate in testnet dry-runs during February and March using production-like KMS and HSM configurations.

### Considerations for Exchanges and Custodians

After re-keying, an address can no longer be derived from its public key, so deposit tracking and signing flows must look up the account's current key ([ADR-034](https://github.com/cosmos/cosmos-sdk/pull/27072)). Test re-keying with your MPC or HSM vendor on the February and March testnets.

### Considerations for Node Operators and Infrastructure Providers

Beyond executing standard binary upgrades alongside network governance, non-validating node operators do not need custom software additions.

However, total signature bytes per block will grow from ~19 KB to roughly 600 KB once full validator migration occurs, placing higher demands on storage, P2P propagation, and network throughput. Operators are encouraged to join the February and March testnets to measure local hardware performance under load.

For explorers, indexers and data pipelines, see [Mintscan and Other Block Explorers / Indexers](#mintscan-and-other-block-explorers--indexers).

## Conclusion

This process will require involvement across the ecosystem and will need to be carefully validated in testnets and out-of-band load tests in order to anticipate the effects of the change in signature type at scale.

While we can’t necessarily control the pace of others, we will nonetheless attempt to capitalize on the urgency of this work and communicate a target of the **end of H1 2027** for Hub migration.
