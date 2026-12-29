<div align="center">
  <a href="https://katachain.com">
    <img src="https://avatars.githubusercontent.com/u/373908229?v=4" alt="Kataflam" width="88" height="88" />
  </a>
  <h1>Kataflam</h1>
  <p>
    <strong>Deterministic Layer-1 Blockchain · Hybrid Post-Quantum Security · KataWasm Execution</strong>
  </p>
  <p>
    <a href="https://katachain.com">Website</a> &nbsp;·&nbsp;
    <a href="https://katascan.com">KataScan Explorer</a> &nbsp;·&nbsp;
    <a href="https://testnet.katascan.com">Testnet Explorer</a> &nbsp;·&nbsp;
    <a href="https://docs.katachain.com">Documentation</a> &nbsp;·&nbsp;
    <a href="https://x.com/katanetwork">X (@katanetwork)</a>
  </p>
</div>

---

### Protocol Overview

Kataflam (`KTFL`) is a Layer-1 blockchain engineered for fast deterministic finality, native token & DEX primitives, and post-quantum transaction authentication.

| Component | Specification |
| :--- | :--- |
| **Consensus** | KataBFT (~5s deterministic block finality) |
| **Execution VM** | KataWasm (Non-EVM, deterministic `FUEL` metering) |
| **Signatures** | Hybrid `Ed25519 + ML-DSA` (Post-Quantum Ready) |
| **Address Format** | Bech32 (`ktf1...` accounts, `ktfval1...` validators) |
| **Native Supply** | `210,000,000 KTFL` fixed cap · 50% base FUEL burn |
| **Token Standard** | `KRC-20` & native `.ktf` Name Service (KNS) |

---

### Live Infrastructure

- **Portal & DeFi:** [`katachain.com`](https://katachain.com) — Wallet, KataDEX Swap & LP, Validators, Two-Way Bridge
- **Block Explorer:** [`katascan.com`](https://katascan.com) & [`testnet.katascan.com`](https://testnet.katascan.com) — Blocks, TXs, KRC-20, KNS, KataScript IDE & Swagger API
- **Developer Docs:** [`docs.katachain.com`](https://docs.katachain.com) — Architecture, KataScript reference, and Node guides
- **Mainnet RPC:** `https://rpc.katachain.com` (`kataflam-mainnet-v1`)
- **Testnet RPC:** `https://rpc-testnet.katachain.com` (`kataflam-testnet-v1`)

---

### Quick Start (`@kataflam/sdk`)

```ts
import { KataflamProvider } from '@kataflam/sdk';

const provider = new KataflamProvider('https://rpc-testnet.katachain.com');
const status = await provider.getStatus();

console.log({
  chainId: status.chainId,
  height: status.height,
  burnedKtfl: status.burnedKtfl,
});
```

---

<div align="center">
  <sub>Built by <a href="https://katachain.com">Kataflam Blockchain Foundation</a> · Address prefix <code>ktf1</code> · Native ticker <code>KTFL</code></sub>
</div>