<div align="center">
  
<img src="https://raw.githubusercontent.com/Hatemshalaby15071979/Helix-Solutions/main/assets/helix-solutions-logo.png" alt="Helix Solutions" width="72" height="72" style="margin-bottom:0.5rem">

# Hatem Shalaby — Portfolio

<!-- badges:start -->

![contact](https://img.shields.io/badge/email-hatemismail2011@gmail.com-blue)
![linkedin](https://img.shields.io/badge/LinkedIn-Hatem%20Shalaby-0077b5)
![location](https://img.shields.io/badge/location-Egypt-green)

*AI Systems Architect | Operations Transformation Leader | Builder of Governed AI Systems,*
*AI Systems Architect who combines operational leadership, software architecture, learning systems, and AI into complete business solutions*

<!-- badges:end -->

**Governed, offline-first, explainable AI tooling for contact-centre and back-office operations.**

![projects](https://img.shields.io/badge/projects-16-blue)
![licence](https://img.shields.io/badge/licence-MIT-blue)

</div>

## Status

<!-- docs-sync:start -->
**Portfolio — the front door to Hatem Shalaby's governed, offline-first AI tooling.** Every repository on this account carries the same operating principles: evidence before claims, offline by default, a human always in the loop, and honesty about limits. No product release is published from this repository itself.
<!-- docs-sync:end -->

## About

**Hatem Shalaby** — Contact Centre Operations and AI Implementation Lead, focused on WFM and CX transformation.

I build tools that answer operational questions with **evidence, not adjectives**: every answer points to a record you can check, nothing important runs without a human approving it, and everything works locally — no cloud required, no data leaving the machine.

> Code is open. Data stays with you. A human is always in charge.

## Portfolio

| Project | Purpose | Status | Repo |
|---|---|---|---|
| **Helix-CX** | Bilingual Arabic/English contact-centre copilot: cited answers from your own procedures, human approval for consequential actions, tenants isolated in PostgreSQL | v0.1.0-rc2, CI green (1,169 passed / 11 skipped); production NO-GO (N12) | [Hatemshalaby15071979/Helix-CX](https://github.com/Hatemshalaby15071979/Helix-CX) |
| **Helix-Codex** (Helix-Prime) | Governed local-first operations core: six engines, nine AI roles, fail-closed gate by design | Simulated production, production gates red by design | [Hatemshalaby15071979/Helix-Codex](https://github.com/Hatemshalaby15071979/Helix-Codex) |
| **Sign-off** | Signed, offline evidence packs answering how AI touched a customer's records | v0.1.0, locally verified (not shipment-ready) | [Hatemshalaby15071979/Sign-off](https://github.com/Hatemshalaby15071979/Sign-off) |
| **Assay** | Offline sheet checks with a hash-chained report pack and a named human for every judgement call | 0.4.0, pre-release candidate | [Hatemshalaby15071979/Assay](https://github.com/Hatemshalaby15071979/Assay) |
| **Mannschaft** | Listening-first German learning for A1–C2, local only, built for one learner | V6, 12 lessons, local release | [Hatemshalaby15071979/Mannschaft](https://github.com/Hatemshalaby15071979/Mannschaft) |
| **CompliProof** | Reconciles two CSV exports by key into an HTML/PDF/CSV evidence pack, hash-chained audit | Pre-production candidate, 7 P0 open | [Hatemshalaby15071979/CompliProof](https://github.com/Hatemshalaby15071979/CompliProof) |
| **createlee** | Synthetic Sign-off-shaped fixtures to rehearse the evidence gate before client data | Fixtures, rehearsal only | [Hatemshalaby15071979/createlee](https://github.com/Hatemshalaby15071979/createlee) |
| **live-support-assistant** | Explainable local RAG prototype that escalates instead of guessing | Prototype, shadow-mode pilot | [Hatemshalaby15071979/live-support-assistant](https://github.com/Hatemshalaby15071979/live-support-assistant) |
| **Study-Studio** | Private local-first AI tutor: lessons, quizzes, glossaries and bilingual podcasts | Development | [Hatemshalaby15071979/Study-Studio](https://github.com/Hatemshalaby15071979/Study-Studio) |
| **Helix-Education** | Event-sourced learning engine with a replayable, sealed learner record | Development | [Hatemshalaby15071979/Helix-Education](https://github.com/Hatemshalaby15071979/Helix-Education) |
| **L-D-Command-Center** | Desktop learning and career workstation that runs on your laptop | Development | [Hatemshalaby15071979/L-D-Command-Center](https://github.com/Hatemshalaby15071979/L-D-Command-Center) |
| **SigmaHelix-OS** | A personal operating system on your own machine — tasks, notes, projects and calendar | Development | [Hatemshalaby15071979/SigmaHelix-OS](https://github.com/Hatemshalaby15071979/SigmaHelix-OS) |
| **work-samples** | Three self-contained exercises demonstrating the operations-to-software mapping | Static | [Hatemshalaby15071979/work-samples](https://github.com/Hatemshalaby15071979/work-samples) |
| **Helix-Solutions** | The master website and brand hub — canonical logo, films, and public index | Live on GitHub Pages | [Hatemshalaby15071979/Helix-Solutions](https://github.com/Hatemshalaby15071979/Helix-Solutions) |
| **n8n-production-starter** | Hardened self-hosted n8n + PostgreSQL + optional local model, with backups proven by restore | Working locally; external TLS/tunnel and scan evidence outstanding | [Hatemshalaby15071979/n8n-production-starter](https://github.com/Hatemshalaby15071979/n8n-production-starter) |
| **Helix-Matrix** | Standalone day-OS reference matrix mapping floor symptoms to governed systems, with a 24-lesson path | v1.0.0, loopback-only, 28 tests | [Hatemshalaby15071979/Helix-Matrix](https://github.com/Hatemshalaby15071979/Helix-Matrix) |

## Design philosophy

Every project in this portfolio shares the same operating principles:

1. **Evidence before claims.** A decision is gated, recorded, and inspectable before it runs. No generative model sits in the execution path — a hallucinated action is an SLA breach, not a quirky output.
2. **Offline by default.** Tools run on the customer's own machine, make no network calls in the evidence path, hold no credentials, and touch no production systems.
3. **Human in the loop.** Nothing is saved, sent, or executed before explicit human approval. The machine never auto-signs, never paraphrases an answer, and never classifies a system as high-risk.
4. **Honest about limits.** Synthetic fixtures are labelled `simulated`; production gates remain red until external evidence (signed packs, certified isolation, external audit, legal/privacy review) is supplied.

## How this was built

These repositories are AI-assisted, and the `AGENTS.md` files in each one say so. The division of labour, stated plainly:

- **Designed and decided by the owner.** Hatem Shalaby designed the systems — the engine architecture, the governance and fail-closed gate model, the role seats, and the evidence standard — and he made every public-number decision. The operational judgment that the design is built on (28 years on contact-centre and aviation floors) is his own.
- **Implemented with AI coding agents.** Day-to-day implementation, test authoring, and documentation were carried out by large language models in CLI coding assistants (Claude-family agents, Codex/CodeBuddy, and OpenMausBot multi-agent setups that also drive the ledger, CI, and cross-repo governance). The agents write the code; they do not write the claims.
- **Verified by the owner and by the repo itself.** Every number a README publishes is reproducible from the repository: a test suite with a pinned command, dated evidence packs, and CI runs. Where a number cannot be reproduced, the README says so and drops it.

An AI-assisted repo is not a defect to hide; it is the working method. What stays human is responsibility: the owner reviews, directs, and stands behind every claim in these files.

## Contact

- **Email:** [hatemismail2011@gmail.com](mailto:hatemismail2011@gmail.com)
- **LinkedIn:** [linkedin.com/in/hatem-shalaby-202902127](https://www.linkedin.com/in/hatem-shalaby-202902127/)
- **GitHub:** [github.com/Hatemshalaby15071979](https://github.com/Hatemshalaby15071979)

## Licence

MIT
