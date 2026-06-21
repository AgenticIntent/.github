# Agentic Finance Research Program

The emergence of AI agents changes three fundamental questions in financial infrastructure.

Historically, infrastructure providers competed for **developers**. Increasingly, they will compete for **agents** — the systems that now sit between a developer's intent and the financial service that fulfills it.

This research program explores the three layers agentic finance requires, and builds a working artifact for each.

---

## Layer 1 — Usability

**Can an agent use this infrastructure?**

Financial products were designed for human developers. Agents need machine-readable interfaces: structured schemas, tool definitions, and executable workflows — not prose docs.

Explored through **[FinAgent](https://github.com/AgenticIntent/FinAgent)**.

## Layer 2 — Selection

**Will an agent choose this infrastructure?**

Being usable does not guarantee being selected. Agents increasingly *are* the discovery and integration layer between developers and financial services — so being chosen, and knowing why you weren't, becomes measurable and ownable.

Explored through **[FinRank](https://github.com/AgenticIntent/FinRank)**.

## Layer 3 — Assurance

**Should an agent be allowed to execute this action — and did execution remain faithful to the user's intent?**

The hardest problem in agentic finance is not execution. It is **trust**. An agent can be compromised, prompt-injected, delegated authority incorrectly, or execute a transaction that satisfies a signed mandate while violating what the user actually intended.

Explored through **[FinTrust](https://github.com/AgenticIntent/FinTrust)**.

---

## Core thesis

As infrastructure becomes agent-accessible, **value moves upward through the stack.**

Many organizations are building the lower layers:

- payment rails
- wallets
- settlement systems
- authorization protocols

Far fewer are addressing the higher ones:

- agent selection
- execution assurance
- intent faithfulness
- dispute-grade evidence

The market becomes *less* crowded as you move up — the same way the authorization *standard* (OAuth) commoditized while the operational-trust layer on top of it (Okta, Auth0) accrued the durable value. The goal of this program is to understand and prototype those higher layers **before** they become mainstream infrastructure requirements.

---

## The three projects

| Project | Question | Layer |
|---|---|---|
| **[FinAgent](https://github.com/AgenticIntent/FinAgent)** | Can an agent *use* this infrastructure? | Usability |
| **[FinRank](https://github.com/AgenticIntent/FinRank)** | Will an agent *choose* this infrastructure? | Selection |
| **[FinTrust](https://github.com/AgenticIntent/FinTrust)** | Should execution occur — and can it later be *proven faithful* to the user's intent? | Assurance |

Each is built, tested, and runs offline (Next.js + TypeScript + Prisma/SQLite; no paid keys required). See each repo's `README.md` and its 2–3 minute `DEMO.md`.

---

## Start here

If you review only one project, start with **FinTrust**. The central question is simple to state and hard to answer:

> Execution matched the mandate. Did the mandate remain faithful to the user's intent?

That question sits at the intersection of payments, compliance, authorization, delegation, evidence, and AI systems — and is the primary focus of this research program. FinTrust answers it as a structured, auditable ledger (what was *verified*, what was *contradicted*, what remains *unverifiable residue*), with cryptographic, tamper-evident evidence — not a black-box score.

---

*A progression, not a portfolio: **Usability → Selection → Assurance.***
