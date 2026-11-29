# BoltyBolterson

**Sovereign Execution, Verification & Settlement.** I build agent harnesses, local forensic retrieval, and non-custodial settlement protocols in **Rust, Swift, and Python** at [**XETENET**](https://github.com/xetenet).

**Consulting:** I work with engineering teams on agent verification harnesses, local-first agent infrastructure and non-custodial settlement architecture. Write to contact@xete.net.

![XETENET: Sovereign Execution, Verification & Settlement](./xetenet-architecture.svg)

---

### Core Architecture & Systems

| System | Domain | What It Does |
| :--- | :--- | :--- |
| **[`xetenet/kbkit`](https://github.com/xetenet/kbkit)** | **Canonical State & Governance** | Single-binary Rust engine managing a 4-view project state (`By Project`, `By Topic`, `Index`, `Lineage`), reference/date/secret linting, rule-doc hash checks, Merkle-logged ingest, and read-only MCP/HTTP search. |
| **[`xetenet/xete-mcp`](https://github.com/xetenet/xete-mcp)** & **[`xete-programs`](https://github.com/xetenet/xete-programs)** | **E2EE Messaging & Atomic Settlement** | Non-custodial. Private `X25519` + `AES-256-GCM` bilateral negotiations (`uvx xete-mcp`, House Elf) paired with on-chain settlement: an immutable settlement program and an upgradeable OTC swap program that clears both legs of a trade in one transaction, in production as a mainnet NFT OTC desk. |
| **[`xetenet/redmachine`](https://github.com/xetenet/redmachine)** ([redmachine.dev](https://redmachine.dev)) | **Diff Verification** | Diff-scoped mutation testing CLI for Rust, Python, JS/TS and Go, with Swift in preview. It issues SHA-256-chained `KILLED` / `SURVIVED` receipts, so a test that cannot fail is caught. |
| **[`Verbatae`](https://verbatae.com)** | **Local Forensic Discovery** | Local engine with opt-in MCP. Quotes passages verbatim with file and page citations, never model summaries: **Concord** (search, verbatim output), **Chronos** (timelines), **Lacuna** (gap detection) and **Entity Views**. The public download is version 0.2.x. Version 11, a Rust rebuild of the engine with a Swift Mac interface, is in development. |
| **`Workforce`** & **`Side Car Brain`** | **Local Orchestration** | In development, not yet public. A local multi-step execution harness that hash-locks each plan before dispatch, gives each step a fresh context window, and parks open questions in an operator inbox. |
| **[`xetenet/public_good`](https://github.com/xetenet/public_good)** | **Open Tooling & Essays** | CC0-1.0 guides, the gate-retrospective audit pattern, and writeups on verifying AI work. |

---

### Engineering Principles

* **No unchecked passes:** if a change is not backed by a mutation receipt, a Merkle log entry, or a verbatim source citation, it is not verified.
* **User and keypair sovereignty:** local-first execution and non-custodial on-chain settlement. Keys stay with the operator.
* **Private negotiation, public atomic clearing:** message bodies stay end-to-end encrypted off-chain; the terms that settle are public and auditable on-chain.
