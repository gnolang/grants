# GnoTreasury Kit — Mainnet-Ready Composable Treasury, Streaming & Milestone Escrow Primitives for Gno.land

- **GitHub handle:** [@ngominhtam1998](https://github.com/ngominhtam1998)
- **Email:** ngominhtam1998@gmail.com
- **Links:**
  - GitHub: https://github.com/ngominhtam1998
  - Live `onyx-1` Namespace: `g1hgn99wf05pj3d6yuvmq8cpl30ph78ne8hah8m3`
  - Working Prototype 1 — StreamCask: [Repo](https://github.com/ngominhtam1998/streamcask) · [Live Console](https://ngominhtam1998.github.io/streamcask/) · [Onyx-1 Realm](https://onyx.testnets.gno.land/r/g1hgn99wf05pj3d6yuvmq8cpl30ph78ne8hah8m3/streamcask)
  - Working Prototype 2 — BountyForge: [Repo](https://github.com/ngominhtam1998/bountyforge) · [Live Console](https://ngominhtam1998.github.io/bountyforge/) · [Onyx-1 Realm](https://onyx.testnets.gno.land/r/g1hgn99wf05pj3d6yuvmq8cpl30ph78ne8hah8m3/bountyforge) · [Demo](https://youtu.be/J-uevAG93S4)
  - Working Prototype 3 — QuorumVault: [Repo](https://github.com/ngominhtam1998/quorumvault) · [Live Console](https://ngominhtam1998.github.io/quorumvault/) · [Onyx-1 Realm](https://onyx.testnets.gno.land/r/g1hgn99wf05pj3d6yuvmq8cpl30ph78ne8hah8m3/quorumvault) · [Demo](https://youtu.be/3PimCythBCk)

## Project summary

DAOs, grant committees, and developer teams launching on Gno.land mainnet need audited, zero-dependency, composable on-chain treasury infrastructure rather than ad-hoc custodial spreadsheets or single-purpose contracts.

Over the past two weeks on Gno v1.8 (`onyx-1`), I designed, tested (**125/125 `gno test` passing**), and deployed **three live on-chain treasury primitives** (`29` verified signed `onyx-1` transactions across 6 packages/realms, each cleanly separating stateless pure math `p/` packages from stateful `r/` custody realms):

1. **StreamCask (`p/streammath` + `r/streamcask`)** — Per-second `ugnot` streaming, cliff vesting, stepped milestones, and zero-dust prorated cancellation (`31/31` tests, 6 live TXs at blocks `#1,497,286–1,497,435`).
2. **BountyForge (`p/bountymath` + `r/bountyforge`)** — Multi-milestone escrow, globally unique SHA-256 deliverable proof registry, and Byzantine-tolerant M-of-N median arbiter dispute settlement with zero-dust conservation (`48/48` tests, 14 live TXs across 4 independent Bech32 wallets at blocks `#1,658,496–1,658,554`).
3. **QuorumVault (`p/policymath` + `r/quorumvault`)** — M-of-N multi-signature treasury with 128-bit overflow-safe value-scaled timelocks, O(1) two-bucket rolling epoch spending caps (eliminating 200% epoch-boundary double-drain bursts), and a guardian circuit breaker with quorum override (`46/46` tests, 9 live TXs at blocks `#1,659,072–1,659,179`).

**GnoTreasury Kit** turns these three independently working `onyx-1` prototypes into a **unified, mainnet-ready open-source Gno standard toolkit (MIT)**: adding cross-realm composition (so a `QuorumVault` multi-sig directly funds and governs `StreamCask` contributor payroll and `BountyForge` milestone grants), GRC20 + multi-denom native coin support, Go `math/big` differential fuzz verification, a zero-dependency TypeScript/Adena/RPC client SDK, and CI gas-budgeted regression suites.

### Goals and deliverables

1. **Unified Pure Math & Cross-Realm Composable Architecture (`p/treasurymath` + `r/quorumvault` / `r/streamcask` / `r/bountyforge`):**
   - Consolidate shared 128-bit overflow-safe arithmetic (`MulDivFloor`, `MulDivCeil`, zero-dust `SplitBps`, weighted two-bucket rolling epoch windows, canonical Bech32 signer validation, and JSON encoding helpers) into an importable pure library with zero external dependencies.
   - Add a clean **Cross-Realm Execution Interface** so an M-of-N `QuorumVault` proposal can atomically invoke `CreateStream`, `TopUp`, `Cancel`, `CreateBounty`, or `ApproveMilestone` without breaking `cur.Previous().Address()` anti-phishing caller verification.
   - Extend vault custody from single-denom `ugnot` to support **both native `chain/banker` coins and `grc20` tokens** with strict balance-delta and solvency invariants (`vaultBalance >= totalLiabilities`).

2. **Differential Fuzzing & Gno v1.8 Security Verification Suite:**
   - Implement a Go-side differential fuzz harness verifying 100% bit-exact parity of every pure math function across `1,000,000+` randomized boundary inputs up to `math.MaxInt64` against Go standard library `math/big`, ensuring zero overflow, zero underflow, and `0`-unit dust across all splits.
   - Add adversarial Gno VM filetests covering reentrancy/CEI ordering, cross-realm phishing (`OriginCaller` vs `Previous`), epoch-boundary double-drain attacks, arbiter collusion/outlier votes, SHA-256 replay attempts, and guardian key-loss liveness recovery.
   - Publish reproducible per-entrypoint gas baselines in CI against pinned Gno releases.

3. **Zero-Dependency TypeScript Client SDK (`@gnotreasury/sdk`) & Unified Integration Docs:**
   - Ship a lightweight MIT-licensed TypeScript client wrapping direct CORS ABCI JSON-RPC queries (`vm/qeval` & `vm/qrender`), deterministic BigInt off-chain mirrors of on-chain vesting/timelock/epoch formulas, Adena Wallet `DoContract` payload builders, and `gnokey maketx call` generators.
   - Standardize machine-readable JSON read endpoints (`GetStatsJSON`, `List*JSON`, `LookupProofJSON`) so indexers, block explorers, and `gnomcp` AI agents can consume treasury state without custom parsers.
   - Deliver step-by-step developer guides and runnable DAO integration templates (funding contributor streams and milestone bounties from a `QuorumVault` treasury).

### Impact on gno.land’s developer ecosystem

- **Reusable building blocks for every Gno DAO and grant program:** Any realm can import the pure `p/` math packages (streaming math, rolling epoch rate-limiting, median arbiter settlement) without inheriting custody risk, or compose directly with the deployed `r/` realms.
- **Raises security & testing standards for financial realms on Gno v1.8:** Demonstrates production patterns for `cur.Previous().Address()` caller auth, explicit solvency checks, `avl.Tree` + `seqid` O(log n) indexing, `math/big` differential verification, and native `gnoweb` `Render()` transparency.
- **Zero-backend UX out of the box:** Every realm exposes both human-readable `gnoweb` markdown views and CORS ABCI JSON getters consumed directly by static frontends and Adena Wallet — reducing onboarding friction for Gno dApp developers.

### Timeline and milestones

I am requesting **USD 12,000** across **3 verifiable 2-week milestones** (6 weeks total from approval):

| Milestone | Timeline | Deliverables & Verification Criteria | Amount |
| --- | --- | --- | ---: |
| **M1 — Unified Core, Cross-Realm Composition & Fuzzing** | Weeks 1–2 | Unified `p/treasurymath` package; cross-realm `QuorumVault -> StreamCask / BountyForge` execution; native multi-denom + `grc20` custody adapter; Go `math/big` differential fuzz harness (`1M+` cases, 0 dust); expanded Gno VM adversarial test suite (`160+` tests passing). | $4,000 |
| **M2 — TypeScript SDK, RPC Schema & Gas Benchmarks** | Weeks 3–4 | MIT-licensed `@gnotreasury/sdk` (zero runtime dependencies) with ABCI JSON-RPC queries, Adena `DoContract` & `gnokey` builders, and bit-exact BigInt off-chain previewers; standardized JSON RPC schema + `gnomcp` examples; CI gas-profiled `gno test` & filetest regression suite. | $4,000 |
| **M3 — Mainnet-Candidate Deployment, DAO Blueprint & Audit Hardening** | Weeks 5–6 | Live deployment & multi-wallet E2E transaction verification on latest Gno testnet/mainnet candidate (`onyx-1` / successor); end-to-end DAO payroll + bounty funding reference template; formal security invariant & threat-model documentation; review fixes from Gno engineering feedback. | $4,000 |

Every milestone will be delivered as an open-source MIT tagged release with reproducible local `gno test` / Go fuzz commands and verified live on-chain transaction receipts.

## Contributions or related work for gno.land (if applicable)

All three foundational prototypes are already open-source (MIT), tested locally with `gno test`, and deployed live on **`onyx-1`** under `g1hgn99wf05pj3d6yuvmq8cpl30ph78ne8hah8m3`:

1. **StreamCask** (`31/31` Gno VM tests PASS, 6 live `onyx-1` TXs):
   - Pure package: `gno.land/p/g1hgn99wf05pj3d6yuvmq8cpl30ph78ne8hah8m3/streammath` (Block `#1,497,286`, TX `vbS5qlyXbciBhnnGawrrH5PEVRSXM4r77uPTOYxQfKs=`)
   - Realm: `gno.land/r/g1hgn99wf05pj3d6yuvmq8cpl30ph78ne8hah8m3/streamcask` (Block `#1,497,288`, TX `RW/RLw6HvjC00XZKuK3bdHtpWeAuEJ+ns9WbygqTc/Q=`)
   - Live zero-dust cancel proof: Stream `#3` (`600,000 ugnot` split atomically into `126,000` recipient + `474,000` sender, `solvent: true`, Block `#1,497,435`).
   - Repo & Live RPC Console: https://github.com/ngominhtam1998/streamcask · https://ngominhtam1998.github.io/streamcask/

2. **BountyForge** (`48/48` Gno VM tests PASS, 14 live `onyx-1` TXs across 4 Bech32 wallets):
   - Pure package: `gno.land/p/g1hgn99wf05pj3d6yuvmq8cpl30ph78ne8hah8m3/bountymath` (Block `#1,658,496`, TX `w7r02DyHpnLurkCf5ILUK5f+VRO9r1ycNrISJtgRJ60=`)
   - Realm: `gno.land/r/g1hgn99wf05pj3d6yuvmq8cpl30ph78ne8hah8m3/bountyforge` (Block `#1,658,499`, TX `NfGo8kxD2T5wu3+w2BHzJoQHVyQ1ndqASakM9i8XdbQ=`)
   - Live M-of-N dispute proof: Bounty `#1` M1 resolved via 2-of-2 median arbiter vote (`8000` & `6000` bps -> `7000` bps: `665,000` contributor + `285,000` sponsor refund + `50,000` arbiter fees == `1,000,000 ugnot`, `0` dust, Block `#1,658,552`).
   - Repo & Live RPC Console: https://github.com/ngominhtam1998/bountyforge · https://ngominhtam1998.github.io/bountyforge/

3. **QuorumVault** (`46/46` Gno VM tests PASS, 9 live `onyx-1` TXs across 2 signers):
   - Pure package: `gno.land/p/g1hgn99wf05pj3d6yuvmq8cpl30ph78ne8hah8m3/policymath` (Block `#1,659,072`, TX `i0u7lE4qS0roIyTysb1niOtZSyc/J7PGUtMwaZiE5RA=`)
   - Realm: `gno.land/r/g1hgn99wf05pj3d6yuvmq8cpl30ph78ne8hah8m3/quorumvault` (Block `#1,659,074`, TX `nJYgmtBZgvD09Ij/C5lkzqajP3kWI+J/3RmWB5SZcYw=`)
   - Live full lifecycle proof: `CreateVault` -> `Deposit` -> `ProposeTransfer` -> `ApproveProposal` (2nd signer) -> 6s timelock -> `ExecuteProposal` -> `EmergencyPause` -> `UnpauseVault` (`1,250,000 ugnot` exact balance, `solvent: true`).
   - Repo & Live RPC Console: https://github.com/ngominhtam1998/quorumvault · https://ngominhtam1998.github.io/quorumvault/

## Why are you and your team well-suited for this project?

I am a systems, smart-contract, and security engineer focused on deterministic financial primitives, low-level verification, and open-source developer tooling (Go/Gno, Rust, C, Solidity, and TypeScript). Rather than submitting an untested concept document, I have already learned Gno v1.8 internals hands-on—shipping 6 deployed `onyx-1` packages/realms, 125 passing Gno VM tests, and 3 direct-RPC zero-backend web explorers—and can immediately dedicate focused engineering time to hardening and generalizing them for mainnet teams.

## Referrals or examples of past work

- **Gno.land Live Prototypes:** [StreamCask](https://github.com/ngominhtam1998/streamcask), [BountyForge](https://github.com/ngominhtam1998/bountyforge), and [QuorumVault](https://github.com/ngominhtam1998/quorumvault) (`125/125` Gno VM tests, `29` verified `onyx-1` transactions).
- **SiliconVerify** ([Repo](https://github.com/ngominhtam1998/siliconverify) · [Live App](https://ngominhtam1998.github.io/siliconverify/)): Zero-dependency deterministic formal verification, equivalence checking, and gate-level security audit toolkit for on-chain circuits (`30/30` tests passing against live X Layer mainnet state).
- **libqnx-cbor-rt** ([Repo](https://github.com/ngominhtam1998/libqnx-cbor-rt)): Zero-allocation deterministic RFC 8949 CBOR encoder/decoder library engineered for hard real-time embedded systems.
- **GaussPerp** ([Repo](https://github.com/ngominhtam1998/gaussperp)): Deterministic on-chain derivatives and prediction-market settlement engine deployed on Solana Devnet with automated Pyth oracle keepers (`50/50` tests passing).
