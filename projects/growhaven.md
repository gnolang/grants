# Growhaven — An On-Chain Cooperative Economy on Gno.land

- GitHub: [ntfound-dev](https://github.com/ntfound-dev)
- Applicant: Independent developer (DXJ Labs is a development identity, not an established company)
- Contact: via the email already sent to the grants team, or GitHub
- Repository: https://github.com/ntfound-dev/Growhaven
- Application: https://growhaven-pi.vercel.app/
- Requested funding: USD 40,000 equivalent
- Proposed duration: 16 weeks, subject to agreement
- Project stage: Working testnet prototype

## Project summary

Growhaven is a 3D farming, ranching, cooking, crafting and life simulation built on Gno.land. Four interconnected professions produce goods and services for each other. Gno contracts provide the authoritative economic state, productive asset ownership, settlement and gameplay rules. The project explores persistent cooperative economies without relying entirely on centralized game servers.

The public client is configured for the V013 Onyx testnet route. V016 is a unified World and Market release candidate without an approved public signing route. The documentation CI has verified coverage of 580 nonlegacy, non-test exported source declarations and 1,151 local links. These results establish source documentation coverage, not an audited deployed ABI or production certification. Independent auditing, sustained adoption and mainnet readiness remain to be established.

### Goals and deliverables

1. **Security:** commission an independent review of authorization, ownership, token and NFT accounting, escrow, settlement, reward issuance, staking liabilities, replay protection, atomicity and migration. Publish findings and remediation evidence subject to responsible vulnerability disclosure.
2. **Economic validation:** publish reproducible profession income comparisons, supply and demand simulations, NPC issuance controls, economic invariants and adversarial tests. The objective is sustainable gameplay, not guaranteed returns or token price appreciation.
3. **Developer tooling:** prepare standalone, reusable components for API documentation validation, release inventories, invariant testing, indexed rankings and bounded escrow. Discuss permissive licensing with the grants committee before any licensing commitment.
4. **Application improvements:** improve mobile performance, wallet recovery, onboarding and profession-specific workflows. Conduct a public testnet beta with a recruitment target of at least 50 testers, and publish aggregate usability and reliability results.
5. **Release readiness:** produce a reproducible deployment package, migration plan, security checklist and incident response procedure. Mainnet activation remains conditional on security findings, remediation, funding and release verification.

### Impact on gno.land’s developer ecosystem

Growhaven provides a practical workload for evaluating persistent state, frequent economic transitions, GRC20 and GRC721 integration, ownership, settlement and indexed queries. Its proposed reusable tooling, documented economic invariants, developer tutorials, gas and storage measurements and mobile wallet integration feedback can help other Gno developers build and validate stateful applications. Public progress reports will distinguish source tests, testnet observations and production evidence.

### Timeline and milestones

| Milestone | Proposed timing | Deliverables | Funding |
| --- | --- | --- | ---: |
| Security baseline | Weeks 1–4 | Reproducible release, agreed audit scope, initial assessment, threat model and remediation priorities | $10,000 |
| Contract hardening | Weeks 5–8 | Remediation, custody and settlement invariants, economic simulations and regression evidence | $13,000 |
| Tooling and public beta | Weeks 9–12 | Reusable tooling, integration documentation, mobile and wallet improvements, beta findings | $10,000 |
| Release verification | Weeks 13–16 | Remediation verification, deployment and migration procedures, monitoring and final report | $7,000 |
| **Total** | **16 weeks** | | **$40,000** |

The first milestone is a possible initial funding tranche, not the total request. The full request is USD 40,000 equivalent. Timing and funding disbursement are subject to agreement. If critical issues remain, the release will stay on testnet.

### Funding allocation

| Category | USD |
| --- | ---: |
| Independent security audit | 15,000 |
| Smart contract engineering | 8,000 |
| Frontend and mobile optimization | 7,000 |
| Infrastructure and deployment | 3,000 |
| Public beta and testing | 5,000 |
| Documentation and maintenance | 2,000 |
| **Total** | **40,000** |

Audit costs are preliminary estimates pending independent quotations. Funding is for engineering, security, infrastructure and ecosystem deliverables, not speculative liquidity or token price support.

## Contributions or related work for gno.land

- [Technical documentation](https://github.com/ntfound-dev/Growhaven/tree/main/docs/technical/gno)
- [Contract API reference](https://github.com/ntfound-dev/Growhaven/tree/main/docs/technical/gno/api)
- [Developer tutorials](https://github.com/ntfound-dev/Growhaven/tree/main/docs/technical/gno/guides)
- [Security model](https://github.com/ntfound-dev/Growhaven/blob/main/docs/technical/gno/security.md)
- [Economic invariants](https://github.com/ntfound-dev/Growhaven/blob/main/docs/technical/gno/invariants.md)
- [Documentation CI](https://github.com/ntfound-dev/Growhaven/actions/runs/49423554634)
- [Release status](https://github.com/ntfound-dev/Growhaven/blob/main/docs/technical/gno/current-status.md)

## Why are you and your team well-suited for this project?

I am an independent developer who has built Growhaven from an initial concept into a working testnet prototype and substantial Gno contract codebase. The existing implementation, documentation and reproducible development tooling demonstrate sustained development work. Independent security resources and deployment funding are currently limited. This proposal seeks the support necessary to address these gaps responsibly.

Growhaven currently uses a source-available license. Existing MIT grants and third-party permissions remain unaffected. I welcome discussion of permissive licensing for suitable standalone grant-funded components while preserving original game branding and assets. No change to the existing license is implied by this application. Development progress will be tracked publicly through commits, CI, documentation and milestone reports.

## Referrals or examples of past work

- GitHub profile: https://github.com/ntfound-dev
- Growhaven repository: https://github.com/ntfound-dev/Growhaven
- Growhaven prototype: https://growhaven-pi.vercel.app/
