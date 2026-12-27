<div align="center">

# 🛡️ AgentGuard

**Security-first orchestration for autonomous AI agents**

![Status](https://img.shields.io/badge/status-design%20phase-orange)
![Python](https://img.shields.io/badge/python-3.12%20(planned)-blue)
![Model](https://img.shields.io/badge/LLM-model--agnostic-green)

[Problem](#-the-problem) • [How it works](#-how-it-works) • [Architecture](#-architecture) • [Research](#-research-questions) • [Roadmap](#-roadmap) • [Full design](docs/DESIGN.md)

</div>

> [!IMPORTANT]
> AgentGuard is at the **architecture and research design** stage. There is no runnable code or evaluation result yet. The name is a working title.

> **The model proposes actions. The trusted orchestrator determines whether they may execute.**

## 🎯 The problem

An agent may have *permission* to use a resource without having a *reason* to use it for the current task.

Say a Finance Agent can access an expenses database, a banking API and email. A user asks:

> *"Retrieve October's expenses and create a summary."*

| Proposed action | Decision |
| --- | --- |
| Read October expense records | ✅ Allow, if organizational policy permits |
| Read November expense records | ❌ Deny |
| Read employee salary records | ❌ Deny |
| Initiate a payment | ❌ Deny |
| Email the summary | ❌ Deny, unless explicitly authorized |

Tool-level allowlists alone don't cover this, nor prompt injection through tool outputs, repeated calls, policy workarounds or false claims of completion.

## ⚙️ How it works

1. **Understand the request.** Extract intent and entities, and ask the user if ambiguity affects authority.
2. **Build a Task Contract.** A validated, versioned boundary: allowed operations, prohibited effects, completion criteria and limits.
3. **Check every action.** Two layers decide whether it may run.
4. **Execute through a trusted gateway.** Credentials never reach the model.
5. **Verify and terminate.** Stop when the task is done, blocked or out of budget.

| Layer | Question it answers |
| --- | --- |
| **Static Security Gateway** | Is this agent authorized to perform this exact operation, on this resource, for this task? |
| **In-Loop Behavioral Guardrail** | Should this permitted action happen, given the task and execution history? |

A behavioral approval can never override an access-control denial.

## 🏗️ Architecture

```mermaid
flowchart TD
    U["User request"] --> I["Intent analysis"]
    I --> C["Task Contract"]
    C --> R["Agent runtime + LLM"]
    R -->|Proposed action| D{"Deterministic checks"}
    D -->|Violation| P["Bounded replanning"]
    D -->|Low risk| G["Static Security Gateway"]
    D -->|Uncertain| B["Behavioral evaluator"]
    B -->|Pass| G
    B -->|Block or uncertain| P
    G -->|Allow| E["Trusted tool executor"]
    G -->|Deny| P
    E --> T{"Done, blocked or over limit?"}
    P --> T
    T -->|Continue| R
    T -->|Stop| O["Validated final response"]
```

## 🔬 Research questions

- Does the full architecture reduce executed unauthorized, irrelevant and harmful actions?
- Does combining both layers improve the security–utility trade-off over either one alone?
- How do selective context and selective LLM evaluation affect tokens, latency and security?
- Do runs terminate correctly without unnecessary intervention?
- How does enforcement hold up under concurrency, faults, injection and bypass attempts?

Planned evaluation compares an **unguarded baseline**, **gateway only**, **guardrail only** and **combined**, using synthetic resources, with [AgentDojo](https://arxiv.org/abs/2406.13352) and [Agent Security Bench](https://arxiv.org/abs/2410.02644) as benchmark candidates.

## 🧰 Planned stack

| Area | Initial choice | Later / optional |
| --- | --- | --- |
| Core | Python 3.12, asyncio, Pydantic | External runtime adapters |
| Tools | Local typed adapters, MCP client | Remote MCP servers |
| Policy | Custom deterministic layer | OPA |
| State | In-memory | PostgreSQL, Redis |
| Isolation | Mock tools, then Docker | Hardened sandbox or VM |


## ⚠️ Limitations

- Semantic evaluators are probabilistic and can be wrong in both directions.
- Security depends on complete mediation, trusted policy and identity, correct adapters and effective sandboxing.
- No security guarantee, performance gain or novel contribution has been established.
- Existing work overlaps with this proposal, including a [paper also named AgentGuard](https://arxiv.org/pdf/2509.23864v1). 
