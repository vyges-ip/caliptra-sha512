# Caliptra SHA-512

SHA-512/384/256/224 cryptographic hash engine from the [CHIPS Alliance Caliptra Root of Trust](https://github.com/chipsalliance/caliptra-rtl).

## Features

- **Hash modes**: SHA-512, SHA-384, SHA-512/256, SHA-512/224
- **Block size**: 1024 bits (16 x 64-bit dwords)
- **Digest**: Up to 512 bits (8 x 64-bit dwords)
- **Rounds**: 80 per block
- **Bus**: AHB-Lite slave (32-bit external, 64-bit internal)
- **KeyVault**: Read client (key/block input) and write client (digest output)
- **PCR Vault**: PCR hash generation and signing hash output
- **Interrupts**: Error and notification (completion)
- **Security**: Zeroize, restore capability for incremental hashing

## Architecture

```
sha512_ctrl (AHB-Lite slave wrapper)
├── ahb_slv_sif (AHB adapter)
└── sha512 (wrapper)
    ├── sha512_core (1024-bit hash engine, 80 rounds)
    │   ├── sha512_w_mem (message expansion, 80x64-bit)
    │   ├── sha512_k_constants (80 round constants ROM)
    │   └── sha512_h_constants (initial hash values per mode)
    ├── sha512_reg (register file, PeakRDL generated)
    ├── kv_read_client (KeyVault read)
    ├── kv_write_client (KeyVault write)
    └── pv_gen_hash (PCR vault hash generation)
```

## Upstream

Extracted from [chipsalliance/caliptra-rtl](https://github.com/chipsalliance/caliptra-rtl) `src/sha512`. See `upstream.yaml` for commit tracking.

## License

Apache-2.0 — see [LICENSE](LICENSE).
