<div align="center">
  
<img src="https://raw.githubusercontent.com/Hatemshalaby15071979/Helix-Solutions/main/assets/helix-solutions-logo.png" alt="Helix Solutions" width="72" height="72" style="margin-bottom:0.5rem">

# Hatem Shalaby — Portfolio

*by Helix Solutions*

**Governed, offline-first, explainable AI tooling for contact-centre and back-office operations.**

![projects](https://img.shields.io/badge/projects-16-blue)
![licence](https://img.shields.io/badge/licence-MIT-blue)

</div>



<!-- badges:start -->

[![CI](https://github.com/Hatemshalaby15071979/Hatemshalaby15071979/actions/workflows/ci.yml/badge.svg)](https://github.com/Hatemshalaby15071979/Hatemshalaby15071979/actions)
![licence](https://img.shields.io/badge/licence-MIT-blue)
[![last commit](https://img.shields.io/github/last-commit/Hatemshalaby15071979/Hatemshalaby15071979)](https://github.com/Hatemshalaby15071979/Hatemshalaby15071979/commits/master)
![status](https://img.shields.io/badge/ci-success-brightgreen?label=success%20(2026-12-09))

*Measured 2026-12-10 — CI **success**; head `5299ac4` (2026-12-09); Python.*

<!-- No static test or coverage count is shown here: a frozen
     number decays silently. Run the suite for a current figure;
     the CI badge above is the live status. -->
<!-- badges:end -->

## Status

<!-- docs-sync:start -->
**Portfolio — the front door to Hatem Shalaby's governed, offline-first AI tooling.** Every repository on this account carries the same operating principles: evidence before claims, offline by default, a human always in the loop, and honesty about limits. No product release is published from this repository itself.
<!-- docs-sync:end -->

## Featured systems

Five systems, each with a specific operational job. Every number below was verified as of 2026-12-14 and links to its evidence; anything that could not be re-run here is labelled.

[![Helix-CX CI](https://github.com/Hatemshalaby15071979/Helix-CX/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Hatemshalaby15071979/Helix-CX/actions/workflows/ci.yml)
[![live-support-assistant CI](https://github.com/Hatemshalaby15071979/live-support-assistant/actions/workflows/ci.yml/badge.svg?branch=prog/main)](https://github.com/Hatemshalaby15071979/live-support-assistant/actions/workflows/ci.yml)
[![n8n-production-starter CI](https://github.com/Hatemshalaby15071979/n8n-production-starter/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Hatemshalaby15071979/n8n-production-starter/actions/workflows/ci.yml)
[![Helix-Codex CI](https://github.com/Hatemshalaby15071979/Helix-Codex/actions/workflows/ci.yml/badge.svg?branch=release/simulated-production-2026-11)](https://github.com/Hatemshalaby15071979/Helix-Codex/actions/workflows/ci.yml)
[![Mannschaft CI](https://github.com/Hatemshalaby15071979/Mannschaft/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Hatemshalaby15071979/Mannschaft/actions/workflows/ci.yml)

**Helix-CX status:** Engineering release candidate with a documented production gate process; self-assessed; NOT deployed; independent sign-offs open. ([detail](#portfolio-status-and-open-gates))

| System | Operational problem addressed | Verification (as of 2026-12-14) | Repo |
|---|---|---|---|
| **Helix-CX** | Bilingual Arabic/English contact-centre copilot: cited answers from the tenant's own procedures, a human approval for consequential actions, and tenants isolated in PostgreSQL. | Python; LangGraph + pgvector retrieval, HMAC-signed PostgreSQL RLS, and a durable approval outbox (transactional `resume_dispatch`). Status: Engineering release candidate with a documented production gate process; self-assessed; NOT deployed; independent sign-offs open. CI `ci.yml` green on `617ea4b` (run `47864339192`, 2026-12-07). | [Helix-CX](https://github.com/Hatemshalaby15071979/Helix-CX) |
| **LIVE Support Assistant** | Helps agents follow SOPs under handle-time pressure; a confidence gate escalates to a human when no answer is decisively better than the runner-up. | Local RAG prototype (TypeScript); CI `ci.yml` green on `96fc1405` (2026-11-27). The README publishes no static test count (it states the gate has 10 verification checks); the full JS suite was not re-run here. In the author-written 8-row "must refuse" set, **0 of 8** rows were auto-answered on simulated tenants; **6 of 52** out-of-scope questions and **1** deployed-path unsafe answer (an edge case logged in `docs/EVIDENCE.md`) are also recorded, so this is "safety-first by design", not "safe". | [live-support-assistant](https://github.com/Hatemshalaby15071979/live-support-assistant) |
| **n8n Production Starter** | Self-hosted n8n with hardened containers and a backup/restore path that is proven, not assumed. | Shell; CI `ci.yml` green on `834dc10f` (2026-11-27), including the backup/restore drill. The same `tests/roundtrip.sh` (dump → destroy → restore → compare) re-ran **PASS** here on 2026-12-07. Health is a local `make healthz` against `127.0.1:5678`; there is no hosted URL. | [n8n-production-starter](https://github.com/Hatemshalaby15071979/n8n-production-starter) |
| **Helix Prime** (WFM & Governance Core) | Deterministic Erlang C staffing, real-time adherence, CX risk scoring and deny-by-default RBAC behind one gated surface. | Python; **2,107** tests collected here on Python 3.12.15 (2026-12-07). The full suite did not complete here, so the passing count is as reported in the repo README (**2,107 passed**) and by CI `ci.yml`, green on `f012c4a1` (2026-11-27). Deny-by-default is covered by named tests `test_deny_by_default` and `test_deny_by_default_authorization`; Erlang C determinism by `test_same_inputs_produce_identical_semantic_metrics`. | [Helix-Codex](https://github.com/Hatemshalaby15071979/Helix-Codex) |
| **Mannschaft** | Listening-first German learning for A1–C2, local only, built for one learner — 18 hand-authored lessons at full depth, 12 with rendered audio (6 awaiting a VoiceStudio render), 6 VoiceStudio TTS voices, a learning loop with spaced repetition, dictation and an error log, a corpus cloze bank (126 exercises from 790 clips), an 18-question placement test, shadowing with browser speech recognition, a skill matrix (Hören/Lesen/Schreiben/Sprechen × A1–C2), a deeper dictionary (gender/plural, case table, lesson attestations, de-DE speech), writing practice with offline rule checks, offline clip transcripts (de-DE speech fallback), PWA offline, progress sync, 340 tests. | Python; **340** tests passed on Python 3.11–3.14 (CI green); `make validate` → 18 lessons 0 errors 0 warnings; `make check` → 340 passed; release `v6.0.1` tagged. Core 0.9 MB, full 213 MB with audio. | [Mannschaft](https://github.com/Hatemshalaby15071979/Mannschaft) |

### Portfolio status and open gates

<details>
<summary>Show status and open gates</summary>

- **Helix-CX:** engineering release candidate `v0.1.0-rc2`; CI green; production **NO-GO** — N12 (login fails under the least-privilege `helix_runtime` role, and CI only exercises the superuser role) plus owner and independent gates remain open. Self-assessed, not independently signed.
- **Helix-Codex (Helix Prime):** simulated-production classification on synthetic data; nine production-only gates remain red by design (signed evidence, certified isolation, external security/privacy review, deployment/DR evidence, named operations ownership).
- **Portfolio-wide:** synthetic fixtures are labelled; production gates stay red until external evidence (signed packs, certified isolation, external audit, legal/privacy review) is supplied. No product release is published from this repository.

</details>

## About

**Hatem Shalaby** — Contact Centre Operations and AI Implementation Lead, focused on WFM and CX transformation.

I build tools that answer operational questions with **evidence, not adjectives**: every answer points to a record you can check, nothing important runs without a human approving it, and everything works locally — no cloud required, no data leaving the machine.

> Code is open. Data stays with you. A human is always in charge.

## Portfolio

<details>
<summary><strong>Full portfolio (16 repositories)</strong></summary>

| Project | Purpose | Status | Repo |
|---|---|---|---|
| **Helix-CX** | Bilingual Arabic/English contact-centre copilot: cited answers from your own procedures, human approval for consequential actions, tenants isolated in PostgreSQL | v0.1.0-rc2, CI green (1,169 passed / 11 skipped); production NO-GO (N12) | [Hatemshalaby15071979/Helix-CX](https://github.com/Hatemshalaby15071979/Helix-CX) |
| **Helix-Codex** (Helix-Prime) | Governed local-first operations core: six engines, nine AI roles, fail-closed gate by design | Simulated production, production gates red by design | [Hatemshalaby15071979/Helix-Codex](https://github.com/Hatemshalaby15071979/Helix-Codex) |
| **Sign-off** | Signed, offline evidence packs answering how AI touched a customer's records | v0.1.0, locally verified (not shipment-ready) | [Hatemshalaby15071979/Sign-off](https://github.com/Hatemshalaby15071979/Sign-off) |
| **Assay** | Offline sheet checks with a hash-chained report pack and a named human for every judgement call | 0.4.0, pre-release candidate | [Hatemshalaby15071979/Assay](https://github.com/Hatemshalaby15071979/Assay) |
| **Mannschaft** | Listening-first German learning for A1–C2, local only, built for one learner | V6, 18 lessons, local release | [Hatemshalaby15071979/Mannschaft](https://github.com/Hatemshalaby15071979/Mannschaft) |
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

</details>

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
