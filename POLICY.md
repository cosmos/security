# Release and Maintenance Policy for Core Stack Components

## Overview

This policy defines how Cosmos Labs maintains and supports the core Cosmos Stack components:

- **CometBFT**
- **Cosmos SDK**, including Enterprise Groups, Enterprise PoA and the other Go modules in the Cosmos SDK repository
- **Cosmos EVM**
- **CosmWasm (wasmd)**

The IBC components are maintained under LF Decentralized Trust, with Cosmos Labs engineers among the maintainers, and this policy does not cover them. IBC vulnerabilities are still reported through the [Cosmos bug bounty program](https://immunefi.com/bug-bounty/cosmos/information/).

---

## Supported Set

The **supported set** is one version of each component, tested together for compatibility and released together when a new version of one requires new versions of the others. Every version in the supported set is compatible with every other version in it, and every version in it receives bug fixes, new features and security patches. Each component ships patch releases on its own schedule.

The canonical list of supported and retiring versions, with their end-of-life dates, is maintained in Cosmos docs:

- [https://docs.cosmos.network/sdk/latest/release-family](https://docs.cosmos.network/sdk/latest/release-family)
- [https://github.com/cosmos/docs/blob/main/sdk/latest/release-family.mdx](https://github.com/cosmos/docs/blob/main/sdk/latest/release-family.mdx)

This file intentionally does not duplicate version lists or dates to avoid policy drift across multiple sources.

---

## Graduations and Retirement

- **Graduation:** a new version replaces the current version of a component only for an API-breaking change. When a new version requires matching versions of the components built on it, they release and graduate on the same day. A Cosmos SDK or CometBFT version does not graduate until a compatible ibc-go release exists.
- **Retiring versions:** the version a graduation replaces receives security patches only, with no bug fixes or new features, for three months, and then reaches end of life.
- **No minimum spacing:** graduations are not spaced a minimum time apart, so more than one version of a component can be retiring at once.
- **Notice:** each end-of-life date is published on the supported versions page on the day of the graduation, at least three months ahead, except when a security fix requires an immediate upgrade.

---

## Security Fixes

Security fixes take priority over every other rule in this policy. They ship as patch releases of the versions already in the supported set, even when a fix breaks the state machine or requires an API-breaking change, and we document any such break in the advisory. Retiring versions receive security patches in the monthly security release, and we decide case by case whether to fix an actively exploited vulnerability in a retiring version out of band.

Please read our [security policy](https://github.com/cosmos/.github/blob/main/SECURITY.md) for how vulnerabilities are reported, fixed and disclosed for the Cosmos Stack.

---

## End of Life (EOL) Notices

Current and historical EOL notices are maintained on the supported versions page in Cosmos docs:

- [https://docs.cosmos.network/sdk/latest/release-family](https://docs.cosmos.network/sdk/latest/release-family)

The supported set policy takes full effect with the post-quantum release set. Versions from the 2025.1 release family receive security patches until three months after that set ships.

CometBFT v1.x is not supported. That release line was retracted and is not part of the supported set.
