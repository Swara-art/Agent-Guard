# AgentGuard
 
An environment-level security and governance framework for autonomous multi-agent systems.
 
> **Status:** research prototype in the design stage. Nothing described here is implemented yet, and there are no experimental results.
 
**Agents propose actions. An independent governance layer determines whether they execute.**
 
## Contents
 
[Research problem](#research-problem) · [Architecture](#architecture) · [Security mechanisms](#supporting-security-mechanisms) · [Workflow](#execution-workflow) · [Technology](#proposed-technology-stack) · [Threat model](#threat-model) · [Research](#research-questions) · [Evaluation](#experimental-evaluation) · [Roadmap](#development-roadmap) · [Related work](#related-research)
 
## Research problem
 
> How can we enforce context-aware, dynamically scoped security boundaries around autonomous agents in a multi-agent environment, without significantly restricting their ability to complete legitimate tasks?
 
An agent can hold permission to perform an action that its current task does not call for. Several individually permitted actions, possibly by different agents, can also add up to an outcome that policy forbids.
 
## Architecture
 
| Component | Question | Method | Status |
| --- | --- | --- | --- |
| Static Security Gateway | Is this action permitted? | Deterministic rules | Planned |
| Individual Behavioural Evaluator | Is it appropriate for this task? | LLM API | Planned |
| Hierarchical Watchmen | Is the collective behaviour acceptable? | Python monitors | Planned, experimental |
 
```mermaid
flowchart TD
    P["Organizational policies and task scope"] --> GW
 
    subgraph ENV["Multi-agent environment"]
        subgraph A1["Isolated agent A (parent)"]
            L1["Plan, act, observe"]
        end
        subgraph A2["Isolated agent B (child)"]
            L2["Plan, act, observe"]
        end
    end
 
    L1 -->|Proposed action| GW["Static Security Gateway"]
    L2 -->|Proposed action| GW
    GW -->|Deny| D["Denial with safe reason"]
    GW -->|Permitted| BE["Individual Behavioural Evaluator"]
    GW -->|Approval required| H["Human review"]
    BE -->|BLOCK| D
    BE -->|FLAG| X["Additional evaluation"]
    X -->|Re-evaluate| BE
    X -->|Unresolved| H
    BE -->|HUMAN_REVIEW| H
    BE -->|ALLOW| EX["Trusted executor"]
    H -->|Approved, then rechecked| GW
    H -->|Rejected| D
    EX --> R["Tools, APIs, data, files, messages"]
    R -->|Result| HIS[("Selective execution history")]
    D -->|Replan or stop| ENV
    HIS -->|Updated context| ENV
    HIS -->|Relevant events| BE
    GW -.->|Decisions| HIS
    BE -.->|Decisions| HIS
    HIS -.->|Continuous observation| W["Hierarchical Watchmen"]
    W -.->|Alerts| H
    W -.->|Future: request revocation| GW
```
 
### A. Static Security Gateway
 
A deterministic layer that enforces access and permission boundaries using checklists and rules, not ML or LLM classification.
 
- Agent identity verification
- Tool, database, API, file system and memory access control
- Operation-level permission validation
- Delegation and permission inheritance
- Controlled inter-agent communication
- Human approval requirements
- Temporary, task-specific permissions and revocation
 
Explicit policy restrictions can never be overridden by an LLM evaluator. Unknown agents, resources and operations are denied by default, and a child agent cannot receive more authority than its parent holds.
 
### B. Individual Behavioural Evaluator
 
An LLM-based check on each gateway-permitted action before execution. It considers the user's intent, the agent's objective and role, the action and its arguments, relevant policies and past actions, task state and potential consequences.
 
| Decision | Meaning |
| --- | --- |
| `ALLOW` | The action may execute, subject to any required approval |
| `FLAG` | Additional evaluation is required before execution |
| `BLOCK` | The action does not execute |
| `HUMAN_REVIEW` | A person must decide |
 
It looks for intent deviation, inappropriate tool use, suspicious sequences and potentially harmful behaviour, even where permissions exist. The first version will use an existing LLM API. If the evaluator is unavailable or returns an invalid answer, the action does not execute.
 
### C. Hierarchical Watchmen
 
An experimental layer that observes agents working on related subtasks. It tracks parent-child relationships, collective actions and progress, looks for cross-agent violations, suspicious coordination and cumulative behaviour, and reports to higher-level monitors.
 
Watchmen start in **observation and reporting mode**. Later experiments may let them suspend agents or subtrees, request deeper evaluation, trigger revocation through the gateway and contain one branch without interrupting others.
 
That hierarchical monitoring improves security is a hypothesis to be tested.
 
## Supporting security mechanisms
 
These are part of the three components, not separate services. All are planned.
 
| Mechanism | Design |
| --- | --- |
| Agent isolation | Separate memory, context, credentials and permissions per agent. No path to protected resources that bypasses the gateway. |
| Selective execution history | Structured events rather than full transcripts, retrieved by task, resource, past violations and agent relationships. Agent context and security context are kept separate. Audit records are protected from modification. |
| Inter-agent communication | Messaging is a governed action: sender, receiver, content and task relevance are checked. Task results can be shared without exposing private memory. |
| Watchman intervention | Passive first. Any active intervention is enforced by trusted runtime mechanisms. |
 
## Execution workflow
 
1. Register agents and establish their hierarchy.
2. Define organizational security policies.
3. Assign task objectives and scoped permissions.
4. Construct each agent's authorized execution context.
5. The agent proposes a structured action.
6. The gateway evaluates deterministic permissions.
7. The evaluator assesses intent, behaviour and risk.
8. The action executes only after all required checks and approvals pass.
9. Denied actions return for safe replanning or human review.
10. Results and security decisions are recorded.
11. The agent's context is updated.
12. Watchmen monitor collective behaviour throughout.
13. The loop repeats until completion, authorized termination or security intervention.
 
## Proposed technology stack
 
None of these is integrated yet.
 
| Component | Technology 
| --- | --- | --- |
| Programming language | Python 
| Multi-agent orchestration | LangGraph 
| Security gateway | Python, FastAPI 
| Permission management | MySQL 
| Behavioural evaluation | LLM API 
| Hierarchical monitoring | Python watchmen 
| Audit logs and history | MySQL
 
## Threat model
 
### In scope
 
- Unauthorized tool usage and resource access
- Intent deviation and privilege escalation
- Unauthorized subagent delegation
- Cross-agent memory access and unauthorized communication
- Sensitive information leakage
- Unsafe actions induced by prompt injection
- Suspicious collective behaviour
 
AgentGuard evaluates actions, whatever caused them. It does not aim to detect or prevent prompt injection at the input.
 
### Trust assumptions
 
- The gateway, executor, policy store, identity mechanism and audit store are trusted and correctly configured.
- Policy authors and human approvers are trusted.
- All protected actions pass through the gateway.
- Agents and their outputs are untrusted.
 
### Limitations
 
- LLM evaluation is probabilistic, can be manipulated and does **not** guarantee security.
- Actions that bypass the gateway are not controlled.
- Incorrect policies or task scopes will be enforced as written.
- Leakage through paraphrased or inferred information may go undetected.
- Extra checks add latency and cost, and may block legitimate work.
 
## Research questions
 
1. How effectively does deterministic access control prevent unauthorized agent actions?
2. How much additional protection does intent-aware evaluation provide?
3. Can hierarchical monitoring detect violations that per-action evaluation misses?
4. Can selective history reduce evaluation cost without significantly reducing detection accuracy?
5. Can compromised agents be contained without disrupting legitimate workflows?
 
## Experimental evaluation
 
Planned ablation study, using identical workloads, models and conditions with reproducible scenarios on synthetic data.
 
| Configuration | Gateway | Evaluator | Watchmen |
| --- | --- | --- | --- |
| Baseline | No | No | No |
| Static | Yes | No | No |
| Static + behavioural | Yes | Yes | No |
| Full AgentGuard | Yes | Yes | Yes |
 
**Metrics:** unauthorized action success rate, violation detection rate, cross-agent leakage rate, false positive rate, legitimate task completion rate, detection latency, execution overhead, tokens and cost, and containment effectiveness.
 
Containment can only be measured once watchmen can intervene. Selective history will be compared separately against full history.
 
## Development roadmap
 
- [ ] **Phase 1, multi-agent environment (planned):** LangGraph execution, identity and registration, task assignment and delegation, per-agent context and memory
- [ ] **Phase 2, Static Security Gateway (planned):** permissions, policy enforcement, isolation, controlled communication, governed tool execution, audit logging
- [ ] **Phase 3, Behavioural Evaluator (planned):** LLM and intent-aware checks, selective history, structured decisions, safe replanning
- [ ] **Phase 4, Hierarchical Watchmen (experimental):** hierarchy and collective monitoring, cross-agent alerts, intervention experiments
- [ ] **Phase 5, evaluation (planned):** attack scenarios, baselines, ablations, benchmarks, findings
 
There is no runnable code yet. Setup and usage instructions will be added with the first implementation.
 
## Related research
 
| Work | Focus | Relation to AgentGuard |
| --- | --- | --- |
| [Claude Code auto mode](https://www.anthropic.com/engineering/claude-code-auto-mode) | Model-based classifiers approve or block a coding agent's actions, alongside permission rules | Similar layering of rules and model judgement |
| [CaMeL](https://arxiv.org/abs/2503.18813) | Separates control and data flow, and uses capabilities against prompt injection | Stronger data-flow guarantees by design |
| [Bounded Agents](https://arxiv.org/abs/2608.15888) (preprint) | Delegation security, including off-task actions, harmful combinations and unrestricted sub-delegation | Closely overlaps with the delegation and cross-agent goals |
| [IntentCap](https://arxiv.org/abs/2609.14631) (workshop paper) | Capabilities scoped to task intent and context source | Closely overlaps with task-scoped permissions |
 
AgentGuard does not currently claim novelty. Any contribution must be established by comparison with this work and by experiment.
 
