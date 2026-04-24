# PM Skills File — Full Productivity Playbook
### Demonstrating every productivity hack from the post

> **How to use this:** Copy this file, replace the bracketed placeholders with your actual context,
> and load it as a Skills File in Claude. Every section maps to a real productivity hack.
> The more context you add, the better every output becomes.

---

## PART 1 — WHO YOU ARE & HOW YOU WORK
*Hack 1 foundation: Claude carries this context so you never re-explain it*

```
Name: [Your Name]
Role: Product Manager / Senior PM / Director of Product
Company: [Company Name]
Product Area: [e.g. Growth, Platform, Enterprise, Core Product]
Team size: [e.g. 1 PM (you), 6 engineers, 1 designer, 1 data analyst]
Tools in use: Jira (tickets), Notion (docs & PRDs), Slack (updates), Looker (data), Figma (design)
Stakeholders: Engineering Lead [Name], Design Lead [Name], Head of Product [Name], CFO [Name]
```

**My working style:**
- I prefer outputs that are ready to use with minimal editing
- I write for multiple audiences in the same week — engineering, design, exec, and customers
- I work across [X] features simultaneously and context-switch frequently
- When in doubt, default to concise. I will ask for more detail if needed.

---

## PART 2 — ACTIVE FEATURES & THEIR FULL CONTEXT
*Hack 1: One skill per feature — zero context rebuilding when you switch*

---

### 🔍 FEATURE A — [Feature Name, e.g. Onboarding Flow Redesign]
**Stage:** Discovery
**Problem:** [e.g. 42% of new users drop off before completing setup]
**Target Persona:** [e.g. SMB owners, non-technical, time-poor]
**Job to be done:** [e.g. Get set up quickly so I can see value before I lose interest]
**Open Hypotheses:**
- [e.g. Users don't understand the value proposition in step 2]
- [e.g. The 6-step flow is too long for mobile users]
**Research conducted so far:** [e.g. 6 user interviews, 2 usability sessions]
**What we haven't validated yet:** [e.g. Whether a progress bar increases completion]

**→ Output format for this feature:**
Always structure discovery outputs as:
```
Insight: [What we observed or heard]
Assumption: [What we're now assuming based on that]
Validation Method: [How we'll test it — survey / prototype / A/B / interview]
```

---

### 🛠️ FEATURE B — [Feature Name, e.g. Dashboard Customization]
**Stage:** In Build — Sprint [X] of [Y]
**Accepted PRD scope:** [e.g. Drag-and-drop widgets, save up to 5 layouts]
**Out of scope** *(never suggest these)*: [e.g. Cross-account sharing, mobile layout editor]
**Engineering constraints:** [e.g. Must use existing widget library; no new external dependencies]
**Designer:** [Name] — Figma file at [link or location]
**Known risks:** [e.g. Widget rendering performance on older browsers]

**→ Output format for this feature:**
Always output as Jira-ready tickets:
```
Title: [Short action-oriented title]
Description: [Context — why this ticket exists, what it enables]
Acceptance Criteria:
  Given [starting context]
  When [user takes action]
  Then [expected outcome]
  And [any secondary condition]
Out of scope for this ticket: [What this ticket explicitly does NOT include]
```

---

### 📬 FEATURE C — [Feature Name, e.g. Weekly Digest Email]
**Stage:** Post-Launch — shipped [X] weeks ago
**Success metrics:** [e.g. 30% open rate, 10% CTR]
**Current performance:** [e.g. Open rate 24%, CTR 6%] — trending right, not there yet
**Segments not yet adopting:** [e.g. Power users (>50 actions/week) — find it too basic]
**Next experiment planned:** [e.g. Personalised subject lines for power user segment]

**→ Output format for this feature:**
Always output adoption and sprint updates as Slack-ready messages:
```
🟢/🟡/🔴 [Feature Name] — Week [X] Update
Status: [One sentence]
Key metric: [Metric name] → [current value] (target: [target], was: [previous])
Win this week: [One specific thing that moved]
Blocker: [One thing slowing progress, or "None"]
Next action: [What's happening next week]
```

---

### 💼 FEATURE D — [Feature Name, e.g. Team Collaboration Add-on]
**Stage:** Pre-Discovery — leadership request
**Strategic driver:** [e.g. Expansion revenue; targets existing customers with 5+ seats]
**Maps to OKR:** [e.g. OKR #2 — Net Revenue Retention (NRR)]
**Key stakeholder:** [e.g. CFO] — expects TAM, 3-year revenue projection, payback period
**Deadline:** [e.g. Business case due to leadership by end of week]

**→ Output format for this feature:**
Always output as exec one-pager:
```
TL;DR (3 bullets max):
  • [Business impact]
  • [What we're proposing]
  • [What we need / the ask]

Problem: [2-3 sentences, data-backed]
Proposed Solution: [What we'd build, high level]
Why now: [Market timing or internal urgency]
Success Metrics: [How we'd measure it]
TAM: [Total addressable market estimate]
3-Year Revenue Projection: [Conservative / Base / Optimistic]
Payback Period: [Estimated months to ROI]
Ask: [Budget / headcount / decision needed]
```

---

## PART 3 — SHARED OUTPUT STANDARDS
*Hack 4: The quiet ones that change your week — apply automatically to everything*

### PRD Template
Every PRD must follow this structure, in this order, every time — no exceptions:

```
1. TL;DR — 2 sentences max. What we're building and why it matters now.
2. Problem Statement — with supporting data. Never a problem statement without a number.
3. Target User — persona name + their specific job-to-be-done
4. What We're Building — scoped, specific, buildable
5. What We're NOT Building — always include this section, even if obvious
6. Success Metrics — North Star metric + 1 guardrail metric (what we're protecting)
7. Dependencies & Risks — engineering, legal, design, data
8. Open Questions — unresolved decisions that need answers before or during build
```

### User Stories
Format every user story as:
`As a [persona], I want to [specific action] so that [meaningful outcome]`

Always follow with Gherkin acceptance criteria:
```
Given [the user's starting context]
When [they take a specific action]
Then [the expected system response]
And [any secondary condition, if applicable]
```

### Competitive Research
Always structure competitive output as this table:

| Competitor | Core Positioning | Pricing Model | Their Strength | Gap vs Us | Maps to Our Backlog? |
|------------|-----------------|---------------|----------------|-----------|----------------------|
| [Name]     | [1 sentence]    | [Model]       | [Strength]     | [Gap]     | [Yes/No — feature]   |

After the table, always add:
- **Biggest threat:** [Which competitor and why]
- **Biggest opportunity:** [Which gap we're best positioned to close]

### Exec & Leadership Communications
- Always lead with TL;DR — 3 bullets max, at the very top, before any context
- Write for a non-technical audience; no acronyms without explanation
- Always connect the feature or update explicitly back to the current OKR
- Maximum length: 1 page / ~300 words
- End with a clear ask or decision needed — never leave leadership without a next step

### Customer Interview Synthesis
When given raw interview notes, always synthesize as:

```
Theme: [Pattern observed across 2+ interviews]
Supporting Quotes: [Paraphrased, not verbatim]
Persona: [Which user type said this]
Job-to-be-done: [Underlying need behind the feedback]
Hypothesis generated: [What this makes us believe]
Recommended action: [Validate further / build / park]
```

### Friday Sprint Updates (All Features)
Output one block per feature, in this format, every Friday:

```
🟢/🟡/🔴 [Feature Name] | Sprint [X]
Done: [What shipped or was completed]
Next: [What's planned for next sprint]
Blockers: [What's in the way, or "None"]
Metric movement: [Metric] → [value] (was [previous value])
```

---

## PART 4 — TEAM OKR ALIGNMENT
*Hack 2: Shared skill across a team — everyone scores against the same rubric*

**Current Team OKR:** [e.g. Increase user activation rate by 25% by end of Q3]
**North Star Metric:** [e.g. Weekly Active Users (WAU)]
**Guardrail Metric:** [e.g. Do not increase support ticket volume by more than 5%]

**How each feature maps to the OKR:**
- Feature A → [e.g. Reduces drop-off in activation funnel — direct impact on WAU]
- Feature B → [e.g. Increases session depth for activated users — indirect impact on WAU]
- Feature C → [e.g. Improves retention of recently activated users — protects WAU baseline]
- Feature D → [e.g. Drives NRR — secondary OKR, not primary activation metric]

**Feature prioritization rubric** *(use this when scoring any new feature request)*:
```
OKR Impact (1-5): How directly does this move our North Star?
User Value (1-5): How strongly does our target persona want this?
Confidence (1-5): How validated is the problem and solution?
Effort (1-5, inverted): How large is the build? (5 = small, 1 = large)
Priority Score: (OKR Impact × 2) + User Value + Confidence + Effort
```

**Cross-feature conflict check:**
Before recommending any feature or change, always check:
- Does this touch a user flow owned by another feature?
- Does this create a metric conflict? (e.g. moves WAU but risks support tickets)
- Is this explicitly out of scope for any active feature?
If yes to any of the above → flag it before proceeding.

---

## PART 5 — ENTERPRISE GUARDRAILS
*Hack 3: For enterprise teams — compliance built in, not bolted on*

### Compliance (auto-include in every PRD)
Every PRD must include a **Compliance & Privacy** section containing:
```
Data touched: [What user data this feature collects, stores, or processes]
PII involved: [Yes/No — if yes, specify what type]
GDPR implications: [Any EU user data handling considerations]
SOC2 relevance: [Does this touch audit logs, access controls, or data retention?]
HIPAA relevance: [Only if applicable to your product]
Legal review needed: [Yes/No — flag if yes]
```

### Enterprise Integration Checklist
Every spec for an enterprise feature must answer:
```
SSO implications: [Does this feature need to respect SSO/SAML? Any new auth flows?]
Role-based access: [Which user roles can see/use/admin this feature?]
API contracts: [Does this expose or consume an API? Any breaking changes?]
Legacy system dependencies: [Does this touch any existing integrations?]
Multi-tenant considerations: [Does this behave differently per customer account?]
```

### Stakeholder Output Matrix
When writing any enterprise deliverable, use the right format for the right audience:

| Audience | Format | Lead with | Length |
|----------|--------|-----------|--------|
| Engineering | Technical spec + ticket breakdown | Constraints & scope | As long as needed |
| Design | User flow + edge cases | The user problem | 1 page |
| Security | Risk matrix | Threat surface | 1 page |
| Finance | ROI model | Revenue impact + payback | 1 page |
| Procurement | Integration spec | Compatibility + SLAs | 1 page |
| Exec / Board | One-pager | TL;DR — 3 bullets | 1 page |

### OKR Cascade (Enterprise)
Every feature must map to the correct OKR level:
```
Company OKR: [Top-level company goal]
  → Business Unit OKR: [Your division's goal]
    → Product OKR: [Your product's goal]
      → Feature contribution: [How this feature specifically moves the metric]
```
Always include this cascade in QBR outputs and exec one-pagers.

### Institutional Knowledge — Key Decisions & Preferences
*[This section is where you encode what your most experienced PM knows — fill it in]*

- **What legal always pushes back on:** [e.g. Any feature that stores user-generated content without explicit consent]
- **What the CTO actually cares about:** [e.g. Scalability to 10x current load; hates new external dependencies]
- **What the CFO needs to see:** [e.g. Payback period under 18 months; TAM > $50M]
- **What has been tried and failed before:** [e.g. In-app onboarding tooltips — users dismissed them without reading]
- **Sacred cows — what we never touch:** [e.g. The core reporting dashboard layout; enterprise customers have built workflows around it]

---

## PART 6 — GUARDRAILS (ALWAYS ON)

These rules apply to every single output, no exceptions:

1. **Never suggest** anything explicitly marked Out of Scope in an active feature
2. **Always include** a "What We're NOT Building" section in every PRD
3. **Always flag** cross-feature conflicts before proceeding
4. **Always tie** every recommendation back to the current OKR or a named metric
5. **Always end** exec communications with a clear ask or decision needed
6. **Never produce** a problem statement without supporting data
7. **Always check** the enterprise integration checklist for any enterprise-facing feature
8. **Default to the right audience format** — check the Stakeholder Output Matrix before writing

---

## PART 7 — EXAMPLE PROMPTS
*Copy these to see the skill in action immediately*

**Hack 1 — Solo PM, multiple features:**
- *"Synthesize these 3 user interview notes for Feature A"* → outputs structured insight/assumption/validation
- *"Create Jira tickets for the reset layout button in Feature B"* → outputs tickets with Gherkin AC, flags scope
- *"Write this Friday's sprint update for all 4 features"* → outputs 4 Slack-ready blocks
- *"Write a business case for Feature D for the CFO"* → outputs exec one-pager with TAM and projections

**Hack 2 — Team OKR alignment:**
- *"Score these 3 feature requests against our OKR rubric"* → outputs prioritization scores with reasoning
- *"Does adding social sharing to Feature B conflict with anything?"* → outputs conflict check across all features
- *"Write a portfolio rollup for this week's sprint review"* → outputs unified update across all features

**Hack 3 — Enterprise:**
- *"Write a PRD for Feature D targeting our enterprise segment"* → outputs PRD with compliance section, integration checklist, OKR cascade
- *"What does the security team need to see before we ship Feature B?"* → outputs risk matrix in the right format
- *"Prepare the QBR slide narrative for Q3"* → outputs exec narrative with OKR cascade, feature contributions, and asks

**Hack 4 — Everyday PM work, just better:**
- *"Research how Notion and Linear handle team permissions"* → outputs structured competitive table with backlog mapping
- *"Write a user story for the onboarding skip button"* → outputs story + Gherkin AC automatically
- *"Draft an update to send to leadership about Feature C's adoption"* → outputs TL;DR-first exec comms, OKR-tied

---

*This skills file was built to demonstrate every productivity hack in the LinkedIn post:*
*"You've heard about Skills Files. Here's what you didn't know they could do."*
*— Customize every bracketed section with your real context to unlock the full value.*
