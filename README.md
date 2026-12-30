# Opus Compose

This repository contains contracts that extend the core functionality of [Opus](https://github.com/lindy-labs/opus_contracts).

## Development

### Prerequisites

- [Scarb](https://docs.swmansion.com/scarb/docs.html)
- [Starknet Foundry](https://github.com/foundry-rs/starknet-foundry)

The versions of Scarb and Starknet Foundry are pinned in `.tool-versions`.

### Testing

The test suite relies on fork testing using mainnet. You will need to set the `NODE_URL` environment variable before running the tests.

```
export NODE_URL=https://starknet-rpc.publicnode.com
scarb test
```

## Addresses

### Mainnet

| Module | Address | Version |
| ------ | --------|---------|
| Archabbot | 0x073049e229f9302cf740be2f491447a1b728da2fe96e571a3a79c64224e121d5 | `main` |
| Rite - Topup | 0x0532327b1eb6e21c62cc7a5952a3573f3c50d9278ed66e108602618510bcee7d | `main` |
| Stabilizer [CASH-USDC.e] | `0x03dbe818c99cf6658f23ef70656d64cce650fdb97105b96876d7e421fa25a528` | `v1.0.0` |
| Stabilizer [CASH-USDC] | `0x0688065247d31828d0daf6336284489624930ab21a59c3d2f07fbe58651b1f34` | `v1.0.0` |
| Stabilizer Frontend Data Provider | `0x02618ba4d6821521fe2501ad1795b24ef896e108a5d54fdaa9e5f24dc78b81b2` | `main` |
| Stabilizer Estimator | `0x077492b0ee941ec8aa24688051ff5443e81ffa11243365554c09344db0f8b071` | `main` |
