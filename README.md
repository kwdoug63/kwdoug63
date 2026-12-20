# Kenneth Wayne Douglas, MD

**Founder & CEO, Sober Agentic Infrastructure, Inc.** · *Operational Sobriety for the Agentic Era.*
**Founder & Creator, VAREK** · *Kernel-enforced, proof-checked authorization for AI agents.*

### About

I'm Ken — physician turned founder, based in Dallas-Fort Worth.

Founder & CEO of **Sober Agentic Infrastructure, Inc.** ([soberagents.ai](https://soberagents.ai)), building verification infrastructure for agentic AI. Creator of VAREK.

Medicine doesn't deploy systems that are "usually right" — it requires verification before action. I'm applying that standard to AI agents.

**Currently building:** tool-call authorization for enterprise AI agents (Claude Enterprise and Microsoft Copilot Studio in preview, ChatGPT Enterprise and Gemini Enterprise next) · signed decision evidence for security teams · whole-plan verification of agent action-graphs

**Background:** clinical medicine → AI safety infrastructure

---

## VAREK — Don't Trust. Verify.

[varek-lang.org](https://varek-lang.org) · [github.com/kwdoug63/varek](https://github.com/kwdoug63/varek) · MIT License · patent-pending

VAREK is an open-source authorization runtime for autonomous AI agents. The agent proposes an action; VAREK decides whether the policy allows it and enforces that decision at the operating system's kernel. Every agent action is proven allowed, or refused.

* **Three verdicts, fail-closed** — every decision is SATISFIED, UNSATISFIED or UNKNOWN. Only SATISFIED proceeds. UNKNOWN is refused or escalated to a person, never passed.
* **SMT decision procedure** — a purpose-built Satisfiability Modulo Theories (SMT) decision procedure decides file, network, program-launch and tool calls in microseconds, cross-checked against an off-the-shelf SMT solver.
* **Proof-checked** — every authorization carries a certificate that a small, independently written checker must accept before the call takes effect.
* **Kernel enforcement** — the Warden supervisor mediates the agent's calls at the kernel boundary through seccomp-BPF and seccomp user-notify, with Landlock and control groups holding the programs and sub-agents it launches.
* **Whole-plan verification** — an agent's declared action-graph is checked as a whole: every step against the policy, and the data flowing between steps.
* **No standing credentials** — the agent holds placeholders; real credentials are released only into requests a rule allows.
* **Human approval** — a risky call can wait for an approver from an identity provider, Slack or Teams, with single-use and capped approvals.
* **Tamper-evident evidence** — a signed, hash-chained verdict stream that an independent audit re-checks, exported as CycloneDX 1.6 and Open Cybersecurity Schema Framework (OCSF) events to Microsoft Sentinel, Splunk, OpenTelemetry and Google Security Operations (SecOps, preview).
* **Where it runs** — Linux hosts, Kubernetes (Amazon EKS and Red Hat OpenShift), Model Context Protocol (MCP) servers and calls, LangChain and LangGraph tool calls, and the tool-call hooks of Claude Enterprise and Microsoft Copilot Studio (preview). VAREK Enterprise is Red Hat certified on RHEL 9, and the Defense build runs with RHEL 9's FIPS 140-3 validated module.
* **OpenSSF Best Practices** — passing badge from the Open Source Security Foundation.

### VAREK the language

VAREK began as a statically typed, LLVM-compiled language for AI/ML pipelines, stable at v1.0. It replaces the Python + YAML + JSON Schema + Bash fragmentation of production AI systems with one typed language where pipelines are first-class and unsafe operations are not expressible.

* Hindley-Milner type inference extended with tensor shape tracking
* Pipeline declarations type-checked at compile time
* Python interop — `import python::numpy`, `import python::torch`
* A 20-command CLI with a package manager, and a 261-function standard library across 7 modules

Deterministic AI safety in depth: verified at compile time in the language, across the whole action-graph, and per action at the kernel.

---

## The Current Venture: Sober Agentic Infrastructure

[soberagents.ai](https://soberagents.ai)

We build model-agnostic, deterministic guardrails that sit between AI agents and critical infrastructure.

- **Deterministic Safety:** An SMT decision procedure proves each agent action allowed, or refuses it.
- **Plan Verification:** An agent's action-graph is checked as a whole, including the data that flows between its steps.
- **Liability Mitigation:** Closing the "Trust Gap" that keeps enterprises from deploying autonomous agents at scale, with signed evidence an auditor can check without trusting the vendor.

---

## The Founder Narrative: Forged in High-Stakes Environments

My approach to AI safety is not theoretical; it is forged in environments where failure is not an option:

- **Medical Precision:** Doctor of Medicine (MD), USC Keck School of Medicine. I understand systemic failure and the necessity of "clinical" guardrails in autonomous systems.
- **Language and Runtime Design:** Built VAREK from first principles — lexer, parser, type system, LLVM backend, standard library and package manager, then the Warden runtime, its SMT decision procedure and its independent proof checker.
- **Hardware Innovation:** Lead Author of **US Patent 12,037,144 B1** (*Space Railway*). I build systems that rely on the laws of physics and logic, not probability.
- **Software Innovation:** Lead Author of a three-patent portfolio forming a vertical kernel-to-formal-methods stack for agentic AI safety:
  - **US Provisional 64/006,104** · Filed Mar 15, 2026 — *Deterministic Safety Guardrails and Outcome Verification for Agentic Systems*
  - **US Provisional 64/059,592** · Filed May 7, 2026 — *Kernel-Level Interception Architecture for Autonomous Agent Containment*
  - **US Provisional 64/062,549** · Filed May 11, 2026 — *Compositional Pre-Execution Verification of Agent Action Plans*

  I build systems that rely on the laws of math and logic, not probabilistic guesswork.

---

## Technical Stack & Infrastructure

- **Warden runtime:** C · seccomp-BPF and seccomp user-notify · Landlock · cgroup v2 · OpenSSL 3 (SHA-384, ECDSA P-384; FIPS 140-3 mode on RHEL 9)
- **Formal Methods:** SMT decision procedure (bounded strings and bitvectors) · independent certificate checker · cross-check against a reference SMT solver
- **Tooling & Integrations:** Python (the `varek` command, audit, exporters) · Go (Kubernetes) · MCP · LangChain and LangGraph
- **Platforms:** RHEL 9 · Amazon Linux 2023 · Kubernetes (Amazon EKS, Red Hat OpenShift)
- **VAREK language:** Python (reference implementation) · LLVM IR via libLLVM-20 · Hindley-Milner type system

---

## Connect & Collaborate

- **VAREK:** [varek-lang.org](https://varek-lang.org)
- **Sober Agentic:** [soberagents.ai](https://soberagents.ai)
- **LinkedIn:** [linkedin.com/in/kwdoug63](https://linkedin.com/in/kwdoug63)
- **Email:** kenneth.douglas@soberagents.ai

---

> *"We don't need smarter models; we need soberer infrastructure."*
