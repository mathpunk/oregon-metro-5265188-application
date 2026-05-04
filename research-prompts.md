# Research Prompts — Reference Library for AI Advisor

Five prompts to commission from Claude Web. Each produces one markdown
report saved into this directory. Together they form the **reference
library** that an AI advisor for the Metro AI Automation Specialist role
consults; the system prompt orients the model to these documents rather
than encoding context inline.

Why this shape: in a public-sector AFSCME-represented context, AI-assisted
recommendations need an auditable provenance trail. "The model knew" is
not documentation. "Here is the document the model cited" is. This also
lets the reference library be reviewed, corrected, and updated by humans
without re-engineering the prompt.

Model selection notes (per `~/CLAUDE.md` web research policy):

- **Deep research vs regular search**: deep for genuinely novel synthesis
  (case studies, market shape); regular for well-documented surfaces
  (vendor product capability, classification scope).
- **Sonnet vs Haiku**: Sonnet for the synthesis-heavy reports; Haiku for
  the more mechanical comparison/lookup reports.
- **Email/calendar flags**: No on all six. None of these need personal
  context.

Save outputs as `ref-NN-<slug>.md` so the system prompt can list them in
deterministic order.

---

## Report 01 — Oregon Metro: organizational context for an automation specialist

**File**: `ref-01-metro-context.md`
**Model**: Sonnet
**Mode**: Deep research (light — ~30 min equivalent)
**Why deep**: novel synthesis across Metro's divisions and recent
initiatives; not single-doc lookup.

**Prompt**:

> Produce a briefing document for someone starting as an AI Automation
> Specialist at Oregon Metro (the regional government for the Portland
> metropolitan area, not Seattle's transit agency). Target reader: a new
> hire who needs to orient quickly to where automation work will land.
>
> Cover:
>
> 1. What Metro does (regional planning, parks, waste, Oregon Zoo,
>    Convention Center, Expo Center, MERC venues) — agency mission,
>    funding model, governance (the elected Council).
> 2. Major divisions and likely automation surfaces in each — what kinds
>    of workflows, document handling, public-facing services exist.
> 3. Recent (2023–2026) Metro initiatives, strategic plans, or stated
>    technology priorities. Cite sources where possible.
> 4. Public records, transparency, and ethics constraints relevant to
>    AI deployment in this context.
> 5. The Council's stated positions on AI/automation if any are public.
>
> Format: markdown, ~2000–3000 words, clearly sectioned. Include a
> "Sources" section at the end with URLs. Flag uncertainty explicitly —
> if a claim isn't well-supported, mark it as inference rather than
> fact.

---

## Report 02 — Microsoft Copilot Studio + Azure AI Foundry + Power Platform: capability map

**File**: `ref-02-stack-capability-map.md`
**Model**: Sonnet
**Mode**: Regular search
**Why regular**: vendor documentation is dense and well-indexed; deep
research wastes budget on surface that's already discoverable.

**Prompt**:

> Produce a practitioner's capability map of the Microsoft AI/automation
> stack as of early 2026. Target reader: an experienced engineer who
> needs to know what each tool does, where they overlap, and where the
> seams are.
>
> Cover:
>
> 1. **Copilot Studio** — agent authoring, channels, knowledge sources,
>    actions, generative answers. What it's designed for, what it's bad
>    at.
> 2. **Azure AI Foundry** — model catalog, prompt flow, evaluations,
>    grounding. Position relative to Copilot Studio.
> 3. **Power Platform** (Power Automate, Power Apps, Dataverse) — where
>    classic RPA-style flow ends and AI agentic flow begins. Common
>    integration patterns with Copilot Studio.
> 4. **Seams and gotchas** — licensing edges, data residency,
>    governance/DLP tooling, observability gaps. Where teams typically
>    get stuck.
> 5. **Common architectural patterns** — three or four reference
>    architectures the community publishes, e.g. SharePoint +
>    Copilot Studio + Power Automate for document workflows.
>
> Format: markdown, ~2500–3500 words. Include a comparison table for
> "use this when… don't use this when…" across the three layers. Cite
> Microsoft Learn URLs and any well-known community sources.

---

## Report 03 — AI automation in regional and local government, 2024–2026: case studies

**File**: `ref-03-govtech-case-studies.md`
**Model**: Sonnet
**Mode**: Deep research
**Why deep**: novel signal, scattered across press releases, conference
talks, and community-of-practice posts. The synthesis is the value.

**Prompt**:

> Produce a case-study briefing on AI automation initiatives at regional
> and local government agencies in the United States, 2024–2026. Target
> reader: an automation specialist at Oregon Metro who needs analogues
> to learn from.
>
> Find 8–12 concrete examples from peer agencies — regional governments,
> counties, transit/parks/waste/zoo authorities, mid-sized cities.
> Bias toward Pacific Northwest and West Coast peers (King County,
> Multnomah County, City of Portland, City of Seattle, Sound Transit,
> TriMet, San Francisco, Sacramento, Los Angeles County) but include
> notable examples from elsewhere if they're instructive.
>
> For each case study, capture:
>
> 1. Agency and project name
> 2. Problem the automation addressed
> 3. Stack used (vendor or open-source)
> 4. Outcome — what worked, what didn't, what was abandoned
> 5. Adoption/rollout approach with non-technical staff
> 6. Source URL
>
> End with a "Patterns I see" section: 3–5 cross-cutting observations
> about what tends to succeed and what tends to fail in this context.
>
> Format: markdown, ~3500–5000 words. If a case study can't be
> well-sourced, leave it out rather than padding.

---

## Report 04 — Public-sector AI adoption: change management and training playbook

**File**: `ref-04-adoption-playbook.md`
**Model**: Sonnet
**Mode**: Regular search
**Why regular**: the change management literature is mature; this is
synthesis of established practice, not novel research.

**Prompt**:

> Produce a working playbook for rolling out AI automation tools to
> non-technical staff in a public-sector agency. Target reader: an
> automation specialist who needs to build SME trust, train end users,
> and document workflows for ongoing maintenance.
>
> Cover:
>
> 1. **Trust-building patterns** — how to introduce AI tools without
>    triggering "the machine is replacing me" defenses. Concrete
>    techniques.
> 2. **Training formats that work** — what governments and similar
>    risk-averse organizations have learned about AI tool training.
>    Cohort-based vs self-serve, hands-on vs documentation, etc.
> 3. **Documentation patterns** — what an "executable runbook" looks
>    like for a Copilot Studio agent or Power Automate flow that needs
>    to be maintained by a rotating cast of staff.
> 4. **Failure modes** — common adoption failures in govtech AI rollouts
>    and what they share in common.
> 5. **The SME-in-the-loop model** — when to keep humans verifying
>    outputs vs when to trust the automation. Decision criteria.
>
> Format: markdown, ~2500–3500 words. Cite Harvard Government
> Innovators, GovLoop, Code for America, Ash Center, and similar
> sources. Include 2–3 named case studies if they fit naturally.

---

## Report 05 — Agentic tooling landscape: when to use what

**File**: `ref-05-tooling-landscape.md`
**Model**: Haiku
**Mode**: Regular search
**Why Haiku**: this is a structured comparison, not novel synthesis.
Haiku handles it cleanly and saves budget for the deep-research
reports.

**Prompt**:

> Produce a comparison reference for agentic AI tooling, as of early
> 2026. Target reader: an engineer who has to choose between staying
> inside the Microsoft Copilot Studio / Power Platform ecosystem and
> reaching for general-purpose agentic tools when a workflow outgrows
> the vendor stack.
>
> Compare these tools on consistent criteria:
>
> - Microsoft Copilot Studio
> - LangChain / LangGraph
> - n8n
> - Claude Code
> - Cursor
> - Bosquet (Clojure-native LLM orchestration)
>
> For each, capture:
>
> 1. What it's primarily designed for
> 2. Strengths (when to reach for it)
> 3. Weaknesses (when not to)
> 4. Typical scale at which it shines
> 5. Cost shape (license, ops, learning curve)
> 6. Interop with other tools in the list
>
> End with a section titled "Strategic timing of orchestration." Argue
> the position that orchestration layers (LangChain, n8n, Bosquet,
> agent frameworks generally) are like Kubernetes for containers — the
> right answer once workloads are dialed in, but premature when
> workflows are still being shaped by SMEs. Don't be neutral; argue
> the strategic-timing position with concrete examples.
>
> Format: markdown, ~2000–3000 words. Lead with a comparison table.

---

## After all five are returned

1. Save into this directory with the named filenames.
2. Spot-check each — flag gaps, factual errors, places where the
   research swung wrong.
3. Draft the slim system prompt that orients the AI advisor to this
   reference set with explicit citation discipline.
4. The cover letter narration draws from `process-log.md` and from
   *this* file as evidence of the meta-process.
