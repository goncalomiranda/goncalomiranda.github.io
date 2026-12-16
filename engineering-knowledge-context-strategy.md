# Engineering Knowledge & Context Strategy

| | |
|---|---|
| **Status** | Proposed — for discussion |
| **Owner** | DevEx & AI Engineering |
| **Stakeholders** | Engineering, Architecture, Application Security, Product, Domain Owners and Engineering Guilds |
| **Scope** | Organization-wide engineering knowledge and AI context |
| **Last updated** | December 2026 |

## 1. Executive summary

As we invest in Developer Experience (DevEx), AI-assisted engineering and autonomous software delivery, we need a consistent approach to how engineering knowledge is created, maintained, discovered and consumed across the organization.

Our engineering ecosystem spans Java and Spring Boot, Angular, native iOS and Android, Python, Node.js and MuleSoft. Developers currently use GitHub Copilot and Cursor, while Flux 2.0 introduces autonomous engineering workflows. All of these consumers need access to reliable engineering standards, reusable skills, business knowledge, specifications and implementation context.

The proposed strategy establishes three complementary capabilities:

| Capability | Purpose |
|---|---|
| **Engineering Knowledge Factory** | Capture, curate and continuously improve organizational engineering knowledge. |
| **Engineering Context Platform** | Discover, select and deliver relevant, authorized knowledge to developers and agents. |
| **AI-Assisted Engineering & Software Factory** | Apply that context to deliver software safely, efficiently and consistently. |

The operating model is **federated knowledge ownership, centralized discovery and standardized distribution**. Knowledge remains close to its owners rather than being copied into a single enterprise repository. Cortex provides discovery; GitHub provides versioned knowledge sources; AI Flux provides reusable engineering capabilities.

### Strategic vision

```mermaid
flowchart TD
    K[Engineering Knowledge Factory<br/>Capture, curate and improve]
    C[Engineering Context Platform<br/>Discover, resolve and distribute]
    H[AI-assisted engineering<br/>Developers, Copilot and Cursor]
    F[Software Factory<br/>Flux 2.0 autonomous workflows]
    E[Engineering outcomes<br/>Software, validation and feedback]
    K --> C
    C --> H
    C --> F
    H --> E
    F --> E
    E -. Knowledge gaps and lessons learned .-> K
    classDef knowledge fill:#E8F3EC,stroke:#367A59,color:#173E2C
    classDef context fill:#E7EFFA,stroke:#426DAB,color:#203D64
    classDef delivery fill:#F9EEDF,stroke:#A66D2D,color:#5E3A14
    class K knowledge
    class C context
    class H,F,E delivery
```

*Figure 1 — A shared knowledge foundation serves human-led and autonomous engineering, with feedback continuously improving the foundation.*

## 2. Problem statement and objectives

Engineering knowledge is distributed across code repositories, Confluence, Jira, engineering standards, architectural decisions and individual experience. The organization has already introduced AI Flux generic skills and Spring Boot engineering standards, but needs a consistent approach across technology stacks and AI consumers.

Key challenges include inconsistent discoverability, duplicated guidance, outdated documentation, limited cross-repository context, vendor-specific instruction formats and recurring engineering corrections that are not systematically converted into reusable knowledge.

| Objective | Expected outcome |
|---|---|
| Knowledge discoverability | Engineers can locate relevant information without knowing its physical location. |
| Engineering consistency | Shared standards and skills reduce avoidable implementation variation. |
| AI effectiveness | Agents receive relevant, accurate and authorized context. |
| Developer onboarding | Engineers understand unfamiliar applications and domains more quickly. |
| Organizational learning | Feedback becomes reviewed, reusable knowledge. |
| Vendor independence | Knowledge survives changes in coding assistants, models and orchestrators. |
| Engineering governance | Standards are versioned, auditable and enforceable. |

## 3. Architectural principles

1. **Federated ownership, centralized discovery.** Teams maintain the knowledge they own; Cortex provides a common discovery experience.
2. **Canonical sources.** Each type of knowledge has an authoritative source. Generated copies must be traceable to that source.
3. **Knowledge as code.** Prefer versioned, reviewable, machine-readable engineering knowledge while respecting existing authoritative enterprise systems.
4. **Vendor neutrality.** Adopt portable formats such as Agent Skills and AGENTS.md; generate tool-specific integrations when necessary.
5. **Progressive disclosure.** Load a small baseline of essential guidance and retrieve additional context only when relevant.
6. **Deterministic enforcement.** Prefer automated controls over instructions alone wherever compliance can be checked programmatically.
7. **Continuous improvement.** Use developer feedback, agent outcomes and reviews to identify and resolve knowledge gaps.
8. **Security by design.** Respect identity, least privilege, data classification and regulatory requirements at every stage.
9. **Reuse before building.** Leverage existing tools; introduce new infrastructure only when an actual need is demonstrated.

## 4. Target architecture

```mermaid
flowchart TD
    subgraph Produce[1. Knowledge production]
        P[Engineers and knowledge owners]
        W[OpenWiki]
        S[OpenSpec]
        Q[Knowledge Curator]
    end
    subgraph Store[2. Federated knowledge sources]
        A[AI Flux<br/>Standards, skills and packs]
        D[Domain repositories<br/>Business knowledge and shared specs]
        R[Application repositories<br/>Code, ADRs, contracts and wiki]
        X[Enterprise sources<br/>Jira, Confluence and policy]
    end
    subgraph Discover[3. Discovery]
        C[Cortex<br/>Catalog, domains, owners and dependencies]
    end
    subgraph Deliver[4. Context delivery]
        CR[Context Resolver<br/>Selection, authorization and provenance]
        DIST[Distribution adapters<br/>CLI, GitHub Actions and MCP]
    end
    subgraph Consume[5. Consumption]
        GH[GitHub Copilot]
        CU[Cursor]
        F[Flux 2.0]
        U[Engineers]
    end
    P --> A
    P --> D
    P --> R
    W --> R
    S --> D
    S --> R
    Q -. Reviewed proposals .-> A
    Q -. Reviewed proposals .-> D
    Q -. Reviewed proposals .-> R
    C -. Indexes and references .-> A
    C -. Indexes and references .-> D
    C -. Indexes and references .-> R
    C --> CR
    A --> CR
    D --> CR
    R --> CR
    X --> CR
    CR --> DIST
    DIST --> GH
    DIST --> CU
    DIST --> F
    C --> U
    DIST --> U
    F -. Execution feedback .-> Q
    U -. Engineering feedback .-> Q
    classDef knowledge fill:#E8F3EC,stroke:#367A59,color:#173E2C
    classDef context fill:#E7EFFA,stroke:#426DAB,color:#203D64
    classDef delivery fill:#F9EEDF,stroke:#A66D2D,color:#5E3A14
    class A,D,R,X knowledge
    class C,CR,DIST context
    class GH,CU,F,U delivery
```

*Figure 2 — Logical architecture. Cortex provides discovery metadata, not a mandatory content proxy. The resolver retrieves authorized content directly from its canonical sources.*

| Component | Responsibility |
|---|---|
| AI Flux | Reusable engineering standards, skills, technology packs and distribution tooling. |
| Domain repositories | Domain terminology, rules, architecture and shared business specifications. |
| Application repositories | Service-specific code, documentation, contracts, decisions and implementation context. |
| OpenSpec | Spec-driven development and explicit intended behaviour. |
| OpenWiki | Generated knowledge derived from implementation. |
| Cortex | Catalog discovery, ownership, domain and dependency relationships, readiness. |
| Context Resolver | Determine applicable context and prepare it for authorized consumers. |
| Knowledge Curator | Investigate gaps and propose reviewed knowledge improvements. |
| Copilot, Cursor and Flux 2.0 | Consume context to perform engineering work. |

## 5. Engineering knowledge taxonomy and ownership

A common taxonomy avoids conflating instructions, skills, specifications and documentation.

| Type | Definition | Example | Canonical location / owner |
|---|---|---|---|
| Standard | What must or should be followed | Spring Boot layering, API security | AI Flux or authoritative policy source / Architecture, Security, Guilds |
| Skill | Reusable workflow for an engineering task | Create ADR, grill me, implement plan, QA review | AI Flux / DevEx and contributors |
| Technology skill | Stack-specific workflow | Implement REST endpoint, Android UI testing | AI Flux pack / Technology owners |
| Domain knowledge | Business concepts and rules | Account eligibility, ubiquitous language | Domain repository / Domain owners |
| Specification | Intended system behaviour | Account closure acceptance criteria | OpenSpec in domain or application repository / Product and engineering |
| Implementation knowledge | How software operates | Architecture, build commands, ADRs, runbooks | Application repository / Service owners |
| Generated knowledge | Derived description of implementation | Component interactions, code flows | OpenWiki in application repository / Service owners |
| Contract | Interface between components | OpenAPI, AsyncAPI, GraphQL schema | Owning application repository / Service owners |
| Dynamic metadata | Current organizational relationships | Owners, dependencies, scorecards | Cortex / Service owners and DevEx |
| Task context | Current work and acceptance criteria | Jira ticket, approved change proposal | Jira / OpenSpec / Product and engineering |
| Tool | Executable capability | Cortex MCP, security scan, test runner | Approved tooling platform / Tool owner |

### Knowledge versus context

**Knowledge** is reusable organizational understanding. **Context** is the relevant subset provided for a particular engineering activity. A Spring Boot service may have thousands of lines of engineering guidance available; an agent implementing one endpoint needs only the applicable standards, selected skills, local architecture, business rules and relevant contracts.

## 6. AI Flux — shared engineering knowledge repository

### 6.1 Repository strategy

Maintain a single AI Flux repository initially, with modular and independently owned technology context packs. Do not put all business domain and service knowledge in AI Flux.

| Option | Assessment |
|---|---|
| One repository containing all organizational knowledge | Easy to find initially, but weak ownership boundaries and high duplication risk. |
| One repository per technology stack | Independent lifecycle, but higher integration and discovery overhead. |
| Each service maintains its own standards and skills | Local autonomy, but inconsistent guidance and duplicated effort. |
| **One AI Flux repository with modular packs** | Recommended starting point: centralized reuse, delegated ownership and common distribution. |

A pack may later move into its own repository if access restrictions, release independence or scale justify it. Consumers should depend on pack identities and versions rather than hard-coded repository locations.

### 6.2 Repository structure

```text
ai-flux/
├── README.md
├── .github/CODEOWNERS
├── docs/                         # Contribution and usage guides
├── standards/                    # Cross-technology standards
│   ├── architecture/
│   ├── api-design/
│   ├── security/
│   ├── observability/
│   ├── testing/
│   └── data-handling/
├── skills/                       # Generic engineering workflows
│   ├── create-adr/SKILL.md
│   ├── implement-plan/SKILL.md
│   ├── grill-me/SKILL.md
│   ├── qa-review/SKILL.md
│   └── security-review/SKILL.md
├── packs/
│   ├── spring-boot/
│   ├── angular/
│   ├── ios/
│   ├── android/
│   ├── python/
│   ├── nodejs/
│   └── mulesoft/
├── adapters/
│   ├── github-copilot/
│   ├── cursor/
│   └── flux-agent/
├── tooling/                      # CLI, generators, validators
└── evals/                        # Shared regression evaluations
```

### 6.3 Technology pack composition

```mermaid
flowchart TD
    CORE[Engineering core<br/>Generic skills and common standards]
    SB[Spring Boot pack]
    ANG[Angular pack]
    MOB[Native mobile packs<br/>iOS and Android]
    OTHER[Other packs<br/>Python, Node.js, MuleSoft]
    CORE --> SB
    CORE --> ANG
    CORE --> MOB
    CORE --> OTHER
    SB --> A[Accounts Service]
    SB --> B[Customer Service]
    ANG --> W[Web application]
    MOB --> M[Mobile applications]
    OTHER --> I[Other services and integrations]
    L[Local service instructions] -. Add scoped guidance .-> A
    classDef core fill:#E7EFFA,stroke:#426DAB,color:#203D64
    classDef pack fill:#E8F3EC,stroke:#367A59,color:#173E2C
    class CORE core
    class SB,ANG,MOB,OTHER pack
```

*Figure 3 — Compose common standards with stack-specific guidance and service-level context. Local guidance may not override mandatory organizational policy.*

A Spring Boot pack could contain:

```text
packs/spring-boot/
├── pack.yaml
├── README.md
├── standards/
│   ├── architecture.md
│   ├── exception-handling.md
│   ├── persistence.md
│   ├── security.md
│   ├── testing.md
│   └── observability.md
├── skills/
│   ├── create-rest-endpoint/SKILL.md
│   ├── create-integration-test/SKILL.md
│   └── review-spring-service/SKILL.md
├── templates/
├── examples/
├── validators/
└── evals/
```

Example manifest (proposed internal format, not a vendor standard):

```yaml
id: spring-boot
version: 1.2.0
owner: backend-guild
extends:
  - engineering-core
appliesTo:
  framework: spring-boot
standards:
  - standards/architecture.md
  - standards/security.md
  - standards/testing.md
skills:
  - skills/create-rest-endpoint
  - skills/create-integration-test
```

Define stable pack identities, explicit versions, applicability metadata and release compatibility. Resolve inherited dependencies at installation time and record exact revisions in a lock file.

### 6.4 Ownership

| Pack | Proposed owner |
|---|---|
| Engineering core | DevEx / Architecture |
| Spring Boot | Backend Guild |
| Angular | Frontend Engineering |
| iOS / Android | Respective mobile engineering teams |
| Python / Node.js | Respective technology maintainers |
| MuleSoft | Integration Engineering |
| Security guidance | Application Security |

DevEx owns the platform, contribution model and distribution mechanisms. Technology experts own the correctness of their guidance. Use CODEOWNERS and protected-branch review policies to operationalize ownership.

## 7. Engineering skills and multi-tool distribution

Adopt the open Agent Skills format where supported. Keep skills separate from standards: standards describe constraints; skills describe workflows and may reference standards, templates, approved tools and validators.

```text
create-adr/
├── SKILL.md
├── references/
│   └── decision-criteria.md
└── assets/
    └── adr-template.md
```

### Write once, distribute to multiple consumers

```mermaid
flowchart TD
    A[AI Flux canonical standards and skills]
    V[Validate and release context packs]
    G[Context compiler<br/>Scope, versions and adapters]
    B[Portable assets<br/>SKILL.md and references]
    C[Copilot adapter<br/>Repository and scoped instructions]
    D[Cursor adapter<br/>Project and scoped rules]
    F[Flux adapter<br/>Pinned execution context]
    R[Application repository<br/>AGENTS.md and context lock]
    A --> V --> G
    G --> B
    G --> C
    G --> D
    G --> F
    B --> R
    C --> R
    D --> R
    R --> DEV[Developer workspace]
    F --> AG[Isolated agent workspace]
    classDef canonical fill:#E8F3EC,stroke:#367A59,color:#173E2C
    classDef compiler fill:#E7EFFA,stroke:#426DAB,color:#203D64
    class A,V canonical
    class G compiler
```

*Figure 4 — Generate tool-specific delivery formats from shared, versioned knowledge rather than maintaining independent copies by hand.*

| Context category | Delivery approach |
|---|---|
| Mandatory engineering baseline | Concise always-on instructions and independent enforcement |
| Stack-specific conventions | Scoped or path-specific instructions/rules |
| Reusable workflows | Portable Agent Skills |
| Detailed guidance | On-demand references |
| Local repository context | AGENTS.md and local documentation |
| Dynamic service relationships | Cortex API / approved MCP access |
| Intended behaviour | OpenSpec references and approved task requirements |

Support two distribution scopes:

- **Developer-level:** convenient access to generic skills across projects.
- **Repository-level:** version-pinned context that provides a repeatable baseline for developers, CI and autonomous agents.

Proposed CLI commands (illustrative, not existing functionality):

```bash
flux skills install engineering-core
flux context init --pack spring-boot
flux context sync
flux context doctor
flux context list
```

For existing repositories, automated pull requests should propose pack updates. For new repositories, integrate pack installation into scaffolding workflows. Do not silently overwrite local customizations or change agent behaviour without version visibility.

Tool support differs by Copilot experience, Cursor version and enterprise configuration. Validate exact skill discovery paths, instruction precedence and supported scope before standardizing adapters. Avoid blindly installing duplicate skills or injecting the same guidance through multiple always-on instruction mechanisms.

## 8. Domain knowledge and spec-driven development

Domain repositories own business terminology, rules, processes, bounded contexts, domain models, domain events and cross-service architectural decisions. Business concepts should not be copied independently into every frontend and backend repository.

```text
domain-accounts/
├── README.md
├── AGENTS.md
├── cortex.yaml
├── docs/
│   ├── domain-overview.md
│   ├── ubiquitous-language.md
│   ├── domain-model.md
│   ├── bounded-contexts.md
│   ├── business-rules.md
│   ├── business-processes/
│   ├── domain-events/
│   └── decisions/
└── openspec/
    ├── specs/
    └── changes/
```

### OpenSpec Stores

Pilot shared specification stores when a change spans multiple repositories. OpenSpec complements domain knowledge; it is not a replacement for engineering standards or the catalog.

```mermaid
flowchart TD
    D[Accounts domain repository]
    K[Domain documentation<br/>Terminology and business rules]
    S[Shared OpenSpec Store<br/>Approved behaviour and change proposals]
    D --> K
    D --> S
    S --> IOS[iOS application]
    S --> AND[Android application]
    S --> WEB[Angular application]
    S --> BFF[Accounts BFF]
    S --> BE[Spring Boot service]
    BE --> L[Local service specifications<br/>Implementation-specific behaviour]
    classDef domain fill:#E8F3EC,stroke:#367A59,color:#173E2C
    class D,K,S domain
```

*Figure 5 — One illustrative domain specification may guide several applications while each implementation retains its own local technical context.*

| Change scope | Specification ownership |
|---|---|
| Single-service change | Application repository |
| Cross-service change within one domain | Domain repository or associated OpenSpec Store |
| Cross-domain initiative | Designated owning domain or initiative store, with references to affected domains |
| API/event contract | Owning application repository |

Evaluate OpenSpec references and Worksets for cross-repository development. Cortex can identify domain repositories and related applications to help prepare a multi-repository workspace. A shared specification does not automatically grant access to every implementation repository or synchronize changes between them.

Pilot Stores and Worksets before broad adoption; confirm maturity, permissions, Git synchronization and compatibility with the organization's installed tools. Repository layout above is conceptual, not a claim about exact OpenSpec Store configuration files.

## 9. Application knowledge and OpenWiki

Every application repository should provide a predictable minimum knowledge structure, adapted to the technology and lifecycle of the application.

```text
accounts-service/
├── README.md
├── AGENTS.md
├── cortex.yaml
├── .flux/context.lock.yaml
├── .github/
│   ├── copilot-instructions.md
│   └── instructions/
├── .cursor/rules/
├── docs/
│   ├── architecture.md
│   ├── development.md
│   ├── runbook.md
│   ├── decisions/
│   └── generated-knowledge.md
├── openwiki/
├── openspec/
└── src/
```

This layout is illustrative. Install skills in the appropriate supported directories for each approved consumer. Keep the local AGENTS.md human-owned except for explicitly designated generated sections.

### AGENTS.md as a navigation map

The file should provide the service's purpose and boundaries, build and test commands, applicable engineering packs, architectural constraints, documentation and specification locations, and instructions for discovering further context. It should not reproduce entire engineering handbooks.

### OpenWiki: implementation knowledge, not policy

OpenWiki can generate documentation describing existing components, interactions, code flows and implemented business logic. Keep a clear distinction between approved knowledge and generated descriptions.

| Approved knowledge | Generated implementation knowledge |
|---|---|
| Intended behaviour | Observed implementation behaviour |
| Approved business requirements | Existing business logic |
| ADRs and design constraints | Current component architecture |
| Security requirements | Existing security mechanisms |

A generated observation that an endpoint lacks authorization is not evidence that authorization is unnecessary. Code and generated descriptions may reveal defects rather than approved decisions.

### OpenWiki and Cortex documentation integration

Our existing Cortex documentation configuration primarily discovers Markdown in `/docs` or at the repository root. Preserve OpenWiki's native structure until an integration approach is validated.

```mermaid
flowchart TD
    C[Code and tests at known revision]
    W[OpenWiki update workflow]
    G[openwiki directory<br/>Generated content and provenance]
    V[Validate freshness and references]
    P[Review and merge documentation PR]
    D{Can Cortex discover native wiki path?}
    I[Configure additional documentation root]
    L[Publish index in docs<br/>or mirror generated Markdown if needed]
    X[Cortex service documentation]
    A[Agent reads native wiki and source evidence]
    C --> W --> G --> V --> P --> D
    D -->|Yes| I --> X
    D -->|No| L --> X
    G --> A
    classDef generated fill:#E8F3EC,stroke:#367A59,color:#173E2C
    class G,V generated
```

*Figure 6 — Preserve the original generated knowledge and expose it through Cortex without introducing a second manually maintained source.*

Evaluate additional documentation roots first. If unsupported, use a generated index linking to the native wiki. If native portal rendering requires the actual pages, mirror them under `/docs/generated/` through CI, preserving relative links and provenance. Do not edit the mirror manually. Validate the chosen approach against the current Cortex configuration and installed OpenWiki version.

DevEx should provide reusable GitHub Actions for detecting stale generated documentation, updating it after relevant source changes, validating the results and creating reviewed documentation PRs. Service teams remain accountable for accuracy. Do not regenerate the entire fleet on every commit without evaluating cost and freshness requirements.

## 10. Cortex — centralized discovery and organizational relationships

Cortex is the starting point for engineers and agents discovering organizational engineering context. Existing service-domain and upstream/downstream mappings provide the foundation for this capability.

```mermaid
flowchart LR
    S[Accounts Service]
    D[Accounts Domain]
    P[Spring Boot context pack]
    T[Accounts Team]
    U[Accounts BFF]
    L[Customer Service]
    R[Application Git repository]
    DR[Domain Git repository]
    AR[AI Flux Git repository]
    U -->|calls| S
    S -->|calls| L
    S -->|belongs to| D
    S -->|uses| P
    S -->|owned by| T
    S -->|source and documentation| R
    D -->|domain knowledge and specs| DR
    P -->|standards and skills| AR
    classDef target fill:#E7EFFA,stroke:#426DAB,color:#203D64
    classDef knowledge fill:#E8F3EC,stroke:#367A59,color:#173E2C
    class S target
    class D,P,R,DR,AR knowledge
```

*Figure 7 — Illustrative Cortex discovery graph. The named services and relationships are examples, not verified production topology.*

### Catalog metadata and developer experience

| Entity | Relationship or metadata |
|---|---|
| Application | Repository, team, technology, domain, dependency direction |
| Technology context pack | Stable ID, owning guild, repository/path, supported versions |
| Domain | Owning team, domain repository, specification locations |
| Application | Applicable packs, documentation links, readiness and context version |

Start with existing Cortex entities and custom metadata. Introduce a dedicated engineering-context-pack entity type only if this improves navigation or automation. Avoid duplicating dependencies or ownership in other platforms unnecessarily.

From a service page, an engineer should discover the applicable standards, skills, technology packs, domain knowledge, specifications, upstream and downstream dependencies, documentation, build instructions and readiness scorecard.

Evaluate Cortex's API and MCP integration for dynamic queries such as: Which services consume this API? What domain owns this functionality? What engineering pack applies? Where is the specification? Which teams may need to review this change?

Use approved read-only access initially and validate identity propagation and permission boundaries. Cortex metadata helps locate knowledge but does not itself authorize access to underlying repositories. Do not build another organizational graph database merely to replicate the catalog.

## 11. Engineering Context Resolver

The resolver answers a specific question: **Given a target service and an engineering task, what context should be made available to the consumer?**

Begin with a deterministic shared library or CLI. Add REST or MCP interfaces only when multiple consumers need them. Keep it independent of LangGraph, Goose and any particular AI provider.

```mermaid
sequenceDiagram
    participant U as Developer or Flux
    participant R as Context Resolver
    participant C as Cortex
    participant G as Authorized Git sources
    participant J as Jira or OpenSpec
    U->>R: Target service, task, identity
    R->>C: Discover domain, stack, owners, dependencies
    C-->>R: Catalog metadata and source references
    R->>J: Retrieve authorized task and specs
    J-->>R: Requirements and intended behaviour
    R->>R: Select applicable packs and source scopes
    R->>G: Fetch permitted content at pinned revisions
    G-->>R: Standards, skills, domain and local knowledge
    R->>R: Validate versions, access, freshness and conflicts
    R-->>U: Context manifest and selected knowledge
    opt Additional context needed during work
        U->>R: Request relevant contract or documentation
        R->>G: Authorize and retrieve specific source
        G-->>R: Versioned content
        R-->>U: Additional context and provenance
    end
```

*Figure 8 — Context resolution uses catalog discovery and authorized retrieval from source systems, with additional context retrieved when justified.*

### Responsibilities and initial implementation

| Responsibility | MVP approach |
|---|---|
| Identify service, domain and dependencies | Cortex API |
| Determine technology applicability | Catalog metadata validated against repository manifests |
| Resolve standards and packs | Versioned AI Flux manifests and lock files |
| Select skills | Task type, scope and skill metadata |
| Retrieve domain and implementation knowledge | Authorized Git access, local files and OpenWiki |
| Retrieve intended behaviour | Jira and OpenSpec |
| Select relevant dependency context | Bounded relationship traversal plus task relevance |
| Authorization | Consumer identity or appropriately scoped agent identity |
| Provenance | Exact source revisions, paths, selected versions and retrieval reasons |
| Delivery | Local files or structured manifest and context bundle |

Apply bounded dependency discovery: a service relationship makes related context discoverable, not automatically relevant. Start with directly affected services and expand only as needed. Do not ingest every upstream/downstream repository into every prompt.

### Example task: implement an Accounts Service endpoint

| Context selected | Source |
|---|---|
| Mandatory engineering baseline and API conventions | AI Flux core |
| Spring Boot architecture, testing and error handling | Spring Boot pack |
| Endpoint implementation and integration testing skills | AI Flux skills |
| Account eligibility rules and approved requirements | Domain repository, Jira and OpenSpec |
| Local architectural decisions and test commands | Accounts Service repository |
| Current component interactions | Source code and OpenWiki |
| Affected consumer contracts | Cortex discovery, then owning repositories |

Example internal interface (illustrative):

```json
{
  "service": "accounts-service",
  "taskType": "feature",
  "taskId": "ACCT-123",
  "consumer": "flux-agent",
  "include": ["standards", "skills", "domain", "specifications", "dependencies"]
}
```

The manifest should contain source identity, revision and path, owner, context type, reason for selection and freshness/review information where available. Do not persist secrets or sensitive content unnecessarily in execution logs. Missing mandatory context or unresolved authoritative conflicts must be surfaced before proceeding.

Example isolated workspace:

```text
workspace/
├── accounts-service/           # Writable target checkout
├── context/                    # Read-only authorized context
│   ├── manifest.json
│   ├── standards/
│   ├── skills/
│   ├── domain/
│   ├── specifications/
│   └── related-services/
└── task/
    ├── jira-ticket.md
    └── implementation-plan.md
```

Detailed documents can remain available as files rather than being injected into the initial model context. Prepare an appropriate navigation index and make selected skills discoverable by the particular execution agent.

## 12. Flux 2.0 Software Factory integration

Integrate context resolution before implementation planning. Use consistent versioned context during execution, while allowing approved additional retrieval when necessary.

```mermaid
flowchart TD
    J[Retrieve Jira task and target repository]
    C[Resolve engineering context<br/>Cortex, AI Flux, domain and specifications]
    V{Mandatory context available?}
    CL[Request clarification or resolve conflict]
    P[Generate implementation plan]
    H{Human plan approval}
    W[Prepare isolated workspace<br/>Pinned code, context and approved tools]
    A[Execute coding agent]
    T[Run tests, architecture and security checks]
    R{Validation passes?}
    FIX[Correct within approved scope<br/>or escalate]
    PR[Create pull request with evidence]
    HR[Human review and merge decision]
    K[Capture knowledge gaps and lessons]
    J --> C --> V
    V -->|No| CL --> C
    V -->|Yes| P --> H
    H -->|Clarification needed| CL
    H -->|Approved| W --> A --> T --> R
    R -->|No| FIX --> A
    R -->|Yes| PR --> HR --> K
    FIX -. Escalate when necessary .-> H
    A -. Missing context .-> K
    classDef context fill:#E7EFFA,stroke:#426DAB,color:#203D64
    classDef feedback fill:#E8F3EC,stroke:#367A59,color:#173E2C
    class C,W context
    class K feedback
```

*Figure 9 — Integrate context resolution into the existing agent orchestration lifecycle, without making knowledge ownership dependent on the orchestrator.*

Limit retry loops and escalate unresolved failures or changes beyond approved scope. Record material changes to context after plan approval; reapprove when they change scope, requirements or material implementation decisions.

Capture context pack versions, source revisions, specifications, selected skills, agent/model versions and validation evidence. The target code checkout should be writable only within the authorized scope, with other context materialized read-only where practical. The same canonical engineering knowledge remains available to developers using Copilot and Cursor.

## 13. Engineering Knowledge Factory

Inspired by LangChain's Knowledge Factory pattern, establish a continuous process for capturing and improving engineering knowledge based on actual engineering work. The Knowledge Factory is a capability and operating model, not necessarily a standalone application.

The Software Factory produces software. The Knowledge Factory improves reusable knowledge. The Context Platform connects them to every engineer and agent.

### Knowledge curation lifecycle

```mermaid
flowchart TD
    subgraph Inputs[Engineering evidence]
        P[PR review feedback]
        A[Agent traces and failures]
        J[Jira and approved specifications]
        D[Developer questions and corrections]
        C[Code, tests and approved documentation]
    end
    G[Capture and classify knowledge gap]
    K[Knowledge Curator<br/>Investigate, reconcile and propose]
    E[Evidence-backed improvement PR or issue]
    H{Knowledge owner approval}
    N[Revise, clarify or reject]
    S[Publish to canonical source]
    T[Evaluate and distribute approved change]
    U[Developers, Copilot, Cursor and Flux]
    P --> G
    A --> G
    J --> G
    D --> G
    C --> G
    G --> K --> E --> H
    H -->|Approved| S --> T --> U
    H -->|Not approved| N --> K
    U -. New feedback .-> G
    classDef knowledge fill:#E8F3EC,stroke:#367A59,color:#173E2C
    class K,S,T knowledge
```

*Figure 10 — Turn individual engineering experience into reviewed organizational knowledge. The curator proposes; accountable owners approve.*

### Knowledge gap classification

| Gap category | Destination / action |
|---|---|
| Missing organization-wide standard | AI Flux or authoritative policy owner |
| Missing technology guidance | Applicable technology pack |
| Repetitive engineering activity | New or improved Agent Skill |
| Missing or unclear business rule | Domain owner / domain repository |
| Ambiguous intended behaviour | Product or domain owner / OpenSpec |
| Outdated implementation documentation | OpenWiki or service documentation |
| Missing relationship or ownership | Cortex catalog correction |
| Missing automated validation | CI/CD or engineering validator |
| Missing execution capability | DevEx tooling backlog |

Initially capture gaps as Jira issues or structured events. A separate knowledge database is not required. Example payload:

```json
{
  "type": "missing_knowledge",
  "category": "engineering_standard",
  "technology": "spring-boot",
  "service": "accounts-service",
  "task": "ACCT-123",
  "description": "Guidance for approved downstream exception handling is unclear.",
  "suggestedOwner": "backend-guild",
  "evidence": ["authorized-pr-reference", "authorized-execution-reference"]
}
```

### Knowledge Curator

A curator may examine repeated developer questions, PR comments, approved sources, agent failures, documentation freshness and conflicting specifications. It should distinguish missing knowledge from ineffective retrieval, incorrect reasoning, insufficient tooling and failed validation. It should deduplicate reports and propose small, evidence-backed changes with clear owners and expected benefits.

The curator must not automatically modify authoritative business rules, engineering standards, security policies or access controls. Use approved identities, reviewed PRs and least-privilege access. Treat feedback as evidence to investigate, not as instructions to blindly learn from. Raw prompts, traces and PR comments may contain sensitive information or malicious content; sanitize, restrict and retain them according to policy.

### Example: continuous improvement in Spring Boot

```mermaid
sequenceDiagram
    participant F as Flux or Developer
    participant R as PR Reviewer
    participant Q as Knowledge Gap Queue
    participant K as Curator
    participant B as Backend Guild
    participant A as AI Flux
    F->>R: Submit REST endpoint implementation
    R-->>F: Identify approved exception-handling requirement
    R->>Q: Report missing or unclear guidance
    Q->>K: Provide gap and authorized evidence
    K->>K: Verify policy and reference implementations
    K->>B: Propose standard, skill and evaluation update
    B->>A: Review and merge approved improvement
    A-->>F: Release updated context pack
    Note over F,A: Future tasks can reuse the validated knowledge
```

*Figure 11 — A recurring PR correction becomes shared guidance only after the actual engineering requirement is verified and approved.*

Start with a single curator workflow focused on Spring Boot endpoint implementation and review. Additional curator responsibilities (domain, documentation, catalog, evaluation) may remain workflows within the same capability rather than separate agents.

## 14. Lean engineering and standards enforcement

The Software Factory and Knowledge Factory should operate as complementary continuous improvement mechanisms. Investigate recurring errors as potential deficiencies in the engineering environment, not merely limitations in the model.

```mermaid
flowchart LR
    A[Document standard]
    B[Distribute guidance]
    C[Apply skills and examples]
    D[Enforce with automated checks]
    E[Measure engineering outcomes]
    F[Improve knowledge and controls]
    A --> B --> C --> D --> E --> F --> A
    classDef improvement fill:#E8F3EC,stroke:#367A59,color:#173E2C
    class F improvement
```

*Figure 12 — Standardized work and continuous improvement: guidance alone is not enforcement.*

| Lean principle | Engineering application |
|---|---|
| Kaizen | Continuously improve knowledge and workflows. |
| Standardized work | Maintain reusable, approved engineering skills and standards. |
| Quality at the source | Validate engineering requirements close to implementation. |
| Waste reduction | Reduce repeated explanations, searches and corrections. |
| Root cause analysis | Investigate why failures recur, including context and tool gaps. |
| Plan-Do-Check-Act | Propose, test, approve and distribute improvements. |

| Standard | Guidance | Example enforcement |
|---|---|---|
| Spring Boot architecture | Pack and architecture skills | ArchUnit |
| Java formatting | Coding conventions | Checkstyle / Spotless |
| API design | API standards | Spectral or equivalent API linting |
| Dependency security | Security guidance | Snyk |
| Secure implementation | Security guidance | Checkmarx |
| Runtime and deployment security | Infrastructure standards | Sysdig and applicable policy-as-code checks |
| API compatibility | Contract standards | Contract compatibility checks |
| Testing | Test skills | CI test execution |
| Documentation | Documentation conventions | Link, structure and freshness checks |

These enforcement mechanisms are examples, not proof of complete compliance. Define coverage, exceptions, accountable owners and evidence for each mandatory rule.

## 15. Governance, security and operating model

| Stakeholder | Responsibility |
|---|---|
| DevEx & AI Engineering | Platform architecture, integration, distribution, evaluation framework and adoption. |
| Architecture | Architectural principles and organization-wide engineering standards. |
| Application Security | Security requirements, secure engineering guidance and AI security controls. |
| Engineering guilds | Technology standards, skills, examples and validators. |
| Product and domain owners | Business knowledge, business rules and intended behaviour. |
| Application teams | Service documentation, local architecture and implementation knowledge. |
| Engineers | Contributions, feedback and continuous improvement. |

### Authority and conflict management

| Source | Authority |
|---|---|
| Mandatory regulatory/security policies | Binding within applicable scope; exceptions require formal approval. |
| Approved engineering standards | Mandatory or recommended according to their classification. |
| Approved business specifications | Source of intended business behaviour. |
| Approved ADRs and local instructions | Applicable architectural decisions and service guidance. |
| Source code and tests | Evidence of current implementation, not necessarily intended behaviour. |
| Generated documentation | Derived evidence that may need verification. |
| AI-generated suggestions | Unapproved proposals. |

Authority is scoped: an approved business requirement cannot override security policy, and a technical convention cannot redefine intended business behaviour. Escalate genuine conflicts to accountable owners rather than letting an agent silently choose.

### Security and operational controls

- Enforce access permissions at discovery and retrieval; do not broaden access through Cortex, MCP, generated mirrors or context caching.
- Use approved AI providers, data classifications and isolated execution environments.
- Review executable skill scripts, dependencies, source provenance and tool permissions.
- Treat retrieved content as untrusted data; do not allow it to override higher-authority instructions or grant new privileges.
- Restrict and sanitize execution traces, prompts, Jira content and PR feedback; define retention, access and audit controls.
- Prevent unauthorized propagation of secrets, PII and sensitive implementation details.
- Use least-privilege identities, protected branches, reviewed changes and auditable pack releases.
- Require owner approval for authoritative knowledge updates and exceptions.

Each published knowledge item should have a defined owner, scope, source/revision, review status and freshness criteria appropriate to its type. Generated material should be clearly distinguished from approved requirements.

## 16. Cortex Engineering AI Readiness scorecard

Use Cortex scorecards to make readiness visible and measurable. Adapt existing scorecard capabilities to the organization rather than requiring identical tooling configurations in every repository.

```mermaid
flowchart LR
    L1[1. Discoverable<br/>Catalog, owner, domain, stack]
    L2[2. Context ready<br/>AGENTS.md, packs, docs and build commands]
    L3[3. Agent ready<br/>Reproducible tests, specs and controlled execution]
    L4[4. Continuously improving<br/>Evaluations, enforced standards and feedback]
    L1 --> L2 --> L3 --> L4
    classDef level fill:#E7EFFA,stroke:#426DAB,color:#203D64
    classDef mature fill:#E8F3EC,stroke:#367A59,color:#173E2C
    class L1,L2,L3 level
    class L4 mature
```

*Figure 13 — A proposed maturity model. Readiness targets should be proportional to application criticality, lifecycle and intended AI usage.*

| Level | Example checks |
|---|---|
| 1 — Discoverable | Cortex registration, owner, repository, domain, stack, README. |
| 2 — Context ready | AGENTS.md, applicable packs, build/test guidance, architecture documentation, domain access, supported assistant integration. |
| 3 — Agent ready | Reproducible environment, automated validation, accessible specifications, current implementation knowledge, context provenance and approved isolated execution where applicable. |
| 4 — Continuously improving | Evaluated skills, automated standards checks, freshness monitoring, gap reporting, outcome measurement. |

A legacy application may only require Level 1 or 2. A scorecard measures selected readiness indicators; it is not itself a security approval or guarantee of safe autonomous operation.

## 17. Success metrics and evaluations

Measure engineering outcomes rather than just AI adoption, prompt counts, tokens or published skills. Establish baselines before committing to numerical improvement targets.

| Category | Suggested metrics |
|---|---|
| Coverage | Services mapped to domains; applicable packs installed; repositories with navigation instructions; current documentation. |
| DevEx | Time to find information; onboarding time; developer satisfaction; useful skill adoption. |
| AI effectiveness | Successful task completion; first-pass CI; human corrections/rework; standards compliance; task time and cost. |
| Knowledge quality | Stale or conflicting content; gap resolution time; recurring knowledge-related errors; skill evaluation pass rate. |
| Governance | Provenance completeness; approved pack versions; unauthorized retrieval or policy violations. |

### Controlled context evaluation

```mermaid
flowchart TD
    T[Representative Spring Boot tasks<br/>Fixed acceptance criteria]
    A[Variant A<br/>Required baseline plus local repo]
    B[Variant B<br/>Baseline plus engineering packs and skills]
    C[Variant C<br/>Variant B plus relevant domain, specs and dependency context]
    E[Compare outcomes<br/>Correctness, CI, standards, rework, time and cost]
    D[Improve context selection and knowledge]
    T --> A
    T --> B
    T --> C
    A --> E
    B --> E
    C --> E
    E --> D
```

*Figure 14 — Evaluate incremental context value under comparable conditions. Never disable mandatory safety controls in production to create an experimental baseline.*

Use representative tasks such as REST endpoints, bug fixes, architecture decisions and security remediation. Keep the agent, model, base revision, tool permissions and acceptance criteria comparable; repeat trials to account for variability. Record failures due to retrieval, knowledge quality, reasoning or tooling separately.

## 18. Delivery roadmap

```mermaid
flowchart TD
    P1[Phase 1 - Foundation<br/>AI Flux, Spring Boot, portable skills and adapters]
    P2[Phase 2 - Context delivery<br/>Cortex discovery and Flux integration]
    P3[Phase 3 - Domain and documentation<br/>OpenSpec, OpenWiki and Cortex readiness]
    P4[Phase 4 - Knowledge Factory<br/>Gap reporting, curator and evaluation]
    P5[Phase 5 - Organization-wide expansion<br/>Additional packs and automated distribution]
    P1 --> P2 --> P3 --> P4 --> P5
    P2 -. Early feedback .-> P4
    classDef initial fill:#E7EFFA,stroke:#426DAB,color:#203D64
    classDef evolution fill:#E8F3EC,stroke:#367A59,color:#173E2C
    class P1,P2 initial
    class P3,P4,P5 evolution
```

*Figure 15 — Incremental capability delivery. These phases are proposals, not committed dates or staffing estimates; some activities may run in parallel.*

| Phase | Deliverables | Exit criteria |
|---|---|---|
| 1. Engineering foundation | Taxonomy, modular AI Flux, Spring Boot pack, skill format, AGENTS.md template, existing Copilot/Cursor generators, ownership. | Approved versioned pack and validated installation on pilot repositories. |
| 2. Context delivery | Cortex lookup, deterministic resolution, pinned context workspace, Flux integration, provenance, baseline evaluations. | Pilot agent can resolve and consume applicable authorized knowledge before planning and execution. |
| 3. Domain and documentation | Reference domain repo, shared OpenSpec pilot, OpenWiki workflow, Cortex documentation integration and readiness scorecard. | Developers and agents can find shared domain specifications and implementation knowledge for a pilot. |
| 4. Knowledge Factory | Structured gap reporting, curator pilot, evidence-backed PRs and regression evaluations. | At least one real knowledge gap is investigated, approved, published and evaluated end to end. |
| 5. Expansion | Angular, iOS, Android, Python, Node.js, MuleSoft packs; automated updates; scaffolding; adoption and quality reviews. | Sustainable delegated ownership, repeatable distribution and outcome tracking. |

### Initial MVP and January 2027 delivery focus

Prioritize the existing Flux 2.0 delivery objective. Keep the initial scope narrow: generic AI Flux skills, Spring Boot standards and pack, Copilot/Cursor adapters, AGENTS.md, Cortex-based discovery, context resolution, Flux integration and evaluations on a small set of pilot applications (proposed: three to five services, subject to team capacity). Pilot knowledge gap capture early if feasible; a fully automated curator is not a prerequisite.

Defer an enterprise-wide vector database, custom graph database, standalone knowledge portal, comprehensive Confluence migration, autonomous policy curation, and simultaneous rollout across every stack. Introduce semantic or graph-based retrieval only after identifying measurable retrieval limitations.

### Proposed delivery epics

| Priority | Epic |
|---|---|
| P0 | Engineering Knowledge Architecture and ownership |
| P0 | Engineering Context Packs and shared skills |
| P0 | Multi-agent context distribution |
| P0 | Engineering Context Resolver and Flux integration |
| P1 | Domain knowledge and spec-driven development |
| P1 | Continuous documentation and Cortex readiness |
| P1 | Knowledge Factory, feedback and evaluations |

## 19. Build versus reuse

| Capability | Recommendation |
|---|---|
| Software catalog and relationship discovery | Reuse Cortex. |
| Versioned knowledge storage | Reuse GitHub and existing authoritative systems. |
| Reusable engineering skills and standards | Extend AI Flux. |
| Portable skills and repository navigation | Adopt Agent Skills and AGENTS.md. |
| Shared specifications | Pilot OpenSpec. |
| Generated implementation documentation | Pilot OpenWiki. |
| AI discovery interface | Evaluate Cortex MCP with approved permissions. |
| Copilot and Cursor adapters | Extend existing transformations. |
| Context resolution | Build a lightweight shared library / CLI. |
| Knowledge curation | Introduce a reviewed workflow using existing GitHub/Jira and agent tooling. |
| Vector and custom graph databases | Defer until evidence justifies them. |
| New knowledge portal or specification framework | Avoid duplicating established capabilities. |

## 20. Proposed architectural decisions

| ID | Proposed decision |
|---|---|
| DEC-01 | Adopt federated knowledge ownership with centralized discovery. |
| DEC-02 | Maintain AI Flux as the shared engineering standards and skills repository. |
| DEC-03 | Organize technology guidance into independently owned, versioned context packs. |
| DEC-04 | Adopt portable engineering knowledge formats where supported. |
| DEC-05 | Generate Copilot and Cursor integrations from canonical engineering knowledge. |
| DEC-06 | Maintain business knowledge in domain repositories. |
| DEC-07 | Pilot OpenSpec for cross-repository specifications. |
| DEC-08 | Use OpenWiki for generated implementation knowledge, subject to pilot validation. |
| DEC-09 | Use Cortex as centralized discovery, not mandatory storage for all knowledge. |
| DEC-10 | Implement a lightweight, agent-independent Context Resolver. |
| DEC-11 | Make engineering standards programmatically enforceable where practical. |
| DEC-12 | Establish a Knowledge Factory lifecycle with approved curation and feedback. |
| DEC-13 | Use Cortex scorecards and evaluations to measure readiness and outcomes. |
| DEC-14 | Require appropriate owner approval for authoritative changes. |
| DEC-15 | Defer additional retrieval infrastructure until justified by demonstrated needs. |

## 21. Open questions and decisions required

| Topic | Question |
|---|---|
| Ownership | Which teams are accountable for each standard, pack and domain? |
| Confluence | Which existing sources remain authoritative, and which knowledge should be versioned in Git? |
| Distribution | How are releases, updates, exceptions and local overrides managed? |
| Assistant compatibility | Which enterprise-enabled Copilot/Cursor features and skill paths are supported? |
| OpenSpec | What governance and Git synchronization apply to shared stores? |
| OpenWiki | Which generated content is committed, published or retrieved on demand? |
| Cortex | Are additional documentation roots and proposed relationships supported in our tenant? |
| MCP and identity | Which tools, data and scopes can developers and autonomous agents access? |
| Context provenance | What version, authorization and evidence records are required? |
| Curation | Which feedback sources, review comments and traces may be analyzed, and under what retention rules? |
| Evaluations | Which representative workflows and baselines should be prioritized? |
| Delivery | What team capacity and dependencies are available for the phases? |

## 22. Industry alignment and references

These references provide the rationale for the proposed practices. The internal architecture, names, pack schema, repository layouts, scorecard, examples and roadmap are recommendations, not vendor requirements. Confirm current product features, versions and enterprise entitlements before implementation.

| Reference | Relevance |
|---|---|
| [LangChain — Knowledge Factory](https://www.langchain.com/blog/knowledge-factory) | Organizational knowledge capture, curation and continuous improvement. |
| [OpenAI — Harness Engineering](https://openai.com/index/harness-engineering/) | Agent-friendly engineering environments, structured repository knowledge and feedback. |
| [Anthropic — Effective Context Engineering](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents) | Relevant context retrieval, just-in-time discovery and progressive disclosure. |
| [Agent Skills specification](https://agentskills.io/specification) | Portable, reusable engineering workflows. |
| [AGENTS.md](https://agents.md/) | Repository-level guidance for coding agents. |
| [Model Context Protocol](https://modelcontextprotocol.io/) | Standardized interfaces to tools and context. |
| [OpenSpec Stores](https://openspec.dev/docs/stores) | Shared specifications across repositories. |
| [OpenSpec Worksets](https://openspec.dev/docs/worksets) | Multi-repository development workspaces. |
| [Cortex documentation](https://docs.cortex.io/) | Catalogs, discovery, relationships and scorecards. |
| [Cortex MCP](https://github.com/cortexapps/cortex-mcp) | AI-assisted catalog discovery; review permissions before adoption. |
| [GitHub Copilot documentation](https://docs.github.com/en/copilot) | Repository instructions, agent skills and AI development. |
| [Cursor agent best practices](https://cursor.com/blog/agent-best-practices) | Rules, skills and agent-friendly practices. |

## 23. Conclusion

The proposed Engineering Knowledge & Context Platform establishes a common foundation for Developer Experience, AI-assisted engineering and autonomous software delivery. Its purpose extends beyond making documentation available to AI: it enables the organization to systematically capture, govern, distribute and improve engineering knowledge.

**The Software Factory improves how we deliver software.**

**The Knowledge Factory improves what our organization knows.**

**The Context Platform connects that knowledge to every developer and agent.**

Together, these capabilities support a continuously learning engineering organization without tying its institutional knowledge to a particular AI vendor or execution framework.

---

## Appendix A — Proposed Confluence page hierarchy

This document is the parent strategy page. As implementation progresses, move detailed designs, schemas and operating procedures into child pages.

```text
DevEx & AI Engineering
└── Engineering Knowledge & Context Platform
    ├── Engineering Knowledge & Context Strategy (this page)
    ├── Target Architecture
    ├── AI Flux & Technology Context Packs
    ├── Engineering Skills Contribution Guide
    ├── Domain Knowledge & Spec-Driven Development
    ├── Continuous Documentation (OpenWiki)
    ├── Engineering Context Resolver
    ├── Engineering Knowledge Factory
    ├── Cortex Integration & AI Readiness
    ├── Security & Governance
    ├── Roadmap & Delivery Backlog
    └── Architecture Decision Records
```

## Appendix B — Diagram index

| Figure | Diagram | Purpose |
|---|---|---|
| 1 | Strategic vision | Explain the three complementary capabilities. |
| 2 | Target architecture | Show knowledge sources, discovery, resolution and consumption. |
| 3 | Technology pack composition | Show reuse across technology stacks. |
| 4 | Context distribution | Show how standards and skills reach Copilot, Cursor and Flux. |
| 5 | Domain and shared specifications | Show how multiple implementations consume common intended behaviour. |
| 6 | OpenWiki lifecycle | Show continuous documentation and Cortex integration. |
| 7 | Cortex knowledge relationships | Show a service-centric discovery graph. |
| 8 | Context resolution | Show retrieval and authorization interactions. |
| 9 | Flux 2.0 integration | Show context-aware autonomous engineering execution. |
| 10 | Knowledge curation | Show reviewed knowledge improvement feedback. |
| 11 | Spring Boot improvement example | Show a concrete feedback-to-knowledge sequence. |
| 12 | Lean engineering cycle | Show guidance, enforcement and continuous improvement. |
| 13 | Readiness maturity | Show progressive application readiness. |
| 14 | Context evaluation | Show controlled incremental context comparisons. |
| 15 | Delivery roadmap | Show incremental adoption and delivery. |

All diagrams use Mermaid source embedded in Markdown for GitHub rendering and version control. For Confluence, use an approved Mermaid macro/app where available, or render the diagrams to SVG/PNG and insert the resulting images. Confluence Markdown import and diagram rendering depend on the organization's configuration.
