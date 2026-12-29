<div align="center">
  <img src="agent-relay-logo.svg" width="88" alt="Agent Relay logo" />
  <h1>Agent Relay</h1>
  <p><strong>Orchestrate AI agents. Track every handoff. Stay in control.</strong></p>
  <p>A visual orchestration workspace for AI-powered software engineering.</p>
  <p><a href="README_RU.md">Русская версия</a> · <a href="#the-workflow">Workflow</a> · <a href="#capabilities">Capabilities</a> · <a href="#architecture-and-connectivity">Architecture</a> · <a href="#roadmap">Roadmap</a></p>
</div>

![Agent Relay interactive demo: task cards moving between AI agents](agent-relay-demo.gif)

<p align="center"><sub>Interactive product demo using the MOEXLive example project.</sub></p>


## Why Agent Relay?

**Agent Relay is a control center for specialized AI agents in software engineering.** Instead of juggling disconnected chats, developers get a single workspace spanning requirements, architecture, implementation, testing, review, and the merge decision.

The platform is designed around three principles:

- **Orchestration, not manual prompt forwarding.** Every role has a defined objective, context, permissions, and deliverable.
- **Freedom of AI choice.** Models and clients are replaceable components, not permanent parts of a role.
- **Control, not opaque automation.** Decisions, changes, checks, budgets, and human actions remain visible in task history.

The first specialization targets Android Studio on Windows, Kotlin and Jetpack Compose, with support for existing Java/XML code. The provider- and IDE-independent core is designed to accommodate other tools, languages, and server deployments over time.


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


### Flexible routing: not every task needs the entire team

The coordinator selects roles according to complexity and risk. Automatic routing proposes a sequence, semi-automatic routing allows human adjustments, and manual routing delegates a standalone assignment with a report. Test planning may run alongside architecture; actual tests must pass before review of the same candidate.


| Scenario | Route |
| --- | --- |
| Architecture change | Coordinator → Architect → Developer → QA → Reviewer → Release Manager |
| Small fix | Coordinator → Developer → QA → Reviewer → Release Manager |
| Human-authored patch | Coordinator → QA → Reviewer → Release Manager |
| Read-only analysis | Architect or Reviewer → report, no merge |

## Architecture and connectivity

### One workflow, interchangeable AI clients

Agent Relay separates a role from its execution backend. A common adapter contract is intended to let new clients join without rewriting routing rules, task history, or quality gates. Codex is the first planned live integration for v1.0; additional providers and self-hosted models are expansion targets.



```mermaid
flowchart TB
    UI["IDE / browser dashboard"] --> CORE["Orchestration core"]
    CORE --> PROFILES["Role profiles & permissions"]
    PROFILES --> AD["Common adapter contract"]
    AD --> C["Codex"]
    AD --> CL["Claude Code"]
    AD --> S["Local / hosted AI"]
    AD --> MORE["Other providers"]
    CORE --> DB["Local history & memory"]
    classDef mint fill:#163b35,stroke:#57dfbc,color:#ffffff
    classDef blue fill:#172d47,stroke:#85b4ff,color:#ffffff
    classDef purple fill:#302342,stroke:#c7a6ff,color:#ffffff
    classDef orange fill:#453021,stroke:#ffa66e,color:#ffffff
    classDef pink fill:#412338,stroke:#ff98c8,color:#ffffff
    classDef gold fill:#403421,stroke:#ffd27b,color:#ffffff
    class UI,CORE mint
    class PROFILES,AD blue
    class C,CL,S,MORE purple
    class DB gold
```


<details>
<summary><strong>Independent role settings: what can be configured</strong></summary>

| Setting | Purpose |
| --- | --- |
| Name and specialization | Role instructions, skills, stable identity, and history. |
| AI client and account | Assign an available connection to a particular agent. |
| Model and reasoning level | Independent profiles for analysis, coding, testing, or review. |
| Tokens and cost | Local budgets, available provider telemetry, alerts, and stops. |
| Access | Allowed files, tools, commands, and approval requirements. |
| Reliability | Timeouts, bounded retries, diagnostics, and checkpoints. |

For example, the developer could use Codex, the reviewer Claude Code, and a separate analysis role a model running on a private AI server, **once the corresponding adapters are implemented**. Each connection is assessed for supported models, sessions, tools, interruption, usage reporting, and image input. A model appearing in a catalog does not prove execution access.

Switching a model or backend is designed to preserve requirements, the code version, decisions, test evidence, and the next step. A switch requires explicit human confirmation and compatibility checks. Internal chat state is not assumed to be portable; the handoff transfers only available, portable context. A switch never resets budgets, expands permissions, or silently enables paid API billing.

</details>

### A second computer as a control station

The main workstation runs tasks in Android Studio. A second computer opens the Agent Relay dashboard in a standard browser on the local network to monitor progress, submit permitted tasks, and send feedback. No IDE or AI client is needed on that device. A separate dashboard window on a second monitor is also planned.



```mermaid
flowchart TB
    subgraph MAIN["PC 1 · Development workstation"]
        K["Android Studio / Agent Relay"]
        K --> O["Queue, agents, memory"]
        O --> G["Worktree / Gradle / Git"]
        O --> P["AI provider & GitLab"]
    end
    subgraph SECOND["PC 2 · Control station"]
        B["Standard browser"]
        B --> V["Status, tasks, feedback"]
    end
    B <-->|"Secure LAN connection"| K
    K --> A["Local MR approval"]
    classDef mint fill:#163b35,stroke:#57dfbc,color:#ffffff
    classDef blue fill:#172d47,stroke:#85b4ff,color:#ffffff
    classDef purple fill:#302342,stroke:#c7a6ff,color:#ffffff
    classDef orange fill:#453021,stroke:#ffa66e,color:#ffffff
    classDef pink fill:#412338,stroke:#ff98c8,color:#ffffff
    classDef gold fill:#403421,stroke:#ffd27b,color:#ffffff
    class K,O mint
    class G,P blue
    class B,V purple
    class A gold
    style MAIN fill:#102a2b,stroke:#57dfbc,color:#ffffff
    style SECOND fill:#20223b,stroke:#c7a6ff,color:#ffffff
```


<details>
<summary><strong>Remote control and security boundaries</strong></summary>

- **Observer:** team map, task queue, statistics, and sanitized event history.
- **Operator:** also submit and run permitted tasks, pause work, answer questions, and send UI feedback.
- **Owner:** also inspect authorized changes and decide on architecture, model changes, budgets, and resumption.

In the first release, the main PC owns execution and state; the browser receives current snapshots. Local device pairing requires confirmation, expires, and can be revoked. A disconnected browser marks data as stale; reconnecting never launches a duplicate task. Credentials, full repositories, and raw logs are not sent. Approval of a specific merge request stays on the main workstation.

**Next direction:** a standalone Agent Relay service capable of continuing authorized work independently of an open IDE; a dedicated server is a longer-term deployment option for the control core.

</details>


<details>
<summary><strong>Modular product architecture</strong></summary>

- **Core:** independent Kotlin domain logic for tasks, roles, state transitions, queues, policies, memory, and adapter interfaces.
- **Plugin:** integration with Android Studio, editor navigation, Gradle, Git, and GitLab.
- **Provider adapters:** session lifecycle, events, and capabilities of specific AI clients.
- **Storage:** local transactional records for task versions, events, evidence, and checkpoints.
- **UI:** visual dashboard, detachable window, and synchronized browser view.

This separation is intended to make new AI backends and IDEs possible without replacing the workflow and release policies.

</details>

## Capabilities

Explore the functional areas of Agent Relay. Expand any topic to see scenarios and technical details.



<details>
<summary><strong>01 · Dashboard and task management</strong></summary>

- Six-role team map: status, active task, model, budgets, context occupancy, and animated task handoffs.
- Queue, priorities, dependencies, task versions, progress, filters, blockers, and event history.
- A single decision inbox for clarifications, architectural questions, model changes, and approvals.
- Create tasks with acceptance criteria, allowed paths, source materials, and expected outputs. Import approved materials and ZIP packages within project permissions.
- Isolated practice simulations without consuming live model quotas. Demo outcomes are never accepted as real code evidence.

</details>


<details>
<summary><strong>02 · Context, memory, and recovery</strong></summary>

- Agent handoffs carry the goal, acceptance criteria, constraints, current snapshot, decisions, evidence, and next assignment.
- Context is bound to the project, task, version, role, and session; stale packets cannot replace the current one.
- Checkpoints, portable summaries, and preserved results after a crash, network loss, or quota exhaustion.
- Context compaction checks that criteria and evidence links survive; unavailable telemetry is shown as unknown.
- Recovery reconciles files, processes, and external operations before the user chooses resumption, a safe retry, or a profile change. Unrelated tasks should not be interrupted without cause.

</details>


<details>
<summary><strong>03 · Budgets, usage, and analytics</strong></summary>

- Distinguish cumulative role budget, context-window occupancy, and provider-level quota.
- Compaction frees context space but does not refund already consumed tokens.
- API cost is calculated only with known pricing and verified usage; subscription quotas are not converted into invented monetary values.
- Task reports capture models, duration, waiting, rework, usage, changed files, and check results.
- Compare profiles and workflows on equivalent tasks; export permitted data to CSV/JSON.

</details>


<details>
<summary><strong>04 · Project map and engineering knowledge</strong></summary>

- Automatic project profile: languages, UI, modules, DI, navigation, networking, persistence, build, tests, and CI.
- Map existing components, classes, functions, and relationships, with navigation to verified code locations.
- Compare versions, assess change impact, inspect diffs and authorized full files.
- Version-controlled team instructions, role definitions, skills, task and verification templates. Use tools and skills according to task scope and permissions.
- Manual export of selected engineering knowledge to Obsidian; a visual editor for future architecture is an expansion direction.

</details>


<details>
<summary><strong>05 · Visual review of Android interfaces</strong></summary>

- Screen review tab: reference, before, current candidate, and visual differences.
- Select a component or image area and send several targeted comments as one rework packet.
- Applicable state matrix: loading, empty, error, light/dark theme, display size, and text scaling.
- Repeat visual checks after revisions. Human UI acceptance is bound to the candidate version.
- Authorized review and feedback via a second PC; visual acceptance does not replace tests, review, or MR approval.

</details>


<details>
<summary><strong>06 · Git, testing, and CI/CD</strong></summary>

- Dedicated feature branch and worktree for implementation, one writer per working tree, and detection of human edits.
- Capture a quality baseline before changing code; compare the candidate under comparable conditions.
- Gradle, unit tests, Android Lint, APK build, and applicable UI checks. Record commands, environment, outcomes, reports, and the exact code version.
- Independent review after mandatory tests; blocking findings return the task for rework.
- GitLab: prepare MRs, verify CI, conflicts, branch protection, and the current candidate.
- After local owner approval, recheck conditions and perform a controlled merge. Any candidate change invalidates earlier clearance.

</details>


<details>
<summary><strong>07 · Autonomy, permissions, and security</strong></summary>

- **Read Only:** analysis, planning, or consultation without edits.
- **Assisted:** individually approve significant actions.
- **Supervised:** approve a plan, then allow bounded implementation, testing, and review. Default mode.
- **Autonomous:** independent routing and execution within defined limits; mandatory owner decisions remain.
- Project policy, not prompt text, determines access. Read permission does not imply permission to build or change code.
- Emergency stop for the entire project team, recording of unfinished operations, and no automatic restart without a user decision.
- Credentials remain in secure storage and are not included in handoffs or exports.

</details>

### Context handoff and recovery



```mermaid
flowchart TB
    A["Task & criteria"] --> B["Agent · current stage"]
    B --> C["Version, decisions, evidence"]
    C --> D["Handoff to next agent"]
    B -.->|"Failure / quota"| E["Checkpoint"]
    E --> F["Reconcile files & operations"]
    F --> G{"Owner decision"}
    G -->|"Resume / change profile"| B
    G -->|"Finish"| H["Report"]
    classDef mint fill:#163b35,stroke:#57dfbc,color:#ffffff
    classDef blue fill:#172d47,stroke:#85b4ff,color:#ffffff
    classDef purple fill:#302342,stroke:#c7a6ff,color:#ffffff
    classDef orange fill:#453021,stroke:#ffa66e,color:#ffffff
    classDef pink fill:#412338,stroke:#ff98c8,color:#ffffff
    classDef gold fill:#403421,stroke:#ffd27b,color:#ffffff
    class A,B,D mint
    class C,F blue
    class E purple
    class G,H gold
```

### From UI feedback to a verified screen



```mermaid
flowchart TB
    REF["Reference & UI states"] --> DEV["Implementation"]
    DEV --> CAP["Current candidate screenshot"]
    CAP --> REV{"Visual acceptance"}
    REV -->|"Changes requested"| NOTE["Annotations & feedback"] --> DEV
    REV -->|"Accepted"| QA["Tests & independent review"]
    QA --> MR["MR decision"]
    classDef mint fill:#163b35,stroke:#57dfbc,color:#ffffff
    classDef blue fill:#172d47,stroke:#85b4ff,color:#ffffff
    classDef purple fill:#302342,stroke:#c7a6ff,color:#ffffff
    classDef orange fill:#453021,stroke:#ffa66e,color:#ffffff
    classDef pink fill:#412338,stroke:#ff98c8,color:#ffffff
    classDef gold fill:#403421,stroke:#ffd27b,color:#ffffff
    class REF,CAP blue
    class DEV purple
    class REV,MR gold
    class NOTE pink
    class QA mint
```

### Release gates

A convincing model response is not a successful check. Merge eligibility must refer to the same candidate version that passed tests, independent review, CI, and visual acceptance where UI changes are involved.



```mermaid
flowchart TB
    A["Candidate version"] --> T{"Mandatory tests"}
    T -->|"Pass"| R{"Independent review"}
    T -->|"Failure"| F["Rework / new version"] --> A
    R -->|"Blocking finding"| F
    R -->|"Accepted"| Q{"CI & UI acceptance"}
    Q -->|"Passed / applicable"| H{"Manual MR approval"}
    Q -->|"Not ready"| F
    H -->|"Approved"| M["Recheck version & merge"]
    H -->|"Rejected"| F
    classDef mint fill:#163b35,stroke:#57dfbc,color:#ffffff
    classDef blue fill:#172d47,stroke:#85b4ff,color:#ffffff
    classDef purple fill:#302342,stroke:#c7a6ff,color:#ffffff
    classDef orange fill:#453021,stroke:#ffa66e,color:#ffffff
    classDef pink fill:#412338,stroke:#ff98c8,color:#ffffff
    classDef gold fill:#403421,stroke:#ffd27b,color:#ffffff
    class A,M mint
    class T,Q orange
    class R,F pink
    class H gold
```

## Roadmap

The incremental roadmap is designed to validate each capability on a real Android project before expanding the scope of automation.


| Phase | Planned deliverable |
| --- | --- |
| ✅ Prototype | Interactive simulation of the team and task handoffs. |
| v0.1–0.2 · Foundation | Android Studio plugin, dashboard, Codex; first analytical session. |
| v0.3–0.5 · Working MVP | Six roles, orchestration, isolated changes, QA, review, checkpoints, and basic visual acceptance. |
| v0.6–0.7 · Engineering knowledge | Project map, impact analysis, Obsidian, memory, compaction, analytics, and expanded UI review. |
| v0.8–0.9 · Delivery & control | GitLab MR/CI, controlled merge, second-PC browser dashboard. |
| v1.0 · First full release | Autonomy modes, setup wizard, security, migrations, validation, and documentation. |


<details>
<summary><strong>Beyond v1.0: expansion directions</strong></summary>

- Claude Code, Gemini, GigaChat, DeepSeek, alternative APIs, and local or hosted AI models via adapters.
- A standalone local service, followed by a possible dedicated-server deployment.
- macOS/Linux, other IDEs, and engineering specializations including backend development.
- Jira, YouTrack, GitLab Issues, Figma integrations; evaluation of GitHub and other collaboration tools.
- Team and workflow builder; specialized security, performance, DevOps, and documentation roles.
- Visual architecture editor, risk forecasting and model comparison, organizational policies, budgets, and audit.

</details>

## The expected value

| Today | With Agent Relay |
| --- | --- |
| Manual context forwarding | Structured handoffs and decision history |
| Identical settings across disconnected chats | Independent profiles, permissions, and tools for each role |
| Re-explaining a task after interruption | Checkpoints and controlled resumption |
| Checks and review scattered across windows | One version-bound evidence workflow |
| Limited visibility into agent activity | Team map, queue, progress, and decisions in one dashboard |

**Agent Relay aims to shorten feedback loops, reduce coordination overhead, and make AI-assisted engineering more predictable.** Humans define engineering goals and make critical decisions; the system helps organize execution. Effectiveness will be evaluated on comparable tasks by developer time, manual operations, code quality, and resource usage. Unverified performance targets are not presented as achieved results.

---
<p><sub>Agent Relay is in active development. The GIF shows an interactive prototype with simulated execution, quotas, and usage. Architecture, features, and roadmap describe the intended product; live integrations will be validated as they are implemented. The implementation is currently private.</sub></p>
