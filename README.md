<div align="center">
  <img src="agent-relay-logo.svg" width="88" alt="Agent Relay logo" />
  <h1>Agent Relay</h1>
  <p><strong>Orchestrate AI agents. Track every handoff. Stay in control.</strong></p>
  <p>A visual orchestration workspace for AI-powered software engineering.</p>
  <p><a href="README_RU.md">Русская версия</a> · <a href="#the-workflow">Workflow</a> · <a href="#capabilities">Capabilities</a> · <a href="#roadmap">Roadmap</a></p>
</div>

![Agent Relay interactive demo: task cards moving between AI agents](agent-relay-demo.gif)

<p align="center"><sub>Interactive product demo using the MOEXLive example project.</sub></p>

## Why Agent Relay?

As software development moves toward teams of AI agents, the challenge is no longer just generating code. It is coordinating work, passing the right context between specialized agents, verifying results, and keeping people in control.

**Agent Relay brings the entire development workflow into one visual workspace.** Instead of switching between isolated agent sessions, developers can follow a task from its initial requirements to review and release readiness.

## The workflow

```mermaid
flowchart TB
    subgraph PLAN["Plan"]
        direction LR
        Goal["Task & criteria"] --> C["Coordinator"] --> A["Architect"]
    end
    subgraph BUILD["Build & verify"]
        direction LR
        D["Developer"] --> T["Tester"] --> R["Reviewer"]
    end
    subgraph RELEASE["Release decision"]
        direction LR
        M["Release Manager"] --> H["Human approval"] --> S["Merge / release"]
    end
    PLAN --> BUILD --> RELEASE
    classDef c fill:#163b35,stroke:#57dfbc,color:#ffffff
    classDef a fill:#172d47,stroke:#85b4ff,color:#ffffff
    classDef d fill:#302342,stroke:#c7a6ff,color:#ffffff
    classDef t fill:#453021,stroke:#ffa66e,color:#ffffff
    classDef r fill:#412338,stroke:#ff98c8,color:#ffffff
    classDef m fill:#403421,stroke:#ffd27b,color:#ffffff
    classDef h fill:#25364c,stroke:#a8c9ff,color:#ffffff
    class C,S c
    class A a
    class D d
    class T t
    class R r
    class M m
    class Goal,H h
    style PLAN fill:#edf6f1,stroke:#57dfbc,color:#15352e
    style BUILD fill:#edf2fa,stroke:#85b4ff,color:#172d47
    style RELEASE fill:#fff5e2,stroke:#ffd27b,color:#403421
```

The coordinator selects an appropriate route, specialized agents exchange task context, and independent checks provide evidence for release decisions. Parallel work is possible when dependencies allow it.

<details>
<summary><strong>Explore the six agent roles</strong></summary>

| Role | Responsibility |
| --- | --- |
| Coordinator | Clarify scope, acceptance criteria, and the task route. |
| Architect | Evaluate design, dependencies, and engineering risks. |
| Developer | Implement the agreed changes. |
| Tester | Validate behavior and capture test results. |
| Reviewer | Independently assess quality and requirements. |
| Release Manager | Check readiness and coordinate the release or merge. |

</details>

## Capabilities

| Capability | What it is designed to provide |
| --- | --- |
| **Visual orchestration** | Live-style team map, task queue, status and animated handoffs. |
| **Flexible routing** | Automatic, semi-automatic, and manual task routes; parallel stages where appropriate. |
| **Context & budget control** | Visibility into context handoffs, compression, token budgets, and estimated costs. |
| **Configurable agents** | Selection of AI client, model, and execution limits for each role. |
| **Quality gates** | Acceptance criteria, test evidence, review findings, and explicit human approval. |
| **Recovery & traceability** | Checkpoints, task history, and recovery after interruptions or model limits. |

### Human control is built into the process

```mermaid
flowchart TB
    A["Task execution"] --> B["Test & review evidence"] --> C{"Human approval"}
    C -->|Approve| D["Release / merge"]
    C -->|Request changes| E["New revision"] --> A
    A -.->|Interruption| F["Checkpoint"] --> G["Restore context"] --> A
    classDef active fill:#163b35,stroke:#57dfbc,color:#ffffff
    classDef check fill:#172d47,stroke:#85b4ff,color:#ffffff
    classDef decision fill:#403421,stroke:#ffd27b,color:#ffffff
    classDef recovery fill:#302342,stroke:#c7a6ff,color:#ffffff
    class A,D active
    class B,E check
    class C decision
    class F,G recovery
```

## Roadmap

- [x] Interactive multi-agent workflow prototype
- [ ] Connect real AI clients and task execution
- [ ] Repository integration and CI/CD quality gates
- [ ] Persistent checkpoints, context management, and recovery
- [ ] Team-level reporting and public documentation

## The expected value

- **Less coordination overhead:** fewer manual handoffs and fewer disconnected agent sessions.
- **Faster feedback:** testing and review become visible stages instead of hidden work.
- **More predictable delivery:** track progress, blockers, and context usage without losing the human approval gate.
- **Better continuity:** preserve the decisions and state needed to resume interrupted work.

Agent Relay is designed to help developers spend more time on engineering decisions and less time managing the process around them.

---
<p><sub>Project in active development. The GIF shows an interactive prototype; agent execution, token usage, and costs are simulated. Live integrations are roadmap items. The implementation is currently private.</sub></p>
