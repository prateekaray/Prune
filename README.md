<div align="center">
🪓 PRUNE
The Voxel-Octagon Protocol
A peer-to-peer spatial voxel ledger engineered to survive both Cryptographically Relevant Quantum Computers and Artificial Superintelligence.
> "NSA Urges Immediate Acceleration to Post-Quantum Cryptography After Frontier AI Labs Uncover Weaknesses in Elliptic-Curve Standards" — December 2, 2026
> 
</div>
Why every existing blockchain is living on borrowed time
Modern blockchains were designed for an adversary that runs classical servers and thinks at human speed. Patching ECDSA with a lattice signature doesn't fix that—it bolts a steel door onto a wooden shed while your opponent walks straight through the walls.
PRUNE is built from scratch for two simultaneous adversaries:
 * Adversary Q (Fault-Tolerant Quantum Computer): Breaks ECDSA/EdDSA via Shor’s algorithm, halves hash preimage security via Grover’s algorithm, and threatens mathematically young algebraic post-quantum schemes (remember SIKE getting cracked on a single CPU core in an hour).
 * Adversary A (Artificial Superintelligence): Does not need to break cryptography at all. It drains Turing-complete DeFi via 500-step flash-loan exploits synthesized in milliseconds, predicts deterministic leader schedules epochs ahead for near-zero-variance MEV, out-optimizes humans in PoW ASICs and PoS capital accumulation, and captures token-weighted DAOs.
PRUNE does not assume humans will outsmart an ASI. It shrinks every blast radius into an isolated local chunk, segregates hardware into weight classes so datacenters cannot bully edge devices, pays rival AI agents more to smash exploits than an attacker can afford to bribe them, blinds strategic foresight with real physical noise, and amputates corrupted branches automatically.
Architecture at a Glance
+-------------------------------------------------------------------------+
|  LAYER 4: MULTIVERSE RECOVERY (Chaos Seeds & Nexus Pruning)             |
|  RF Atmospheric + Thermal + Optical Noise --> Commit-Reveal + VDF       |
|  Equivocation / Divergence? --> Sovereign Chunks Auto-Prune Bad Branch  |
+-----------------------------------+-------------------------------------+
                                    |
+-----------------------------------v-------------------------------------+
|  LAYER 3: PROOF-OF-OCTAGON (Adversarial Consensus)                      |
|  [Flyweight <=2GB]  +  [Middleweight 8-32GB]  +  [Heavyweight >=128GB]  |
|  2/3 Quorum in ALL THREE Divisions + 3-Round AI-vs-AI Sparring Arena    |
+-----------------------------------+-------------------------------------+
                                    |  Opaque Portal Hops (2% of tx volume)
+-----------------------------------v-------------------------------------+
|  LAYER 2: REDSTONE VIBE-CONTRACTS (Decidable Execution)                 |
|  Human Vibe Spec --> Untrusted AI Compiler --> Loop-Free Logic DAG      |
|  Hardwired Bedrock Invariant Gate (Zero Reentrancy, Zero Unbounded Loop)|
+-----------------------------------+-------------------------------------+
                                    |
+-----------------------------------v-------------------------------------+
|  LAYER 1: WORLD-SEED VOXEL CHUNKS (Pure Hash Bedrock)                   |
|  3D Lattice (x, y, z) of Isolated Local State + Burn-After-Mining OTS   |
|  SHA3-512 / BLAKE3-512 WOTS+/XMSS (9.28 KB sigs stay local, zero bloat) |
+-------------------------------------------------------------------------+

Core Mechanisms
1. Sovereign Voxel Chunks & Portal Hops (Minecraft Intuition)
Single-player Minecraft doesn't simulate water physics ten million blocks away. Neither does PRUNE.
 * No Global State Trie: Every user, vault, or app lives inside a localized Sovereign Chunk at coordinate (x, y, z) \in \mathbb{Z}^3, derived deterministically from the genesis World Seed.
 * Opaque Portal Hops: Cross-chunk value moves via a 4-phase atomic lock/claim envelope containing only a salted commitment hash h = H(m \parallel r \parallel \mathbf{c}_B \parallel \text{nonce}), value tier, and inclusion proof. Internal chunk balances and logic never touch a global mempool.
2. Burn-After-Mining Keys (Pure Hash Bedrock)
Elliptic curves and algebraic lattices are banned entirely. PRUNE runs strictly on 512-bit hash functions (SHA3-512 + BLAKE3-512) using Winternitz One-Time Signatures (WOTS+) anchored in height-16 Merkle trees (65,536 single-use keys per root, rolling forward automatically).
 * One use, then it breaks: Like a 1-durability wooden pickaxe, every leaf key burns permanently on use.
 * 256-bit post-Grover security: Full high-security signatures are 9,504 bytes (~9.28 KB).
 * Why signature bloat vanishes: On a global chain at 10,000 TPS, 9.5 KB signatures demand 95 MB/s (~3.0 PB/year), killing decentralization. In PRUNE, 98% of state diffs settle inside local chunks and only cross-chunk Portal Hops (\rho \approx 0.02) hit Octagon validators: 1.9 MB/s—easily handled on home fiber.
3. Proof-of-Octagon Consensus (UFC Intuition)
You never put a 125-lb Flyweight in the cage with a 265-lb Heavyweight. PoW and PoS do that every block.
 * Hardware Weight Classes: Nodes register into Flyweight (phones/SBCs, \le 2 GB RAM), Middleweight (desktops/consumer GPUs, 8\text{–}32 GB), or Heavyweight (datacenters, \ge 128 GB). Heavyweight Sybil farms spinning up virtualized Flyweights get crushed by RTT network triangulation (w_{\text{eff}} = 1/\sqrt{m_{\text{cluster}}}), non-parallelizable sequential timing bounds, and a 15% per-vendor TEE cap.
 * Multi-Division Finality: High-value Portal Hops and contract deployments require \ge \frac{2}{3} agreement from all three divisions independently. Owning 95% of Earth's datacenter compute still buys zero unilateral finality.
 * 3-Round Adversarial Sparring & "Performance of the Night": High-value hops and contract upgrades enter a timed mempool octagon against k = 12 randomly assigned Challenger Nodes (including autonomous hunter-killer AI agents). If a Challenger finds a counterexample breaking an invariant, the proposer's bond (B_p = 0.50 V) is slashed and the winning Challenger takes R_{\text{KO}} = 0.4375 V—over 5× larger than the maximum bribe (\beta_{\max} < 0.0833 V) the attacker could afford to pay each Challenger. Snitching on a rogue ASI is the unique strict Nash equilibrium.
4. Chaos Seeds & Nexus Pruning (Multiverse Intuition)
 * Blinding Doctor Strange: Deterministic VRFs let a superintelligent simulator model future epochs. PRUNE generates every epoch's Chaos Seed (\Omega_e) by mixing non-deterministic physical-layer entropy (RF atmospheric noise, silicon thermal jitter, optical shot noise) through a slashed commit-reveal window into a Verifiable Delay Function (\Delta_{\text{VDF}} > T_{\text{rev}}). One honest physical sensor breaks multi-epoch foresight.
 * Automated Timeline Pruning: If a regional 51% capture, division equivocation, or conservation violation occurs, a cryptographic Nexus Event proof propagates. Honest chunks don't halt or wait for a governance vote—they automatically sever Portal bridges to the corrupted branch, leaving the attacker trapped in an illiquid, isolated fork while honest sub-economies keep running.
5. Redstone Vibe-Contracts (Decidable Execution)
By Rice's Theorem, Turing-complete smart contracts (EVM/WASM) are structurally indefensible against an ASI fuzzer. PRUNE bans arbitrary imperative bytecode and embraces untrusted AI synthesis backed by decidable hardware-style gates:
 * Developers write declarative Vibe Specs stating intent and hard Bedrock Invariants.
 * An AI compiler synthesizes a loop-free combinational Redstone DAG (depth \le 256, zero unbounded loops, zero external callbacks/reentrancy).
 * A deterministic SMT/SAT verifier checks every possible input path, and a hardwired Bedrock Invariant Gate physically vetoes any state transition that violates the declared rule.
# Human-Readable Vibe Spec: Rate-Limited DAO Vault
vibe_contract: TreasuryVault_v1
registers:
  balance: uint128
  epoch_start_balance: uint128
  current_epoch: uint64
  epoch_outflow: uint128

bedrock_invariants:
  - balance' <= balance + deposit_inflow
  - epoch_outflow' * 20 <= epoch_start_balance'   # Hard 5% per-epoch drain ceiling
  - current_epoch' >= current_epoch

Because epoch_start_balance pins on the first tick of each epoch and the Redstone circuit has zero external callbacks, even a 500-step flash-loan sequence with 10^9 borrowed tokens mathematically cannot extract more than 5% of epoch-start reserves.
Quickstart (Reference Simulator)
Don't trust a whitepaper. Clone the discrete-event simulator and try to break it.
git clone https://github.com/kyrelvian/prune-protocol.git
cd prune-protocol
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

1. Run the Multi-Agent Red-Team Arena
Launch a 10,000-chunk voxel network and unleash the three built-in adversarial agents (Red-MEV, Red-Formal, Red-Sybil) against Proof-of-Octagon:
python3 sim/run_octagon.py --chunks 10000 --epochs 50 --red-team all

2. Compile & Formally Verify a Redstone Vibe-Contract
Synthesize a loop-free Redstone DAG from a Vibe Spec and verify all Bedrock Invariants via Z3:
python3 redstone/compile.py specs/treasury_vault.vibe.yaml --verify-smt

3. Spin Up a Local Flyweight Testnet Node
Requires < 2 GB RAM (tested on Raspberry Pi 5 and Android/Termux):
python3 node/flyweight.py --world-seed genesis_v1 --entropy-src thermal,sdr

How PRUNE Compares
| Dimension | PRUNE | Bitcoin (PoW) | Ethereum (PoS) | Lattice PQ Chains |
|---|---|---|---|---|
| Quantum Security | Pure 512-bit Hash (256-bit post-Grover) | Vulnerable (secp256k1) | Vulnerable (BLS/secp256k1) | Relies on young algebraic lattices |
| ASI Resilience | Multi-Division Veto + AI Sparring + DAG VM | ASIC/energy convergence | Turing VM drains + PoS capital capture | Fixes signatures only; retains PoS & VM risk |
| Signature Bloat | Solved via locality (1.9 MB/s @ 10k TPS) | Small sigs (~7 TPS cap) | Global state trie growth | Severe (2.4–4.6 KB sigs broadcast globally) |
| Contract Safety | Decidable (acyclic Redstone + Bedrock Gates) | Safe, minimal script | Undecidable (billions drained) | Undecidable (EVM/WASM) |
| Governance | Zero token voting (sovereign opt-in fork choice) | Rough social consensus | Plutocratic / social | Token-weighted DAOs |
Radical Honesty: Open Problems (Help Break This)
Most crypto repos hide their failure modes behind buzzwords. Here are the five genuinely unsolved problems in PRUNE v1.0—PRs, formal disproofs, and adversarial simulations are explicitly welcome:
 * IoT Botnet Flyweight Sybils: RTT triangulation catches datacenter VM farms, not a nation-state or ASI covertly running Flyweight nodes on 10 million hijacked residential routers and Android phones without KYC.
 * Async Cross-Chunk UX: Synchronous atomic flash-composability (Ethereum style) is dead here by design. Building clean solver-backed UX and rollback guarantees across asynchronous Portal Hops is wide open.
 * Physical Entropy Driver Trust: Atmospheric radio noise is unforgeable, but OS drivers aren't. Hardening open-source hardware beacon pipelines against supply-chain firmware tampering needs real hardware hackers.
 * Nexus Griefing vs. Liveness: Automated Timeline Pruning always picks safety over liveness—which means an attacker willing to burn capital could try to trigger borderline divergences to fragment liquidity.
 * Loop-Free Expressiveness Ceiling: Banning unbounded loops kills reentrancy and ASI fuzzing, but makes CLOBs and complex iterative curves awkward to unroll into depth-256 DAGs.
Repository Layout
prune-protocol/
├── prune_whitepaper.pdf    # Full v1.0 formal specification & proofs
├── core/                   # World-Seed chunks, WOTS+/XMSS 512-bit hash keys, Portal Hops
├── octagon/                # Hardware weight classes, RTT triangulation, 3-round sparring
├── multiverse/             # Physical entropy commit-reveal, VDF, Nexus Pruning engine
├── redstone/               # Vibe Spec parser, loop-free DAG compiler, Z3 Bedrock verifier
├── sim/                    # Discrete-event simulator + Red-MEV / Red-Formal / Red-Sybil agents
└── specs/                  # Example Vibe-Contracts (TreasuryVault, ConstantProductAMM, Escrow)

Origin & Contact
I'm 16. I know basic Python, JavaScript, Go, and how games stay balanced when players try to break them. I built PRUNE by translating intuition from Minecraft chunks, UFC weight classes, and multiverse pruning into working simulations—and then letting autonomous red-team AI agents beat the design to pieces overnight until only the mechanisms that survived were left standing.
If you find an attack vector that breaks the game theory, the Redstone compiler, or the Portal Hop lock, open an Issue or email me directly.

