# Sunima Labs

> Privacy infrastructure for blockchain.

We are building [Sunima](https://sunima.uk) — a privacy-first execution layer for EVM chains, where balances, amounts and counterparty identities are encrypted on-chain by default.

## Currently live

- **Stage 1 — Paillier-based confidential vault** on Arbitrum Sepolia. Encrypted balances, deposits, withdrawals, and transfers between accounts.

## In progress

- **Stage 2 — EC-ElGamal migration on BN254**. Bringing per-operation gas down by ~10x while preserving homomorphic properties for encrypted balance arithmetic.

## What we publish

- Whitepaper, architecture notes and live deployments → [sunima.uk](https://sunima.uk)
- Public chain code → [`sunima-labs/sunima-chain`](https://github.com/sunima-labs/sunima-chain)

## Approach

We compose proven cryptographic primitives (Paillier, EC-ElGamal, TFHE, FROST) rather than invent new ones. Originality lives in the protocol-level design — governance, slashing, the matryoshka privacy hierarchy — not in the underlying cryptography.

---

*No tokens promised, no airdrop hints, no investor docs in this README. For real status see [sunima.uk](https://sunima.uk).*
