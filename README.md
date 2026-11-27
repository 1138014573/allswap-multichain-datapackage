# Multi-Chain Cryptographic Address & Memo Validation Data Package

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Frictionless Data](https://img.shields.io/badge/Frictionless-Data%20Package-blue)](https://frictionlessdata.io/)
[![FAIRsharing](https://img.shields.io/badge/FAIRsharing-Record%20%239493-green)](https://fairsharing.org/9493)

A **Frictionless Data Package** (`datapackage.json`) containing deterministic address validation regexes, checksum specifications (`EIP-55`, `Bech32/Bech32m`, `Base58Check`, `CRC16`), and mandatory exchange memo/destination-tag flags across heterogeneous blockchain networks.

## Resources
- `data/chain-validation-rules.csv`: Tabular schema describing network IDs, checksum algorithms, memo requirements, validation regexes, and reference test vectors.
- **Standard Reference**: [FAIRsharing Record #9493](https://fairsharing.org/9493)
- **Web Reference**: [AllSwap Protocol](https://allswap.io/)

## Validation

Validate the `datapackage.json` and CSV schema locally using the Frictionless Python framework:

```bash
pip install frictionless
frictionless validate datapackage.json
```

## License
Licensed under **Creative Commons Attribution 4.0 International (CC BY 4.0)**.
