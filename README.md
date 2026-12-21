<div align="center">
  <img src="profile/assets/hero.jpg" width="100%" alt="Venisha Trivedi, Applied AI and Data Science. Business problems. Practical AI solutions. An illustrated celestial library with system blueprints and an AI workflow." />
  <p><a href="https://venishatrivedi.netlify.app/">Portfolio</a> · <a href="https://www.linkedin.com/in/venisha-trivedi/">LinkedIn</a> · <a href="https://github.com/venisha047-sketch?tab=repositories">Repositories</a></p>
</div>

## Hi, I'm Venisha.

I build applied AI prototypes at the intersection of business, data science and software engineering. My background in data and financial analysis helps me start with the workflow, understand the constraints and decide where AI is actually useful.

I'm finishing my M.S. in Data Science and exploring Applied AI Engineer, AI Solutions Engineer and Forward Deployed Engineer opportunities.

<img src="profile/assets/process.svg" width="100%" alt="My approach: discover the problem and users, design the workflow, build the AI system, evaluate outputs and risks, and measure business value." />

## Explore the AI Build Lab

Select a project card to review its source or documentation. These are personal projects, prototypes and design studies, not claims of production adoption or measured commercial impact.

<table>
<tr>
<td width="50%" valign="top"><a href="https://github.com/venisha047-sketch/ai-use-case-finder"><img src="profile/assets/finder.svg" alt="AI Use Case Finder: Gemini-powered full-stack prototype. Inspect structured responses and validation." width="100%" /></a></td>
<td width="50%" valign="top"><a href="https://github.com/venisha047-sketch/AI-Email-Campaign-Optimizer"><img src="profile/assets/email.svg" alt="Email Campaign Optimizer: API-powered analytics and recommendation prototype with documented mock tests." width="100%" /></a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/venisha047-sketch/smb-ai-architect"><img src="profile/assets/smb.svg" alt="SMB AI Architect: business intake, implementation plan and human oversight." width="100%" /></a></td>
<td width="50%" valign="top"><a href="https://github.com/venisha047-sketch/marketing-department"><img src="profile/assets/agents.svg" alt="Multi-agent Marketing System: documented 26-role orchestration design and QA gate." width="100%" /></a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/venisha047-sketch/implementation-planner"><img src="profile/assets/planner.svg" alt="Implementation Planner: offline deterministic React and TypeScript prototype." width="100%" /></a></td>
<td width="50%" valign="top"><a href="https://github.com/venisha047-sketch/AI-Enablement-Platform"><img src="profile/assets/enablement.svg" alt="AI Enablement Platform: early role-based adoption and pilot evaluation concept." width="100%" /></a></td>
</tr>
</table>

## Under the hood

<details open>
<summary><strong>AI Use Case Finder · structured AI outputs</strong></summary>

- **Problem:** A business team needs to identify realistic AI opportunities and understand implementation requirements.
- **Design:** Next.js app, Gemini API, Zod response validation, Prisma/PostgreSQL storage and a report-generation layer.
- **Inspect:** [Model integration and response handling](https://github.com/venisha047-sketch/ai-use-case-finder/blob/main/src/lib/gemini.ts) · [Architecture and local setup](https://github.com/venisha047-sketch/ai-use-case-finder#readme).
- **Evaluation:** Generated feasibility, impact and ROI estimates are decision-support outputs, not measured outcomes.

</details>

<details>
<summary><strong>Email Campaign Optimizer · analytics, generation and testing</strong></summary>

- **Problem:** Translate historical campaign data into useful content and send-time recommendations.
- **Design:** CSV ingestion, server-side analytics, Gemini generation, persistence and a React interface.
- **Inspect:** [FastAPI application](https://github.com/venisha047-sketch/AI-Email-Campaign-Optimizer/blob/main/backend/main.py) · [Gemini service and caching](https://github.com/venisha047-sketch/AI-Email-Campaign-Optimizer/blob/main/backend/services/claude_service.py) · [Mocked optimization test](https://github.com/venisha047-sketch/AI-Email-Campaign-Optimizer/blob/main/backend/tests/test_optimize.py).
- **Evaluation:** The repository includes test code and sample scenarios. Predicted uplift is not actual campaign performance; test execution status is not asserted here.

</details>

<details>
<summary><strong>SMB AI Architect · practical implementation and human oversight</strong></summary>

- **Problem:** Small teams with limited budgets need a manageable starting point for AI automation.
- **Design:** Structured business intake, reusable prompt, prioritization, implementation plan and guardrails.
- **Inspect:** [System prompt](https://github.com/venisha047-sketch/smb-ai-architect/blob/main/prompts/system.md) · [Example intake](https://github.com/venisha047-sketch/smb-ai-architect/blob/main/examples/01-content-agency.md) · [Repository documentation](https://github.com/venisha047-sketch/smb-ai-architect#readme).
- **Evaluation:** Sample business scenarios demonstrate the planning approach. They are not client deployments.

</details>

<details>
<summary><strong>Multi-agent Marketing System · orchestration design</strong></summary>

- **Problem:** Marketing work needs specialist roles, shared context and consistent quality review.
- **Design:** A documented architecture of 26 agent roles across eight tiers, eight workflows and a mandatory Guard QA stage.
- **Inspect:** [System documentation](https://github.com/venisha047-sketch/marketing-department#readme).
- **Evidence boundary:** The public default branch currently contains documentation; the underlying agent prompt files are not visible there.

</details>

<details>
<summary><strong>Implementation Planner and AI Enablement Platform · planning and adoption</strong></summary>

- [Implementation Planner](https://github.com/venisha047-sketch/implementation-planner): six input questions produce a phased plan. The [generator](https://github.com/venisha047-sketch/implementation-planner/blob/master/src/planner.ts) is deterministic; it does not call a live LLM.
- [AI Enablement Platform](https://github.com/venisha047-sketch/AI-Enablement-Platform): early exploration of role-based workflow recommendations and pilot evaluation.

</details>

## My technical toolkit

<img src="profile/assets/toolkit.svg" width="100%" alt="Technical toolkit: applied AI, application engineering, data and analytics, engineering and evaluation, and business implementation." />

<details>
<summary>Technical skills in text</summary>

| Area | Tools and practices |
| :--- | :--- |
| **Applied AI** | Gemini API, Claude, structured model outputs, prompt design, multi-agent workflows |
| **Application engineering** | Python, TypeScript, FastAPI, Next.js, React |
| **Data and analytics** | SQL, PostgreSQL, Prisma, Supabase, Power BI, Tableau, SAS |
| **Engineering practices** | Input validation, error handling, caching, mock-based testing, documentation |
| **Business implementation** | Requirements analysis, workflow mapping, AI opportunity assessment, human oversight, pilot evaluation |

</details>

## Open-source work

<a href="https://github.com/openai/openai-agents-python/issues/6819"><img src="profile/assets/contribution.svg" width="100%" alt="OpenAI Agents SDK Python issue #6819: closed issue report with a minimal reproduction, schema-validation evidence and workaround. Click to view the report." /></a>

Reported a reproducible mismatch between the schema advertised by `@function_tool` and how a Pydantic `AliasPath` argument reached the handler. The report includes a minimal local reproduction, version details, schema-validation evidence and a workaround. This is a bug report, not a claim of an accepted code contribution.

## What I want to strengthen next

- Build repeatable evaluation sets for model outputs and business workflows.
- Make agent routing, human review and failure behavior easier to inspect.
- Expand automated tests and publish reproducible run instructions and demos.
- Contribute useful issue reports and code improvements to open-source AI tooling.

## Beyond the code

The **AI Universe** is my visual framework for connecting skills, research, projects and experiments. The original website prototype in this repository is preserved; [its development documentation](AI-UNIVERSE-README.md) explains the interactive map and implementation.

If you're building practical AI systems or helping teams adopt them thoughtfully, I'd love to connect.

<p align="center"><a href="https://www.linkedin.com/in/venisha-trivedi/">Connect on LinkedIn</a> · <a href="https://venishatrivedi.netlify.app/">Explore my portfolio</a></p>
