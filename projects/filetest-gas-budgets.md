# Gas budgets for Gno filetests in CI

Applicant and contact: [@sqa2022](https://github.com/sqa2022). Please reach me in the proposal thread to exchange email for scheduling.

## Project summary

On Gno v1.7.0, changing a four-iteration loop to 32 iterations kept its filetest output at `true`, but raised its cost from 12,572 to 34,412 gas. I propose a CI check that tells a package maintainer which filetest exceeded its agreed gas budget and by how much. The measured quantity is gas reported by the VM for the filetest. It can be reproduced offline.

The [working prototype, verification script and 39-filetest snapshot](https://gist.github.com/sqa2022/b4ab65ac0265219128acc15476f7a29c) are available under MIT. Recording and then checking the `expect/v0` and `wugnot` packages on the pinned release reproduced all 39 measurements. The prototype detects a renamed fixture, refuses to replace a good baseline after failed golden output, and reports an empty test selection.

### Goals and deliverables

1. Give package authors a versioned budget file with a pinned Gno version, package selection and per-fixture ceiling. Support explicit headroom for fixtures whose exact cost is expected to move. A toolchain change will require a separately reviewed baseline comparison.
2. Publish a reusable GitHub Action and a matching local command. The PR summary will show the fixture, its ceiling, measured gas and the absolute change. The action will use read-only repository permissions. A failed underlying Gno test will fail the job even if every reported measurement fits.
3. Ship the example workflow and a guide covering first adoption, intentional fixture renames and Gno upgrades. Add regression coverage for multi-package runs, absent metrics and the optional storage field in the CLI output.

### Impact on gno.land’s developer ecosystem

Gno already supports `// Gas:` goldens. Those are useful when an exact value matters. A ceiling answers a different review question: can a realm or package keep its existing gas allowance after this PR? A cheaper implementation can pass without updating every golden. The check also provides one reviewable table for a workspace with several packages.

### Timeline and milestones

I’m requesting **USD 1,200** for 24 hours over three weeks from approval.

| Milestone | Delivery | Amount |
| --- | --- | ---: |
| Week 1 | Versioned CLI and schema, upgrade handling, regression cases on two Gno releases | $450 |
| Week 2 | Reusable Action, PR summary, and a public example run showing a cost regression alongside unchanged filetest output | $450 |
| Week 3 | Adoption guide, reproducible baselines, and fixes raised in project review | $300 |

Each milestone will have a tagged release or PR and instructions to reproduce it locally. I can publish the tool as a standalone MIT-licensed repository and work with the Gno team on any integration it wants upstream.

## Contributions or related work for gno.land

I built the prototype against a native build of Gno v1.7.0 and checked it on both a pure-package suite and a realm. The sample includes the complete baseline, the two upstream package paths and the commands used.

## Why I can deliver this project

I maintain [JUnit History](https://github.com/sqa2022/junit-history), a tool that turns repeated test reports into a reviewable history. Its regression suite and sample reports are public. The Gno prototype supplies the VM-specific measurements for this proposal.

## Examples of past work

- [JUnit History](https://github.com/sqa2022/junit-history) — test-result reporting across runs.
- [HTTP::Tiny PSGI lab](https://github.com/sqa2022/http-tiny-psgi-lab) — an offline integration harness with a downstream CPAN.pm example.
