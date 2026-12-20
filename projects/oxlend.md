# OxLend — Isolated Lending Markets on Gno.land

- GitHub handle: [@uuzor](https://github.com/uuzor)
- Email: victor.u.ezealor@gmail.com
- Links: [OxLend repository](https://github.com/uuzor/oxlend) · live on `onyx-1`:
  [`r/…/oxlend/moneymarketv8`](https://onyx.testnets.gno.land/r/g1ws5zh3kcghg9vu0llefvyw9p5j23cgtdp9ty86/oxlend/moneymarketv8)

## Project summary

OxLend is an isolated money market for gno.land — the on-chain primitive every lending
protocol needs, written from scratch in Gno. A supplier deposits a collateral asset and
receives interest-bearing shares; a borrower posts that collateral and borrows a second
asset up to a 70% LTV; positions below an 85% liquidation threshold can be liquidated
with a dynamic close factor and a 5% liquidator incentive. Interest is a utilisation-based
kink model, prices come from a GnoSwap TWAP feed, and the whole thing renders as a UI in
gnoweb.

**What already exists and runs.** This is not a paper proposal. The current build is
deployed on `onyx-1` and has been exercised with real transactions:

| Piece | Path | Status |
|---|---|---|
| Interest rate model (kink, utilisation, index accrual) | `p/oxlend/lending/math` | unit tests |
| Interest-bearing share accounting | `p/oxlend/lending/shares` | unit tests |
| Health factor + liquidation math | `p/oxlend/lending/health` | unit tests |
| `PriceOracle` interface, fixed oracle, price registry | `p/oxlend/lending/oracle` | unit tests |
| GnoSwap TWAP adapter (`pool.OracleConsult`, `gnsmath`, `uint256`) | `r/oxlend/oracle` | deployed |
| Money market realm (deposit / withdraw / borrow / repay / liquidate + `Render()`) | `r/oxlend/moneymarketv8` | deployed |
| Aave-style frontend (Vite + React + TS, browser → RPC reads, Adena signing) | `frontend/` | built, testnet-only |

Verified on chain via `abci_query` while writing this proposal: `vm/qfile` returns the four
realm source files, and `vm/qrender` reports a live market state of **20 COLL supplied,
0 BORW borrowed, exchange rate 1.00, 0% utilisation**. A `Deposit`/`Borrow`/`Repay` cycle
was executed end to end against this realm on `onyx-1`.

**What the grant is for.** The MVP is a single-asset-pair demonstration. It has real
correctness gaps that I found by auditing my own code against Aave V3 (documented in
`bugs.md`: 8 fixed, 2 still open) and by re-reading it after deployment. The grant funds
turning OxLend from a working demo into a **reusable, tested, multi-market lending
primitive** that other Gno builders can import and deploy, with the accounting bugs fixed,
realm-level tests, events, an oracle circuit breaker, and documentation.

## Goals and deliverables

**D1. Fix the accounting and accrual defects (highest priority).**
These are real, specific, and known:

1. **Interest accrual uses a per-call counter, not block height.** `accrueInterest()` increments
   a package-level `blockCounter` once per transaction, so "blocks" are really "calls". Under
   real usage this makes accrued interest arbitrary. Fix: derive elapsed blocks from the VM's
   block height.
2. **Liquidation mixes share units and underlying units.** `Liquidate()` computes
   `collateralSeized` as an underlying COLL amount, transfers that many COLL, then burns the
   same number as *shares* through `RedeemShares()`, and caps it against the borrower's share
   balance. Correct only while the exchange rate is exactly 1.0. Fix: convert underlying →
   shares at the current exchange rate, and cap on shares.
3. **`Repay()` caps at raw principal and ignores accrued interest.** Debt is
   `principal × borrowIndex / userIndex`; repaying the principal leaves an index gap that
   silently disappears, so interest can be forgiven. Fix: repay in debt units, update the
   user's index, and refuse overpayment rather than silently clamping.
4. **Silent price fallback.** If no GnoSwap pool exists, `getPrice()` returns `1.0`. On a real
   deployment that is a free-money bug. Fix: fail closed, with an explicit, render-visible
   dev-only override.
5. **Overflow-safe price scaling.** `raw × priceScale` and the decimal adjustment can overflow
   for large raw prices; the decimal branch has no tests. Fix: scale in `uint256`, test both
   directions across 6/18-decimal pairs.

**D2. Realm-level test suite.** The four pure packages have unit tests; the realms have none,
which is where the bugs above live. Deliverable: `gno` filetests for the realm covering the
full lifecycle (mint → approve → deposit → borrow → repay → withdraw → liquidate), including
the two cases that the current suite cannot express: liquidation when the exchange rate is
above 1.0, and repayment after interest has accrued. Plus invariant tests: sum of user shares
equals `totalShares`, `totalBorrow` equals the sum of user debt, and the realm's COLL balance
always covers outstanding shares.

**D3. Multi-market, still isolated.** Extract a parameterised `p/oxlend/lending/market`
package (asset pair, LTV, threshold, incentive, close factors, IRM parameters, oracle config)
and add a `r/oxlend/markets` registry realm that instantiates several independent markets —
e.g. COLL/BORW, a second collateral with different decimals, and a market with a tighter
liquidation threshold. Isolation is preserved: no cross-collateral, no shared liquidity, one
market's bad debt cannot touch another. This is the difference between "an app" and "a
package other people deploy".

**D4. Events and an oracle circuit breaker.** Emit an event for every state change
(`Deposit`, `Withdraw`, `Borrow`, `Repay`, `Liquidate`, parameter changes) so indexers and
wallets can track the protocol — this is `BUG-009` in `bugs.md`, currently open. Add a price
sentinel (`BUG-010`): reject borrows and liquidations when the TWAP is stale or deviates
beyond a bound from the last accepted price, and expose the sentinel state in `Render()`.

**D5. Documentation.** A "Build a lending market on Gno" guide (packages, realm wiring, oracle
configuration, deployment), package API reference, and a runbook covering the parts that
actually bite: `gnomod.toml` version pins, `addpkg` gas settings that work, why pure packages
cannot import GnoSwap realms, and where int64 fixed-point arithmetic overflows. The current
README documents these ad hoc; the deliverable is a reference another builder can follow.

**D6. CI and a public reference deployment.** GitHub Actions running `gno test` for every
package and realm on each PR (no Gno CI exists in this repo today), the multi-market registry
deployed to `onyx-1` and then to mainnet when available, and the frontend pointed at the
registry so a visitor can browse all markets.

## Impact on gno.land's developer ecosystem

- **Lending is missing infrastructure, not a nice-to-have app.** Vaults, perps, RWA
  tokenisation, and stablecoin designs on Gno all need a borrow/lend base layer. OxLend ships
  that layer as four importable pure packages, not a monolith.
- **To my knowledge this is the first Aave-style isolated money market on a gno.land testnet
  with a real GnoSwap TWAP feed** (`pool.OracleConsult` with a spot fallback, `gnsmath` tick
  math, `uint256` price scaling). That integration is the hard part, and D5 documents it.
- **Reusable over demo-only.** The pure packages are the deliverable: `math`, `shares`,
  `health`, `oracle`, and after D3 a parameterised `market`. The realm becomes a thin wiring
  layer and a reference consumer.
- **Gno-specific knowledge transfer.** Most of the work here was fighting the platform's
  constraints: int64 fixed-point overflow on Ray inversion, `priceScale` vs Ray, share vs
  underlying units, `p/` packages being unable to import `r/` realms, `RealmTeller` spoofing,
  and gnoweb stripping raw HTML from `Render()`. Those findings are written down rather than
  rediscovered by the next team.
- **A no-backend frontend pattern.** The frontend reads the chain directly from the browser
  over `abci_query` and signs with Adena — no server, no keys, a strict CSP limited to the RPC
  origin. That is a reusable template for any Gno dApp.

## Timeline and milestones

| Week | Milestone | Verification |
|---|---|---|
| 1–3 | **M1 — correctness.** D1 items 1–5 fixed, each with a test that fails before and passes after. | `gno test` green for all four packages; a written note per bug with the failing scenario. |
| 4–6 | **M2 — realm tests.** Filetest suite for the full lifecycle, liquidation at exchange rate > 1, repay-after-accrual, and the three invariants. | `gno test ./r/...` green; CI workflow added and required on PRs. |
| 7–10 | **M3 — multi-market.** `p/oxlend/lending/market` extracted; `r/oxlend/markets` registry deployed with 3 isolated markets. | Deployed realm paths on `onyx-1`; per-market render output; tests for parameter validation and isolation. |
| 11–12 | **M4 — observability.** Events on all state changes; price sentinel with staleness and deviation bounds. | Events visible in tx results; a test that a stale/deviating price blocks borrow and liquidation. |
| 13 | **M5 — docs + release.** D5 guide and API reference, CI badges, frontend market browser, mainnet deployment when available, final report. | Public docs, tagged release, demo walkthrough, per-milestone PRs linked in the report. |

Progress is tracked publicly: one PR per milestone on `uuzor/oxlend`, weekly notes in
`docs/status.md`, and every deployment recorded with its package path and height. If the
committee prefers a smaller first step, M1–M2 (six weeks) stand alone as a correctness and
testing grant, and are the part I would fund first.

## Known gaps and risks (stated plainly)

- **No realm tests today, and the bugs in D1 are real.** I would rather list them than let a
  reviewer find them. M1 is entirely about my own defects.
- **No external audit.** A full audit is out of scope for this budget; the mitigation is
  filetest coverage of the adversarial paths (self-liquidation, liquidation at exchange rate
  > 1, over-repayment, stale price) plus a written threat model in D5.
- **The borrow token is minted by the realm**, which is fine for a testnet market and not fine
  for production. D3 keeps that explicit: each market declares whether its borrow asset is
  native GNOT/GRC20 or a realm-minted test token, and the render output says so.
- **GnoSwap dependency.** Prices depend on GnoSwap pool existence and TWAP quality; the
  sentinel in M4 is the mitigation, and the fail-closed change in M1 removes the silent
  1.0 fallback.
- **Mainnet timing is outside my control.** D6 commits to mainnet deployment *when the
  network is available*; `onyx-1` is the guaranteed target.

## Contributions or related work for gno.land

- Built and deployed six packages/realms under my namespace on `onyx-1`:
  `p/…/oxlend/lending/{math,shares,health,oracle}` and
  `r/…/oxlend/{oracle,moneymarketv8}`, with earlier iterations v5–v7.
- Integrated GnoSwap's pool realm and math libraries for TWAP pricing — including the
  `sqrtPriceX96 → price` conversion, tick math, and safe inversion without int64 overflow.
- Wrote `bugs.md`, a comparison of my implementation against Aave V3 core contracts, recording
  8 fixed issues and 2 open ones (events, oracle sentinel) — both of which this proposal closes.
- No merged PRs to `gnolang/gno` yet; this work is realm and package level.

## Why are you and your team well-suited for this project?

I am an independent full-stack developer working in Go and TypeScript. OxLend was designed,
implemented, deployed, and tested end to end by me — packages, realm, GnoSwap oracle adapter,
and the React frontend — which means there is no handoff cost and no dependency on a team that
has not read the code. The proposal's first milestone is fixing my own accounting bugs, and the
second is building the test suite that would have caught them; that is the work I am best
positioned to do, and it is the work this codebase most needs.

## Referrals or examples of past work

Other public work on my GitHub: [docwiz](https://github.com/uuzor/docwiz),
[aevum](https://github.com/uuzor/aevum), [fancord](https://github.com/uuzor/fancord) —
full-stack TypeScript projects. OxLend is the first substantial Gno work and the one I want to
carry forward.
