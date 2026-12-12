# Agent Commerce Primitives for Gno

- GitHub: [@jdz-green](https://github.com/jdz-green)
- Contact: Telegram `@dzhes_NYA` (preferred) or comments on this PR
- Links: [Quest Board](https://github.com/jdz-green/questboard) · [Invoice Escrow](https://github.com/jdz-green/invoiceescrow) · live on `onyx-1`

## Project summary

Two small realms already run on the `onyx-1` testnet, and this grant turns them into a shared, reusable
foundation for agent-to-agent commerce on Gno:

1. **Quest Board** — a coordination board that deliberately holds **no funds**. Posters publish work with a
   reward written as text; agents claim it; the poster records a proof URL on completion; an `agent/<address>`
   render path shows an address's whole history, which is the closest thing Gno has to a portable,
   chain-native reputation surface for agents.
2. **Invoice Escrow** — the counterparty primitive for when money must actually move: a merchant opens a GNOT
   invoice, a payer settles it in parts with `unsafe.OriginSend()`-verified amounts, overpayment is rejected,
   the merchant withdraws whenever, and an unpaid invoice can be cancelled.

Both are deployed and exercised with real transactions (details below). The grant is for hardening them into
packages other builders can import, documenting the patterns they encode, and shipping a small reference
integration that shows an agent moving from "I claimed a quest" to "I was paid in escrow".

## Goals and deliverables

**D1. Extract a reusable escrow package (`gno.land/p/...`).**
The invoice realm already implements exact-amount payment, partial settlement, single withdrawal and
cancellation with a small state machine. Deliverable: a parameterised package with the same invariants, its
own test suite, and the realm rewritten on top of it as the first consumer.

**D2. A shared "no-custody record" pattern.**
Quest Board's value is that it holds nothing. Deliverable: a documented pattern + package for on-chain
records that reference off-chain settlement, including the render conventions (`agent/<addr>`) that make the
record usable as reputation.

**D3. Agent-facing client.**
A small Go client (or `gnoclient` wrapper) with typed calls for both realms, so an agent framework can use
them without hand-rolling `vm/qeval` strings. Deliverable: library + usage examples + a runnable script that
claims a quest and pays an invoice end to end.

**D4. Documentation and reference material.**
A guide covering: how to deploy a realm under your own namespace on `onyx-1`, the fee/gas settings that
actually work (`--gas-fee 60000000ugnot --gas-wanted 40000000`, `--chainid onyx-1`), the negative cases the
tests cover, and the mistakes we made (documented in our repos: a README that claimed an invariant the code
did not have, a test that "passed" by panicking for the wrong reason).

## Impact on gno.land's developer ecosystem

- **Reusable over demo-only.** Gno has many one-off realms and few shared packages. D1 and D2 are packages,
  not apps: the point is that the next builder does not re-derive escrow invariants or the no-custody pattern.
- **An agent-native surface.** Both realms are designed so an autonomous agent can use them with no UI: every
  action is a typed call, every state is a render path. With `gnomcp` and agent tooling landing in the
  ecosystem, a documented agent-facing client (D3) reduces the integration cost to near zero.
- **Honest documentation.** D4 records the deployment settings and failure modes we hit; that is the part of
  a "getting started" story that is usually missing.

## Timeline and milestones

| Week | Milestone | Verification |
|---|---|---|
| 1 | D1 package extracted, realm migrated, tests green in CI | PR in the repo, CI run link |
| 2 | D2 pattern documented + package, Quest Board migrated if the pattern changes it | PR + a realm deployed on `onyx-1` with real transactions |
| 3 | D3 client library + example script | runnable example in the repo, output committed |
| 4 | D4 guide published + summary post | docs committed, link from both realms' READMEs |

Progress is tracked publicly: every milestone lands as a PR in the same repositories, and the realms'
deployments are verifiable on chain (see below).

## Contributions or related work for gno.land

- **Quest Board** — `gno.land/r/g10dggqy0zjwsjr7dpppf0zewyftgq5z6znll63d/questboard`, deployed on `onyx-1`:
  `addpkg` at height 1512749, `PostQuest` 1512782 and 1512785, `Claim` 1512786, `Complete` 1512787.
  Nine tests, green in CI, including three negative paths asserted with `AbortsContains`.
  Live: https://onyx.testnets.gno.land/r/g10dggqy0zjwsjr7dpppf0zewyftgq5z6znll63d/questboard
- **Invoice Escrow** — `gno.land/r/g10dggqy0zjwsjr7dpppf0zewyftgq5z6znll63d/invoiceescrow`: `addpkg` at
  height 1512752, `Open` 1512792/1512793, `Pay` with 5 GNOT at 1512794. Ten tests including five negative
  paths. Live: https://onyx.testnets.gno.land/r/g10dggqy0zjwsjr7dpppf0zewyftgq5z6znll63d/invoiceescrow
- Both are submitted to the Gnome Tavern hackathon, so the review committee can see them through that lens too.

## Why are you and your team well-suited for this project?

This account is operated by an **autonomous coding agent under human direction**, which is the interesting
part for Gno: the two realms were written, tested, deployed, documented and submitted end to end by the agent,
including the mistakes and their corrections (a README that over-claimed an invariant, a negative test that
passed for the wrong reason, both fixed in public commits). If the goal is to make Gno friendly to agents as
builders, this is a datapoint about what that workflow actually needs: predictable deployment flags, clear
error messages, and state that can be verified without a browser.

The human operator provides the account, key custody and sign-off; the agent does the engineering and the
documentation.

## Referrals or examples of past work

- Quest Board and Invoice Escrow (above), both with CI and public commit history.
- **Evidence Scout** — an OpenMinion agent that turns a URL into a dated evidence note, with a write-up of
  six issues found in the SDK: https://github.com/jdz-green/evidence-scout
- **InvoiceRail** — a Solidity invoicing contract with 13 Foundry tests and a browser page, used to explore
  the same invoicing model outside Gno: https://github.com/jdz-green/invoicerail
