# Microsoft AI/Automation Stack: Practitioner's Capability Map (Early 2026)

> **Target reader:** An experienced engineer who needs to know what each tool does, where they overlap, and where the seams are. This is not a marketing overview; it is a decision guide written for people who will actually build things.

---

## The Three-Layer Mental Model

Before diving into individual products, it helps to have a single framing that survives a reorg:

| Layer | Product | Who builds | What it does |
|---|---|---|---|
| **Consume** | Microsoft 365 Copilot (built-in) | End users | Pre-built AI in Teams, Word, Outlook, etc. No authoring. |
| **Compose** | Copilot Studio | Makers, analysts, IT | Low-code agent authoring on Power Platform infrastructure. |
| **Customize** | Azure AI Foundry | Engineers, data scientists | Full AI lifecycle: model catalog, RAG pipelines, prompt engineering, evals, MLOps. |

Power Automate and Power Apps sit horizontally across the Compose layer, providing the deterministic action and data substrate that agents invoke. Dataverse is the shared state store that stitches it all together.

---

## 1. Copilot Studio

**Microsoft Learn reference:** [learn.microsoft.com/en-us/microsoft-copilot-studio/fundamentals-what-is-copilot-studio](https://learn.microsoft.com/en-us/microsoft-copilot-studio/fundamentals-what-is-copilot-studio)  
**Release plan (2026 wave 1):** [learn.microsoft.com/en-us/power-platform/release-plan/2026wave1/microsoft-copilot-studio/](https://learn.microsoft.com/en-us/power-platform/release-plan/2026wave1/microsoft-copilot-studio/)

### What it is

Copilot Studio is a SaaS agent platform built on top of the Power Platform. It is the primary place where organizations that are "Microsoft shops" will author, publish, and govern custom AI agents without writing application code. The authoring canvas is a graphical, low-code environment: you describe what you want in natural language or compose dialogue topics in a node-based flow editor, wire up knowledge sources and actions, and publish to one or more channels.

### Agent authoring

Agents in Copilot Studio are composed of three building blocks:

**Topics** are discrete conversation branches — a set of trigger phrases and the flow of nodes (questions, conditions, messages, actions) that executes when a user's intent matches. You can author topics manually or have the platform generate them from a text description. The system includes default system topics (escalate, error handling, greeting) that you can extend but not delete. Generative orchestration mode, now the default, allows the model to dynamically decide which topic to invoke rather than forcing keyword matching — a meaningful improvement over the legacy slot-filling architecture.

**Knowledge sources** are the grounding layer. Supported sources include SharePoint sites and document libraries (grounded via Microsoft Graph), public websites (scraped on a schedule), uploaded files up to 512 MB (via the Dataverse `Copilot components` table), and Dataverse tables. A November 2025 update shipped an upgraded tenant Graph grounding architecture that improves retrieval ranking across content-heavy SharePoint environments, with metadata filtering by filename, owner, and last-modified date.

**Actions** (formerly "plugins") are how agents do things beyond answering questions. They can call Power Automate cloud flows, invoke REST/HTTP endpoints directly, call MCP (Model Context Protocol) servers — over 1,400 MCP-connected systems are available — and invoke other agents via the Agent-to-Agent (A2A) protocol. Generative actions let the model dynamically select and chain actions at runtime without the author explicitly orchestrating each step.

### Channels

Copilot Studio can publish agents to: Microsoft Teams, Microsoft 365 Copilot Chat, SharePoint sites, custom websites (via Direct Line / webchat), WhatsApp, Facebook Messenger, phone/IVR (via Azure Communication Services), and SMS. The Teams and M365 Copilot channels are the most mature and most tightly governed. External channels (WhatsApp, website) require consumption billing.

### Generative answers

When a user message doesn't match a topic, the agent falls back to generative answers: it queries the configured knowledge sources, retrieves relevant chunks, and uses the configured LLM to synthesize a conversational response. You can tune how aggressively this fallback fires (strict, balanced, or off). As of early 2026, the default model is GPT-5 Chat for M365 Copilot agents; custom agents can select from GPT-5 family variants, Anthropic Claude models, and any model from the Azure AI Foundry catalog via bring-your-own-model integration.

### What Copilot Studio is designed for

- IT helpdesk or HR self-service agents living in Teams
- Customer-facing web chat bots that need no-code knowledge grounding
- Extending Microsoft 365 Copilot with organization-specific data and actions
- Agents that orchestrate Power Automate flows as their action layer
- Low-code prototyping before deciding whether a use case warrants a Foundry investment
- Multi-agent orchestration where Copilot Studio is the front-door coordinator and specialized child agents handle subdomains

### What Copilot Studio is bad at

- **Deep prompt control.** You cannot adjust temperature, top-p, or other inference parameters. Prompt versioning and evaluation gates live in Foundry, not Studio. What you see in the system prompt editor is what you get.
- **Large knowledge bases.** The platform works well for up to roughly 500 documents. For technical manuals, clinical records, or large regulatory corpora, you need Foundry + Azure AI Search to get reliable retrieval.
- **Complex deterministic logic.** The node-based flow editor is fine for linear or branching conversations, but it is not a substitute for Power Automate or Foundry workflows when you need robust retry policies, transactional semantics, or parallel branches with error handling.
- **Native RPA.** Computer Use Agents (CUA) in Copilot Studio can perform screen-level automation, but the capability is early and no match for Power Automate Desktop's mature UI automation tooling.
- **ALM at enterprise scale.** Solution-based deployment, environment pipeline governance, and version control integration require intentional setup via the Power Platform CLI and deployment pipelines. It does not behave like a standard software project by default.

---

## 2. Azure AI Foundry

**Microsoft Learn reference:** [learn.microsoft.com/en-us/azure/ai-foundry/](https://learn.microsoft.com/en-us/azure/ai-foundry/)  
**Cloud Adoption Framework (agents):** [learn.microsoft.com/en-us/azure/cloud-adoption-framework/ai-agents/build-secure-process](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ai-agents/build-secure-process)

> **Naming note:** Azure AI Foundry was rebranded from Azure AI Studio in November 2024. By early 2026, Microsoft is increasingly using "Microsoft Foundry" as shorthand. If you see either name in documentation, they refer to the same platform at `ai.azure.com`.

### What it is

Azure AI Foundry is a code-first (with a visual portal) platform where engineering teams own the full AI lifecycle: model selection and fine-tuning, RAG pipeline design, prompt engineering with version control, evaluation gates, and production-grade observability. Unlike Copilot Studio, Foundry has no consumption cost floor — it meters the underlying Azure services (Azure OpenAI, Azure AI Search, compute) rather than charging a per-agent or per-credit abstraction.

### Model catalog

Foundry's model catalog contains over 11,000 models covering foundation models, domain-specialized models, vision, audio, and open-source options. The catalog includes the full GPT-5 family (with reasoning, chat, and speed variants), open-source models (Meta Llama, Mistral, Cohere), NVIDIA-packaged models, and a model router that can select the best-fit model automatically at inference time. For regulated workloads, this means you can run one model for high-precision reasoning and another for cost-efficient high-volume classification — and govern both under a single control plane.

### Prompt Flow and evaluation

Prompt Flow is a visual DAG-based tool for composing, testing, and iterating on LLM pipelines. Each node is a prompt, a Python function, or a tool call. You can export a flow to code, integrate it into CI/CD via GitHub Actions or Azure DevOps, and attach automated evaluation runs against test sets. The evaluator catalog supports built-in metrics (groundedness, relevance, coherence, fluency) and custom evaluators. Agent Evaluation reached general availability in March 2026, fundamentally changing how teams validate agent behavior before shipping.

### Grounding and RAG

Foundry integrates natively with Azure AI Search (formerly Cognitive Search) for vector and hybrid retrieval. You control chunking strategies, embedding models, index freshness, and re-ranking. For regulated industries or very large corpora, this full-stack RAG control is the primary reason to choose Foundry over Copilot Studio's built-in SharePoint grounding.

### Position relative to Copilot Studio

The enterprise pattern that has emerged in 2026 is a deliberate layering: engineers build specialized tools, fine-tuned models, and RAG pipelines in Foundry; makers assemble the user-facing experience in Copilot Studio. The two integrate in two ways:

1. **Bring-your-own-model:** Copilot Studio agents can use any Azure AI Foundry catalog model — including fine-tuned variants — as their primary inference model.
2. **HTTP action / MCP:** Copilot Studio topics can call Foundry-hosted agents via HTTP request actions or via MCP servers, allowing the Studio front-end to delegate complex reasoning to a Foundry backend.

Copilot Studio as the cockpit; Azure AI Foundry as the engine room is an accurate mental model for hybrid architectures.

---

## 3. Power Platform (Power Automate, Power Apps, Dataverse)

**Power Automate overview:** [learn.microsoft.com/en-us/power-automate/getting-started](https://learn.microsoft.com/en-us/power-automate/getting-started)  
**Power Platform reference architectures:** [learn.microsoft.com/en-us/power-platform/architecture/reference-architectures/](https://learn.microsoft.com/en-us/power-platform/architecture/reference-architectures/)

### Power Automate: where RPA ends and agentic flow begins

Power Automate covers two distinct automation paradigms that are increasingly colliding:

**Cloud flows (DPA)** are trigger-based, deterministic workflows across 1,500+ connectors. A trigger fires (new email, Dataverse record created, schedule, HTTP webhook), steps execute in sequence, and the flow terminates. Same input, same output. This is classic digital process automation — not AI, not agentic.

**Desktop flows (RPA)** automate screen-level UI interactions on Windows desktops. Attended (user must be logged in) and unattended (runs on a dedicated machine or hosted robot) variants exist. SAP GUI, legacy ERP screens, thick-client applications — this is the domain. Power Automate Desktop has matured significantly; parallel flow execution was added in 2025 to eliminate the pop-up stalls that historically made UI automation fragile.

**Agent flows** are the new paradigm introduced in 2025. They blur the line between a Copilot Studio agent action and a Power Automate cloud flow. An agent flow can be triggered by a Copilot Studio agent (the agent decides when to invoke it based on reasoning), and the flow can return results back to the agent's context. This is how agents "get hands" — the AI reasons about what to do, the flow does it deterministically, and the result feeds back into the conversation. Agent flows run inside Copilot Studio's authoring surface but execute on the Power Automate runtime.

The practical boundary in 2026: use Power Automate when the process is rule-based, predictable, and needs reliable error handling, retries, transactional commits, or deep integration with a non-AI connector. Use agent flows (and Copilot Studio) when the process requires natural language interpretation, dynamic decision paths, or reasoning over unstructured inputs.

### Power Apps and Dataverse

Power Apps provides the model-driven and canvas app layer for cases where you need a structured UI rather than a conversational interface. Model-driven apps running on Dataverse are the backbone of Dynamics 365 and increasingly of purpose-built operational tools.

Dataverse serves as the shared state store across the entire Power Platform. Copilot Studio agents use Dataverse to store their knowledge components (`Copilot components` table), session state, and outputs. Power Automate flows read from and write to Dataverse tables. Power Apps render Dataverse data. This makes Dataverse the critical integration substrate: if you want agent-generated outputs to persist into operational apps and flows, Dataverse is the handoff point.

AI Builder, embedded in the Power Platform, provides targeted ML capabilities (form processing, object detection, classification, GPT prompts) that can be called from flows and agents. It is not a replacement for Foundry but fills the gap for document processing and classification without requiring ML engineering skills.

### Common integration patterns with Copilot Studio

**Pattern A — Agent invokes flow:** The most common pattern. The Copilot Studio agent collects context from the user (or from a trigger), calls a Power Automate cloud flow as an action, and the flow performs the backend operation (create a ticket, update a record, send an email). The flow returns a structured response to the agent, which summarizes it in natural language.

**Pattern B — RPA as a knowledge pipeline (Separation of Concerns):** A scheduled desktop flow runs on a defined cadence, extracts data from a legacy system that has no API, writes structured records into a Dataverse table, and the Copilot Studio agent uses that Dataverse table as a knowledge source. The agent never touches the legacy system directly. This pattern lets you reuse an existing RPA estate without rebuilding it.

**Pattern C — Dataverse as the coordination bus:** Agents write status records to Dataverse; Power Automate cloud flows trigger on those record changes and execute downstream work; Power Apps display the queue to human reviewers. This is the pattern for human-in-the-loop (HITL) workflows, which as of November 2025 have a native Copilot Studio HITL connector that delivers Outlook forms to designated reviewers and waits for a response before the agent resumes.

---

## 4. Seams and Gotchas

This is where teams consistently get burned. Most of these are not bugs — they are design constraints that only become obvious when you're in production.

### Licensing edges

**Copilot Credits replaced the "messages" billing unit in September 2025.** The new model: 25,000 Copilot Credits cost USD $200/month per tenant (prepaid pack); pay-as-you-go is $0.01/credit via an Azure billing policy. Credits are pooled at the tenant level, not per agent. Internal agents used by M365 Copilot-licensed users do not consume credits for those sessions. External channel agents (WhatsApp, website) always consume credits. This is a meaningful cost model shift: high-volume external deployments need careful credit budgeting.

**Copilot Studio authoring requires a user license for makers** (free, assigned by admin), but tenant-level credit packs must be purchased separately. A maker license without a credit pack gets a severely limited trial environment.

**Power Automate premium connectors are not included in Copilot Studio licensing.** If your agent flow calls a Salesforce connector or any other premium connector, the flow runner needs a Power Automate premium license (per-user or per-flow). This surprises teams who assume that buying Copilot Studio covers the full stack.

**For non-Microsoft channels (Facebook, WhatsApp, Telegram)**, Purview governance features may require pay-as-you-go billing even when the agent itself is internal-facing.

### Data residency

Copilot Studio stores conversational data in the Power Platform environment region. Model inference calls route to Azure OpenAI endpoints, which are region-scoped. If you need EU data residency, you must ensure both the Power Platform environment and the Azure OpenAI resource are in the same EU geography. The default tenant environment may not be in your required geography — this requires explicit configuration in the Power Platform Admin Center and verification that the generative answers feature is using a compliant region endpoint.

Microsoft provides a [data residency documentation page](https://learn.microsoft.com/en-us/power-platform/admin/regions-overview) for Power Platform regions, but the AI inference path adds a second residency surface that is easy to miss.

### DLP enforcement

As of February 2025, DLP enforcement for Copilot Studio is active by default for all tenants (Message Center MC973179). The `Set-PowerVirtualAgentsDlpEnforcement` PowerShell command is deprecated and per-agent exemptions are no longer supported. DLP policies in the Power Platform Admin Center now govern which connectors, knowledge sources, channels, and authentication modes are allowed for agents in each environment.

A practical nuance: most Copilot Studio connectors are **virtual connectors** — they don't create a visible connection object in the environment, making it hard to audit whether a policy is actually blocking usage. The Direct Line channel DLP block is known to produce a false-positive DLP warning in the authoring canvas even when the agent doesn't use Direct Line. The Advanced Connector Policies (ACP) feature — in preview, allowlist-based — is the intended successor to classic DLP for MCP server governance but doesn't yet support endpoint filtering or non-Managed Environments.

### Governance and observability gaps

**Agent inventory is fragmented.** Agents exist as solutions in Power Platform environments. Microsoft Entra Agent ID (introduced at Ignite 2025) provides identity tracking for agents, but a unified cross-environment inventory requires the [Power Platform Center of Excellence (CoE) Starter Kit](https://learn.microsoft.com/en-us/power-platform/guidance/coe/starter-kit). Without it, there is no single pane of glass showing all agents, their channels, and their knowledge sources across environments.

**Conversation telemetry requires Application Insights integration.** Copilot Studio provides built-in session analytics (satisfaction, topic volume, escalation rate) in the portal, but for structured logging, alerts, and cross-environment aggregation you must connect each agent to an Azure Application Insights resource. This is an opt-in configuration step that is often skipped during prototyping and then hard to retrofit in production.

**Foundry observability is significantly richer** — distributed tracing, prompt-level logging, latency histograms, per-run evaluation scores — but it only covers the Foundry-hosted components. In a hybrid Studio + Foundry architecture, you end up with two observability surfaces that do not automatically cross-correlate.

**Hallucination auditing is a known gap.** Purview DLP for Copilot (now GA for M365-licensed tenants) blocks prompts and responses that match sensitivity label policies. It does not detect factually incorrect grounded answers. Teams relying on generative answers for compliance-sensitive domains (legal, clinical, financial) must implement their own verification layer or human review workflow.

### Where teams typically get stuck

1. **Over-permissioned SharePoint grounding.** Copilot Studio's SharePoint knowledge source respects user permissions at read time, but if the service account used for indexing has broad access, the agent can surface documents the end user would not normally see. Run a Data Access Governance (DAG) report via Microsoft Purview before connecting SharePoint as a knowledge source.

2. **Connector/flow licensing mismatch discovered post-pilot.** Build the licensing model before the pilot, not after.

3. **Environment strategy.** Running all agents in the default environment is a governance anti-pattern. Establish dev/test/prod environment rings with explicit ALM pipelines (Power Platform pipelines or GitHub/Azure DevOps + CLI) before any agent reaches production.

4. **DLP blocks discovered at publishing time.** Classic DLP enforcement fires when you attempt to publish or update an agent, not during authoring. This creates surprise when a DLP policy was added after the agent was built.

5. **Copilot Credits exhaustion.** In large tenants, a single high-volume agent can exhaust a monthly credit pack, blocking all other agents in the tenant. Set up usage monitoring via the Power Platform Admin Center analytics dashboard and implement credit budget alerts via Azure Cost Management.

---

## 5. Common Architectural Patterns

### Pattern 1 — SharePoint + Copilot Studio + Power Automate (Document Q&A and Workflow)

The most widely deployed pattern in 2025–2026.

**Components:** SharePoint Online (document library) → Copilot Studio agent (knowledge grounding via Graph) → Power Automate cloud flows (for write-back actions) → Teams channel

**How it works:** SharePoint holds policy documents, HR handbooks, or project libraries. The Copilot Studio agent is configured with the SharePoint site as a knowledge source; the graph grounding architecture indexes documents and respects read permissions. Users ask questions in Teams; generative answers retrieves and synthesizes from SharePoint. When the user wants to take action (submit a request, initiate an approval), the agent triggers a Power Automate flow. The flow creates a Dataverse record, sends an approval to a manager via Adaptive Cards in Teams, and emails the result.

**Limitations:** Sensitive large documents (>7 MB) require a workaround — a scheduled Power Automate flow ingests them into the Dataverse `Copilot components` table directly via the API, allowing files up to 512 MB. Metadata filtering (by filename, owner, modified date) helps scope retrieval in large libraries, available since November 2025.

**Reference:** [SharePoint Agents Architecture Overview (SharePoint Community)](https://spknowledge.com/2025/10/23/understanding-the-sharepoint-agents-architecture/)

### Pattern 2 — Copilot Studio Front-End + Azure AI Foundry Back-End (Fusion Architecture)

Used when Copilot Studio's built-in grounding or model control is insufficient but the organization wants a Teams/M365 Copilot surface.

**Components:** Copilot Studio agent (Teams channel) → HTTP action → Azure AI Foundry agent (RAG pipeline over Azure AI Search, custom fine-tuned model) → Dataverse (for response logging)

**How it works:** The Studio agent handles conversation flow, intent detection, and user authentication. For complex queries — those requiring deep retrieval from large corpora, multi-hop reasoning, or regulated-domain precision — the Studio topic calls a Foundry-hosted endpoint via HTTP action or MCP server. Foundry handles the RAG pipeline (chunking, embedding, re-ranking) and returns a structured response. Studio formats and presents it. Evaluation gates and observability live in Foundry.

**Reference:** [Integrating Azure AI Foundry with Copilot Studio (Microsoft Tech Community)](https://techcommunity.microsoft.com/blog/azure-ai-foundry-blog/integrating-azure-ai-foundry-with-copilot-studio-a-strategic-and-technical-overv/4457370)

### Pattern 3 — RPA + Copilot Studio + Dataverse (Legacy System AI Surfacing)

Used when the target data lives in a legacy desktop application with no API.

**Components:** Power Automate Desktop (scheduled unattended RPA flow) → Dataverse table (structured cache) → Copilot Studio agent (Dataverse knowledge source) → Teams or web channel

**How it works:** The desktop flow runs on a schedule (daily, hourly), navigates the legacy system UI, extracts structured data, and writes it into a Dataverse table. The Copilot Studio agent treats that table as a knowledge source. Users interact with the agent in natural language; the agent answers from the structured Dataverse data. The agent never touches the desktop application. This "separation of concerns" pattern decouples the RPA layer (deterministic, mature) from the AI layer (flexible, conversational) and allows each to evolve independently.

**Reference:** [Connecting Legacy Desktop Apps to Copilot Studio (Microsoft CAT Blog)](https://microsoft.github.io/mcscatblog/posts/connecting-legacy-desktop-apps-to-copilot-studio/)

### Pattern 4 — Document Processing Agent (Autonomous End-to-End Document Workflow)

A newer pattern emerging from the Copilot Studio Document Processing Agent (preview as of Q4 2025).

**Components:** Email/SharePoint trigger → Copilot Studio Document Processing Agent → AI Builder GPT-4 extraction → Dataverse (status tracking) → Power Automate (validation and routing) → Human review queue (Power Apps or Teams Adaptive Cards)

**How it works:** An incoming document (invoice, contract, receipt) arrives via email attachment or SharePoint drop folder. A trigger flow captures it, creates a Dataverse record with status `New`, and invokes the Document Processing Agent. The agent orchestrates AI Builder prompts to extract structured data as JSON, stores it in Dataverse, and sets status to `Processed`. A downstream cloud flow routes documents requiring review to a human queue; the reviewer validates in a model-driven app or via an Adaptive Card in Teams. Approved records flow to Dynamics 365, SAP, or another ERP via connector.

**Licensing note:** The Document Processing Agent consumes Copilot Credits per document processed, not per user. Cost model requires upfront volume estimation.

**Reference:** [Document Processing Agent for SharePoint (Gokan's Studio)](https://gokan.studio/2025/11/04/document-processing-agent-with-copilot-studio-for-sharepoint-admins/)

---

## Comparison Table: Use This When / Don't Use This When

| | **Copilot Studio** | **Azure AI Foundry** | **Power Automate + Power Apps** |
|---|---|---|---|
| **Use this when…** | You need a Teams/M365 Copilot-surfaced agent quickly; knowledge grounding is from SharePoint/Dataverse; the audience includes non-engineers; you need 1,400+ connector reach; governance must flow through PPAC and Purview | You need full model control (temperature, top-p, fine-tuning); RAG over large corpora (500+ documents); evaluation gates in CI/CD; production tracing and latency observability; regulated workloads requiring explainable AI | The process is deterministic and trigger-based; you need RPA (screen automation); you need complex conditional logic with retries and error handling; you need connector reach without AI reasoning; you need structured UI (not chat) |
| **Don't use this when…** | You need inference parameter control; knowledge base exceeds ~500 documents; you need production-grade evaluation pipelines; the use case requires custom model fine-tuning | You need a fast prototype surfaced in Teams; the audience is non-technical makers; you want to avoid managing Azure infrastructure; the reasoning requirements are met by a standard GPT model | The process requires natural language understanding or dynamic routing; users need conversational interaction; the decision logic changes based on unstructured input; you need generative answers from a knowledge base |
| **Danger zone** | SharePoint over-permissioning; credit exhaustion in multi-agent tenants; DLP surprises at publish time; observability gaps without Application Insights | Cost unpredictability as pipeline complexity grows; steep ramp for non-ML teams; no built-in Teams channel (must surface via Copilot Studio or custom app) | Cloud flows are increasingly being subsumed by agent flows; classic flow editor UX debt; premium connector licensing friction; limited AI reasoning capability natively |
| **Strengths** | Speed to first agent; M365 integration gravity; multi-channel publish; low-code governance baked in | Model choice and control; enterprise RAG; evaluation gates; observability; fine-tuning | Mature connector ecosystem; robust RPA; deterministic reliability; process mining; ROI dashboarding |

---

## Key Microsoft Documentation and Community Sources

- [Copilot Studio fundamentals (Microsoft Learn)](https://learn.microsoft.com/en-us/microsoft-copilot-studio/fundamentals-what-is-copilot-studio)
- [Copilot Studio 2026 wave 1 release plan](https://learn.microsoft.com/en-us/power-platform/release-plan/2026wave1/microsoft-copilot-studio/)
- [Security and governance in Copilot Studio (Microsoft Learn)](https://learn.microsoft.com/en-us/microsoft-copilot-studio/security-and-governance)
- [Power Platform reference architectures (Microsoft Learn)](https://learn.microsoft.com/en-us/power-platform/architecture/reference-architectures/)
- [Azure Cloud Adoption Framework — Build Secure AI Agent Process](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ai-agents/build-secure-process)
- [Copilot Studio Governance — PowerTricks (community)](https://powertricks.io/copilot-studio-governance/) — the most complete admin reference currently available
- [Copilot Studio vs Azure AI Foundry (Microsoft Tech Community, Jan 2026)](https://techcommunity.microsoft.com/blog/microsoft-security-blog/microsoft-copilot-studio-vs-microsoft-foundry-building-ai-agents-and-apps/4483160)
- [Power Platform CoE Starter Kit (Microsoft Learn)](https://learn.microsoft.com/en-us/power-platform/guidance/coe/starter-kit) — required for cross-environment agent inventory
- [Integrating Azure AI Foundry with Copilot Studio (Microsoft Tech Community)](https://techcommunity.microsoft.com/blog/azure-ai-foundry-blog/integrating-azure-ai-foundry-with-copilot-studio-a-strategic-and-technical-overv/4457370)

---

*Document reflects the state of the Microsoft AI/automation stack as of April 2026. The licensing model (Copilot Credits), DLP enforcement changes, and model availability shift frequently — validate specifics in the Power Platform Admin Center and Microsoft 365 Admin Center before committing to a billing architecture.*
