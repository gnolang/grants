gno-sybil-gate: Reusable Proof-of-Personhood Package & Reference Realm

• GitHub handle: @obi1web3 (https://github.com/obi1web3)
• Email: obiwan.john.kennedy@gmail.com
• Links:
	• Website / Portfolio: https://obi1web3.github.io
	• GitHub: https://github.com/obi1web3

Project summary

gno-sybil-gate is an open-source, plug-and-play Proof-of-Personhood (PoP) and Sybil-resistance library (p/sybilgate) and reference realm (r/sybilgate_demo) for gno.land.
As gno.land's ecosystem of DAOs, governance realms, faucets, and community distribution tools grows, builders need a lightweight, privacy-preserving way to enforce one-human, one-action guarantees without forcing every team to engineer custom identity verification from scratch. gno-sybil-gate solves this by combining an off-chain OAuth 2.0 PKCE / Proof-of-Personhood attestation bridge with a reusable on-chain Gno package that verifies cryptographic attestations and tracks salted nullifiers—ensuring zero personally identifiable information (PII) ever touches GnoVM state.

Goals and deliverables

• Core Reusable Gno Package (gno.land/p/obi1web3/sybilgate):
	• Nullifier Registry: Uses an avl.Tree to store consumed, domain-separated nullifiers (SHA-256(provider_id || user_sub || realm_path)) for \(O(\log n)\) lookup and permanent replay protection.
	• Cryptographic Attestation Verifier: Validates authorized secp256k1/ed25519 signatures, enforces block-height/timestamp expiration, and checks realm_path binding so attestations cannot be replayed across realms.
	• Signer Rotation & Access Control: Clean admin/DAO hooks for adding, rotating, or revoking trusted attestation signers.
	• Ergonomic Guard API: Exposes gate.VerifyAndConsume(caller, nullifier, expiresAt, sig) so any third-party realm can protect public functions in three lines of Gno code.
• Off-Chain PKCE & Proof-of-Personhood Attestation Bridge (Go):
	• Lightweight, stateless Go service that handles OAuth 2.0 PKCE / PoP verification and signs short-lived Gno attestations without persisting raw user credentials.
• Reference Application Realm (gno.land/r/obi1web3/sybilgate_demo):
	• Demonstrates live Sybil-gated governance voting and a testnet micro-faucet with rich Markdown Render(path string) views for gnoweb.
• Developer Tooling, Tests & Documentation:
	• Full gno test unit test suite (>90% coverage), gnodev end-to-end integration tests, a minimal TypeScript/JS client helper for Adena / gno-js-client, and step-by-step integration docs.

Impact on gno.land’s developer ecosystem

• Plug-and-Play Sybil Resistance: Directly addresses gno.land's priority for reusable libraries (p/) and proof-of-person applications, saving future grantees, DAO creators, and hackathon teams weeks of identity and security plumbing.
• Privacy-Preserving by Default: Only salted hashes and Gno addresses are persisted on-chain; raw identity tokens remain strictly off-chain.
• Idiomatic Gno Reference Architecture: Provides clean, audited-style Gno code using avl.Tree, gnoweb Render() patterns, and standard gno test workflows that other Go/Gno developers can fork and extend immediately.

Timeline and milestones

• Total Duration: 10 Weeks (3 Milestones)
• Requested Funding: $7,500 USD (or equivalent in GNOT), milestone-based:
1. Milestone 1: Core Package & Threat Specification (Weeks 1–3) — $2,250 (30%)
	• Formal specification covering nullifier derivation, cross-realm replay protection, and threat model.
	• Implementation of gno.land/p/obi1web3/sybilgate (avl.Tree nullifier store, signature & expiry checks, signer rotation).
	• Comprehensive gno test unit suite (>90% coverage) running in GitHub Actions CI.
2. Milestone 2: Off-Chain Attestation Bridge & Reference Realm (Weeks 4–7) — $3,000 (40%)
	• Open-source Go attestation signer supporting OAuth 2.0 PKCE and Proof-of-Personhood providers.
	• Implementation of gno.land/r/obi1web3/sybilgate_demo (Sybil-gated poll & micro-faucet with gnoweb Render() views).
	• Automated end-to-end integration test suite against gnodev.
3. Milestone 3: Testnet Deployment, JS/TS Helper & Documentation (Weeks 8–10) — $2,250 (30%)
	• Public deployment of p/sybilgate and r/sybilgate_demo on the active gno.land testnet.
	• Minimal TypeScript/JS helper for Adena wallet and gno-js-client integration.
	• Complete developer documentation, integration guide, and walkthrough.
All progress will be tracked publicly at https://github.com/obi1web3/gno-sybil-gate with weekly milestone updates and open CI logs.

Contributions or related work for gno.land (if applicable)

While gno-sybil-gate will be my first formal package and realm contribution to the gno.land ecosystem, its architecture builds directly on my open-source Proof-of-Personhood and Go/CLI infrastructure work, and I am actively preparing the p/sybilgate package repository for public review alongside this proposal.

Why are you and your team well-suited for this project?

I am a builder, security researcher, and open-source developer (Obiwan Obibo / @obi1web3) focused on Web3 tooling, Sybil-resistance systems, developer CLIs, and automated verification pipelines. I have already designed, implemented, and deployed end-to-end OAuth 2.0 PKCE + on-chain one-human, one-claim gating in production-style environments, giving me direct experience with the exact cryptographic, UX, and replay-protection edge cases required to make gno-sybil-gate reliable and easy for other Gno developers to adopt.

Referrals or examples of past work

• Humanity Sybil Starter: End-to-end Proof-of-Personhood authentication system combining OAuth 2.0 PKCE off-chain verification with on-chain one-human, one-claim smart contract gating (verified contract deployment).
• Datagram Network CLI (v0.2.0-alpha): Cross-platform DePIN node readiness diagnostics tool for Linux and Windows (Bash + PowerShell), including an upstream pull request contributed to the core project.
• Applied Security & Dev Labs: Structured open-source engineering labs covering production CI/CD deployment, automated reconnaissance, and agentic tooling (Next.js + Python).
• lordship-stREALMS: Smart contract architecture inspection, storage layout verification, and access-control analysis for forked staking/governance contracts.
• Portfolio & Shipped Work: https://obi1web3.github.io