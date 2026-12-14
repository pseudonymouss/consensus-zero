# consensus-zero

**Consensus-Zero (Zero-Exposure)** is a privacy-preserving Byzantine Fault Tolerant (BFT) consensus protocol and reference implementation featuring **anonymous validator voting**, **epoch-scoped anti-double-vote nullifiers**, and **succinct $O(\log N)$ light-client verification**.

- **Whitepaper:** [`paper/WHITEPAPER.md`](paper/WHITEPAPER.md)
- **Language:** Pure Python 3.9+ (zero third-party dependencies)
- **License:** MIT (Anonymous)

---

## Core Ideas

1. **Zero-Exposure Anonymous Voting (LSAG over `secp256k1`):** Validators prove membership in the registered validator ring and sign candidate block hashes without revealing *which* validator cast the vote.
2. **Epoch-Scoped Nullifiers (Anti-Equivocation):** Each vote derives a deterministic nullifier $I = x_\pi \cdot H_D$ bound to `(epoch, round, validator_set_root)`.
   - Voting twice in the same `(epoch, round)`—even for conflicting blocks—produces the **exact same nullifier** and is immediately rejected.
   - Voting across different epochs produces **cryptographically unlinkable nullifiers** under DDH.
3. **Deterministic BFT Finality:** A block finalizes once it collects $Q = \lfloor 2N/3 \rfloor + 1$ valid anonymous votes with distinct nullifiers.
4. **Succinct Light Clients:** Light clients retain only the latest **156-byte `BlockHeader`**, verify `FinalityCertificate` transitions without downloading full blocks, and verify ledger state entries via $O(\log N)$ domain-separated SHA-256 Merkle proofs.

---

## Repository Layout

```text
consensus-zero/
├── paper/
│   └── WHITEPAPER.md            # Full protocol specification & security analysis
├── src/consensus_zero/
│   ├── curve.py                 # Pure-Python secp256k1 (Jacobian) + hash-to-curve
│   ├── ring_zk.py               # Epoch-scoped LSAG anonymous voting proofs
│   ├── merkle.py                # Domain-separated Merkle tree & O(log N) proofs
│   ├── protocol.py              # ConsensusEngine, AnonymousValidator, LightClient
│   └── simulation.py            # End-to-end simulation & adversarial attack tests
├── tests/
│   └── test_consensus_zero.py   # Unit & security tests
└── LICENSE
```

---

## Quick Start

No packages to install—just Python 3.9+.

### Run the Protocol Simulation & Benchmarks

**Windows (PowerShell):**
```powershell
$env:PYTHONPATH="src"
python -m consensus_zero.simulation
```

**macOS / Linux:**
```bash
PYTHONPATH=src python3 -m consensus_zero.simulation
```

### Run the Test Suite

**Windows (PowerShell):**
```powershell
$env:PYTHONPATH="src"
python -m unittest discover -s tests -v
```

**macOS / Linux:**
```bash
PYTHONPATH=src python3 -m unittest discover -s tests -v
```

---

## Measured Prototype Results (`N = 7`, `Q = 5`, Python 3.13)

| Metric | Value |
|---|---|
| Single Anonymous Vote Proof | 289 bytes |
| Finality Certificate (`Q = 5` + header) | 1,601 bytes |
| Light-Client Stored State | 156 bytes |
| Avg LSAG Sign / Verify (Pure Python) | ~112 ms / ~93 ms |
| Byzantine Double-Vote (Equivocation) | Detected & Rejected |
| Outsider Forgery | Rejected |
| Cross-Epoch Unlinkability | Verified |
"# consensus-zero" 
"# laptop" 
