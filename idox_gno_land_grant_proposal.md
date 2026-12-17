# Idox — AI-Guarded Milestone Escrow, Pooled Credit & Verifiable Credential Protocol

- **GitHub handle:** `@ehartman85`
- **Email:** edwinthe4th@gmail.com
- **Links:**
  - **Website / Live Portal:** https://idox.studio
  - **GitHub Repositories:** https://github.com/ehartman85/IDOX · https://github.com/ehartman85/idox-agent · https://github.com/ehartman85/idox-mcp
  - **Mainnet Explorer (`gnoland-1`):** https://gno.land/r/g1stjpk272rj9nfsca8q7yzeesp7nfv0ysz08mne/idox
  - **Onyx Testnet (`onyx-1`):** https://onyx.testnets.gno.land/r/g1stjpk272rj9nfsca8q7yzeesp7nfv0ysz08mne/idox
  - **X / LinkedIn:** [@gainsunrealize](https://x.com/gainsunrealize) · [LinkedIn](https://www.linkedin.com/in/edwin-hartman-a07b0930?utm_source=share_via&utm_content=profile&utm_medium=member_android)

## Project summary

**Idox** is an open-source, AI-guarded milestone escrow, pooled credit, and verifiable credential protocol live on Gno.land Mainnet (`gnoland-1`). It is designed for DAO grants, contributor bounties, community launchpad pools, and real-world milestone-based projects (construction, equipment financing, clean energy, and commercial credit).

Coordinating staged capital faces three structural bottlenecks: slow multisig or discretionary gatekeeping on routine payouts, the need to verify both **proof of work** and **proof of qualification** without exposing sensitive PII on a public ledger, and the security risk of giving autonomous AI agents unrestricted wallet access. Idox solves this by splitting execution into deterministic Gno.land realms and lean, zero-dependency Go tooling. Operators hold non-transferable Soulbound GRC721 credentials (`idox_creds`), coordinate in credential-gated on-chain rooms (`p/.../rooms` and `idox_rooms`), and unlock multi-tranche escrow or pooled credit draws (`idox`, `idox_pools`) audited by a scoped off-chain Go daemon (`idox-agent`)—while the GnoVM deterministically enforces hard spend caps, rolling 24-hour limits, cooldowns, active credential gates, banker isolation, and an emergency pause switch.

With the core v1 + DeFi-Lite protocol and six canonical packages already deployed on `gnoland-1`, this grant focuses on extracting reusable pure Gno libraries (`p/.../idoxguard`), hardening multi-vertical credit and dispute mechanics, migrating off-chain tooling to native `gnoclient` and mainnet `gnolang/x402`, and shipping open-source developer templates for the broader Gno.land ecosystem.

### Goals and deliverables

The primary goal of this grant is to evolve Idox from its live mainnet foundation into a production-hardened, composable suite of open-source Gno.land libraries, realms, and AI-agent infrastructure.

- **Reusable Pure Guardrail Library (`p/.../idoxguard`):** Extract Idox's deterministic spending and rate-limiting engine (`MaxSinglePayout`, rolling 24-hour `DailySpendLimit`, `CooldownBlocks`, and `Paused` circuit breaker) into a standalone, zero-dependency pure Gno package (`p/`) that any Gno realm, DAO treasury, or AI-agent vault can import.
- **Escrow & Dispute Hardening (`idox` v1.5):** Add immutable per-vault policy snapshots, a 24-hour dispute/challenge timelock before high-value disbursements, and `r/gov/dao` proposal-gated admin and circuit-breaker execution hooks.
- **Production Multi-Vertical Pools, Credentials & Asset History (`idox_pools`, `idox_creds`, `idox_appraisal`):** Finalize multi-lender Senior/Junior risk tranches, append-only change orders bounded by a 10%–15% contingency sleeve, GRC20 asset support, cross-realm Soulbound credential verification and revocation, and permanent location/asset work histories (`:property/{locationID}`), validated by adversarial and soak test suites.
- **Production Go Agent & Zero-Trust Gateways (`idox-agent`, `idox-mcp`, `x402/`):** Replace `gnokey` CLI subprocess signing in `idox-agent` with native `gnoclient` transaction signing, harden the 6-tool zero-key `idox-mcp` server (stdio and Streamable HTTP) for multi-realm queries, and productionize the native GNOT HTTP 402 (`gnolang/x402`) gateway for selective off-chain PII/dossier disclosure.
- **Open-Source Frontend Templates & Documentation:** Publish reusable, zero-lock-in Adena Wallet + `:json/*` frontend templates (`idox.studio`, `grants.idox.studio`, `launchpad.idox.studio`) alongside developer integration guides for `p/.../rooms`, `p/.../idoxguard`, `idox-mcp`, and `gnolang/x402`.

### Impact on gno.land’s developer ecosystem

- **Composable Pure Packages (`p/`):** Following the pattern established by `gno.land/p/.../rooms` (a zero-dependency dual-mode messaging package with a pluggable `Gate` interface that any realm can wire in ~60 lines), extracting `p/.../idoxguard` gives every Gno.land builder a drop-in VM-level firewall for DAO treasuries, bug bounties, and autonomous AI agents.
- **Reference Architecture for Safe AI Agents on Gno:** Demonstrates end-to-end Go synergy across Gno realms, a ~5 MB zero-dependency autonomous daemon (`idox-agent` with `wallet.Guard`), a zero-key MCP server (`idox-mcp` compatible with Gnosh.ai, Claude, Cursor, and Gemini CLI), and deterministic `Render()` / `:json/*` feeds—requiring zero external indexers.
- **Early Production Adoption of Native Gno Primitives:** Showcases real-world integration of `grc721` (Soulbound credentials), `gnolang/x402` (native GNOT HTTP 402 selective disclosure), `r/gov/dao` governance hooks, and `BankerTypeOriginSend` / `BankerTypeRealmSend` isolation patterns.
- **Reusable Public-Goods Funding & Coordination Infrastructure:** Any Gno.land DAO, validator group, or project can reuse Idox's milestone vaults, DeFi-Lite bounty pools, and credential-gated rooms to automate contributor payouts without multisig bottlenecks.

### Timeline and milestones

Estimated duration: **16 weeks** *(unless you wanna bring me on the team ;))*

| Milestone | Target Window | Key Deliverables | Verification Criteria |
| :--- | :--- | :--- | :--- |
| **M1: Pure Guardrail Library & Escrow Hardening** | Weeks 1–6 | Extract `p/.../idoxguard` pure package; add immutable per-vault policy snapshots, 24-hour dispute timelock, and `r/gov/dao` execution hooks; unit tests for all guardrail edge cases. | Public GitHub release, 100% passing `gno test` suite, and deployed `p/.../idoxguard` package + updated docs on `gnoland-1` / `onyx-1`. |
| **M2: Multi-Vertical Pools, Credentials & Stress Testing** | Weeks 7–12 | Productionize `idox_pools` (Senior/Junior tranches, 10%–15% contingency change orders, GRC20 support), cross-realm `idox_creds` revocation checks, and `idox_appraisal` asset ledgers; run adversarial & soak tests on `gnodev` and `onyx-1`. | Passing cross-realm integration and chaos/soak test suites; verified multi-tranche pool and change-order lifecycle on testnet and mainnet. |
| **M3: Native `gnoclient` Agent, Mainnet `x402`, Portals & Docs** | Weeks 12–16 | Migrate `idox-agent` to native `gnoclient`; harden `idox-mcp` and `gnolang/x402` native GNOT dossier gateway; publish open-source Adena portal templates (`idox.studio`, Grants, Launchpad) and developer integration guides. | Passing `go test` suites, live mainnet end-to-end demo (MCP + scoped agent + x402 + Adena UI), and published documentation in `ehartman85/IDOX`. |

## Contributions or related work for gno.land (if applicable)

All core repositories and six canonical Gno.land packages/realms are already built, tested, and deployed live on **Gno.land Mainnet (`gnoland-1`)** and **Onyx Testnet (`onyx-1`)**:

- **Live Mainnet Realms & Packages (`ehartman85/IDOX`):**
  - **Core Escrow & DeFi-Lite Pools:** `gno.land/r/g1stjpk272rj9nfsca8q7yzeesp7nfv0ysz08mne/idox` (9/9 passing core realm tests, including `CreateVaultCSV`, `RejectMilestone`, `SwapContractor`, `CancelVault` with CEI refunds, multi-LP `defi_lite.gno`, and `:json/*` API routes)
  - **Soulbound Credentials:** `gno.land/r/g1stjpk272rj9nfsca8q7yzeesp7nfv0ysz08mne/idox_creds`
  - **Reusable Dual-Mode Rooms Pure Package:** `gno.land/p/g1stjpk272rj9nfsca8q7yzeesp7nfv0ysz08mne/rooms`
  - **Credential-Gated Coordination Boards:** `gno.land/r/g1stjpk272rj9nfsca8q7yzeesp7nfv0ysz08mne/idox_rooms`
  - **Multi-Vertical Credit Pools & Asset Appraisal Realms:** `gno.land/r/g1stjpk272rj9nfsca8q7yzeesp7nfv0ysz08mne/idox_pools` & `idox_appraisal`
- **Scoped AI Agent Wallet (`ehartman85/idox-agent`):** Zero-dependency (~5 MB) Go daemon with unit-tested `wallet.Guard` deterministic policy firewall, 5 MB IPFS fetch cap, idempotency/backoff hardening, isolated `agent-session-1` signer, and autonomous `-watch` loop.
- **Zero-Trust MCP Server (`ehartman85/idox-mcp`):** Standalone Go MCP server (stdio and Streamable HTTP) exposing 6 typed tools (`idox_read_room`, `idox_verify_credential`, `idox_get_vault`, `idox_check_limits`, `idox_validate_evidence_bundle`, `idox_build_submit_tx`) with multi-realm support.
- **Native GNOT `x402` Gateway & Live Web Portal:** Zero-key HTTP 402 v2 dossier gateway built on `gnolang/x402` (`onyx-1`) and the static Adena-connected frontend live at https://idox.studio with a 1-click `gnoland-1` ↔ `onyx-1` switcher.

## Why are you and your team well-suited for this project?

I have direct experience building and operating ecosystem funding and DAO infrastructure—having created the **Osmosis Grants Program** and helped launch both the **Osmosis Community Service DAO** and **Marketing DAO**, alongside early participation in the **Osmosis / ION** and **AtomOne** communities. Running grants and community DAOs firsthand exposed the operational drag of relying on multisigs for every routine milestone payout. Idox is built directly from that lesson: automate routine, verifiable milestone releases under deterministic VM guardrails while reserving multisig and GovDAO oversight for parameter setup, disputes, and contract settlement.

I pair that Web3 governance background with real-world contracting and construction domain experience, grounding Idox's milestone draws, Soulbound trade licensing, retainage, append-only change orders, and inspection tiers in how physical projects and credit facilities actually operate.

On the execution side, I have already built and shipped the working end-to-end stack on **Gno.land Mainnet (`gnoland-1`)** and **Onyx (`onyx-1`)**—including six canonical packages (`idox`, `idox_creds`, `p/.../rooms`, `idox_rooms`, `idox_pools`, `idox_appraisal`), a zero-dependency Go AI auditor (`idox-agent`), a zero-key MCP server (`idox-mcp`), a native GNOT `x402` gateway, and three live Adena-connected portals (`idox.studio`, `grants.idox.studio`, `launchpad.idox.studio`).

## Referrals or examples of past work

- **Osmosis Ecosystem Leadership & DAO Launches:**
  - **Osmosis Grants Program:** Created and structured the grants program for the Osmosis ecosystem, managing milestone-based contributor funding and multisig treasury workflows.
  - **Community Service DAO & Marketing DAO (Osmosis):** Helped launch and operationalize community-run sub-DAOs for ecosystem support, coordination, and growth.
  - **Early ION / Cosmos & AtomOne Participation:** Active early contributor in Osmosis/ION governance discussions and AtomOne ecosystem alignment.
- **Live Gno.land Mainnet & Open-Source Work:**
  - **Live Portals:** https://idox.studio · https://grants.idox.studio · https://launchpad.idox.studio
  - **Mainnet Core Realm (`gnoland-1`):** https://gno.land/r/g1stjpk272rj9nfsca8q7yzeesp7nfv0ysz08mne/idox
  - **GitHub Repositories:** https://github.com/ehartman85/IDOX · https://github.com/ehartman85/idox-agent · https://github.com/ehartman85/idox-mcp
- **Referrals:**
  - **Sunny Aggarwal**, **Josh Lee**, and **Dev** can all attest to who I am and what I’ve done (previously known as **DynamicManic**).