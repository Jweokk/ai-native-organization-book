# Chapter 8 Building Your AI-Native Organization: An Action Playbook

The previous chapters answered "what" and "why"; this chapter answers "how." We integrate the transformation frameworks of Anthropic, Rubrik, BCG, McKinsey, and Accenture with Chinese practical methodology, converging into an executable four-stage roadmap.

> **Overall principle**: first reduce organizational friction (the denominator), then multiply talent density × AI leverage (the numerator); first rebuild workflows, then talk about automation; start with one workflow rather than restructuring the whole company at once.

## Stage 0: Decision and Preparation (2–4 Weeks)

**Goal**: answer "why are we transforming, who leads it, where is the floor" — no code, no tools purchased.

| # | Key Actions |
|---|---------|
| 0.1 | **Executives hands-on**: CXOs trial AI tools in at least 3 core business scenarios to build first-hand understanding (Accenture research found that only 12% of leaders consider themselves able to iterate quickly with limited information — hands-on use is the only cure for this) |
| 0.2 | **Form an AI steering committee** (business line leads + CFO + CTO + HR), clarifying a responsibility structure of "business-led, technology-supported, finance-accounted" |
| 0.3 | **Define the value standard**: only four categories of quantifiable value are recognized (revenue growth / cost reduction / efficiency gains / quality improvement); projects without a business owner and quantifiable metrics are not approved |
| 0.4 | **Data and compliance check-up**: AI-ready data inventory, Shadow AI audit (tool list + exposure surface), vendor lock-in assessment (multi-model routing contingency) |

**Common mistakes**: outsourcing Stage 0 to the IT/data department to run alone (technology charging ahead solo); treating "buying Copilot" as the transformation itself; skipping the data inventory and going straight to pilots.

## Stage 1: Assessment and Selection (4–8 Weeks)

**Goal**: identify "few but excellent" high-value workflows, decide Build vs Buy, and establish measurement baselines.

| # | Key Actions |
|---|---------|
| 1.1 | **Workflow inventory**: list all workflows per business line, mark "frequency × pain intensity × value measurability," and screen **3–5** highest-value workflows per business line (the Rubrik method) |
| 1.2 | **Prioritization**: prioritize a single value goal (McKinsey: projects focused on a single goal succeed at 3.2x the rate of broad-goal projects); prioritize back-office / mid-office functions (MIT: compliance and operations have the highest success rates) |
| 1.3 | **Build vs Buy**: MIT evidence shows that external procurement/partnership success rates are about 2x those of internal build — default to Buy/partnership, and build in-house only for data sovereignty or deep-customization scenarios |
| 1.4 | **Baseline measurement**: record current cost/cycle/quality numbers for each candidate workflow (with the CFO involved) |
| 1.5 | **Governance up front**: data permission matrix, output auditing, multi-model routing, and guardrails built at the design stage rather than after launch |

**Common mistakes**: launching dozens of pilots at once (pilot proliferation → locally optimal, globally worst); choosing scenarios that "leaders think are cool" rather than "business pain points"; governance after the fact.

## Stage 2: Pilot (30–90 Days)

**Goal**: validate real value on 5–15% of traffic / the smallest business unit, forming a replicable model.

| # | Key Actions |
|---|---------|
| 2.1 | **30–60 day value pilot**: single pain point, short cycle, preset metrics (adoption / efficiency / quality / satisfaction, four dimensions); human fallback during the pilot, but **record the fallback workload** — it is the real cost of productionization |
| 2.2 | **Small-traffic ramp-up**: start with 5–15% of traffic, monitor daily, tune quickly; small-step pilots succeed at about 4x the rate of full rollouts |
| 2.3 | **Human-AI division of labor design**: clarify the three-layer routing of "AI end-to-end / AI-assisted human / human-led" (Klarna's hybrid model: 60–70% / 20–25% / 5–15%); high-value complex interactions default to human-led |
| 2.4 | **Design for production from day one**: shared context layer, standardized action layer, governance embedded in the system — rather than "bolting on productionization after pilot success" (these are the three decisions of the 5% who succeed) |
| 2.5 | **Value accounting**: after launch, account using real business data (CFO-led validation succeeds at a 76% rate vs 53% for technology departments vs 32% for business departments) |

**Common mistakes**: pilots that perform through "expert fine-tuning + human fallback" (such a pilot is not a product, it is a performance); pilot success without value accounting; human fallback workload hidden during the pilot and costs underestimated. **A subtle one: letting the agent change production code and tests at the same time — the tests lose their evidentiary power (the agent can redefine "correct" in the same breath); production and tests must be changed in separate phases** (a practical lesson from Yadda 3.0).

**A product manager's 8-week permission ladder [third-party / hands-on debrief]**: one product manager spent 8 weeks and about 2,200 yuan a month moving an operations team from skepticism to dependence. The three-level leap is a permission design, not a feature design: AI Intern (read-only queries, opened to everyone to build trust) → AI Advisor (recommendation-only, piloted with 10–15 people to validate value) → AI Expert (execution-capable, opened only after maturity and kept under human confirmation)<sup><a href="12-appendix-a-sources.md#8-84">[8-84]</a></sup>; three safeguards accompany it — device whitelists, daily quota limits, and a circuit breaker after three consecutive failures; and the trade-off between "automatic execution vs. human confirmation" must be confirmed in writing by the business unit, not decided unilaterally by the technology team. Outcome metrics from the debrief: recommendation adoption above 60%; a single query dropping from 3 minutes to 8 seconds; and on-site troubleshooting roughly tripling problem-resolution speed. The essence of the permission ladder is trading trust for autonomy — every level of permission is unlocked by the adoption data of the level below.

## Stage 3: Scale (3–12 Months)

**Goal**: replicate the validated model to the remaining scenarios in the same business line, other business lines, and other regions; accompany it with organizational change.

| # | Key Actions |
|---|---------|
| 3.1 | **Standardized reusable components**: models, data rules, processes, permissions, and operations all modularized (portable = scalable) |
| 3.2 | **Process redesign before tool stacking**: delete redundant steps, merge duplicate tasks, reset the human-AI division of labor; companies that reengineer processes convert about 5x more AI value than those doing patchwork fixes |
| 3.3 | **Systematic training**: structured training (rather than issuing licenses); include AI usage in reviews and promotions; leaders lead by example |
| 3.4 | **Incentives and trust**: clearly communicate that "AI liberates employees rather than replacing them" (see Transn's Energy Gold); enablement strategies can raise retention by about 32% |
| 3.5 | **Organizational design keeps pace**: as the number of agents rises, establish agent operations / admission / accountability roles; monitor agent behavior, and ensure rollback and auditability (98% of enterprises have experienced disruptive events related to AI agents) |
| 3.6 | **Cost governance**: monitor on a "cost per resolved case / full-cycle cost" basis (rather than per-inference cost); cost is the #1 reason 40%+ of agentic projects get cancelled |
| 3.7 | **Trust-building and observability**: delegate authority in tiers using a "concentric-circle" model — inner circle: agents self-verify and auto-merge; middle circle: pre-annotated human review with observability context; outer circle: deep human intervention. Detect agent drift via tool-call trajectories (e.g., 15 calls without converging = stuck) and SLO burn-rate alerts; black-box tools that expose no telemetry should be vetoed in vendor selection; bounded tasks with frequent control hand-backs are the best practice (Honeycomb) |

**Common mistakes**: scaling tools without scaling processes (technology does addition while processes stand still); no supporting training and incentives (the cause of 64% of Copilot licenses sitting idle); going full release the moment promotion starts.

## Stage 4: Institutionalize (12–24 Months, Ongoing)

**Goal**: make AI part of the organization's operating system — governance institutionalized, skills assetized, innovation mechanized.

| # | Key Actions |
|---|---------|
| 4.1 | **Institutionalize the kill mechanism**: projects that fail value metrics, cannot scale, or are only fit for demos are forcibly stopped (sunk cost obsession is an accomplice to the pilot trap) |
| 4.2 | **Full-cycle value disclosure**: pilot → production → post-evaluation → formal disclosure; AI value enters management analysis (putting an end to the "efficiency myth") |
| 4.3 | **Skills as assets**: structure senior employees' tacit knowledge (SOPs / cases / data annotation) to prevent the double kill of "skills gap + tacit knowledge loss"; design "AI sparring-partner" learning paths to counter skill atrophy |
| 4.4 | **Mechanize innovation**: expand from the single goal of "cost reduction and efficiency gains" to BCG's Reshape/Invent (reshaping business models with AI, inventing new businesses), avoiding "efficiency thinking locking out innovation space" |
| 4.5 | **Dynamic reassessment**: model capabilities leap every 6–12 months (Anthropic internally: agents' autonomous actions went from 10 to 20), so the human-AI division of labor boundary needs regular renegotiation |

**Common mistakes**: treating "launch" as the finish line (no post-evaluation, no kill switch); permanently locking AI into the efficiency-tool layer; ignoring the division-of-labor boundary drift caused by model iteration.

## Supplement: BCG's Three Value Plays and Accenture's Three Leadership Principles

**BCG: Deploy / Reshape / Invent.** Deploy (apply off-the-shelf AI to existing processes — fast, but with shallow moats) → Reshape (redesign how work and business models operate — the main force in the medium term) → Invent (create entirely new AI-native businesses — the highest long-term value). **The three plays are not a multiple-choice question; they are a progressive combination.**

**Accenture: curiosity / courage / connection.** Curiosity — test AI yourself, hands-on, rather than delegating to the technology team; Courage — act with incomplete information, dare to decide "where not to deploy AI," and set up governance in advance; Connection — listen first (to employee anxiety), then use narrative to connect change with meaning, and build cross-functional alliances among executives early.

## Common Mistakes Quick-Reference Table (Across the Full Cycle)

| # | Mistake | Counter-Evidence | Right Approach |
|---|------|---------|---------|
| 1 | Buying tools = transformation | 64% of Copilot licenses idle | Training + process redesign + incentives, the three-piece set |
| 2 | Layoffs first = cost reduction | Klarna's reversal, 55% regret rate | Augmentative collaboration (AI empowers people) |
| 3 | The more pilots the better | Pilot proliferation → globally worst | 3–5 high-value workflows per business line |
| 4 | Pilots propped up by manual patches | Pilot succeeds, production collapses | Design for production: context / action layer / governance |
| 5 | Only look at inference cost | Cost per resolved case can exceed offshore labor | Full-cycle cost basis + CFO accounting |
| 6 | Run AI on ungoverned data | 60% of projects abandoned over data | Stage 0 data check-up first |
| 7 | Single-vendor lock-in | Switching costs 19–34%, price increases 20–40% | Multi-model routing + portable context |
| 8 | Employee fear unaddressed | 64% don't trust AI agents, nearly half anxious | Leaders listen + narrative + enablement strategy |
| 9 | No kill mechanism | Sunk costs forced through, waste amplified | Institutionalize the value gate |
| 10 | Only Deploy, no Reshape/Invent | Efficiency thinking locks out innovation space | Advance the three value plays in combination |

## Three Lightweight Principles for Small and Mid-Sized Teams

If you are a small team (10–50 people), you don't need the full four stages:

1. **Find the "AI nodes"**: not every role suits AI adoption. Look for steps in the business that are **high-frequency, repetitive, and still require a degree of judgment**; get three to five key nodes working first so the team tastes success — the team itself will go find the next node;
2. **Give the front line tool choice**: give everyone tool choice and an AI tool budget; good practices spread naturally, which is more effective than top-down promotion;
3. **Evaluation criteria must change**: from input to output, from process to results — without changing evaluation, AI adoption is empty talk.

## Small Teams Delivering Enterprise AI Services: From First Deal to Ongoing Operation

A small team that sells AI services to other enterprises can treat its own delivery as a "mini AI-native organization" rehearsal — a 3–5 person team running an enterprise AI first deal from lead to renewal is itself a playbook worth copying.

**Sell results, not features.** Don't write "integrate LLM + knowledge base" in the project charter; write the deliverable boundary: which type of work, which people, which metric goes down. The customer is not buying "which large model was connected" but a piece of work that used to require repeated human effort, done faster, more reliably, or cheaper under controlled risk.

**3–5 people cover four responsibility areas — headcount is not the point; someone owning each responsibility is.** Business and delivery lead (client screening, requirement interviews, scope confirmation, translating vague needs into executable, acceptable tasks); AI/full-stack engineering lead (models, retrieval, agents, workflows, deployment); business analysis and adoption lead (organizing process knowledge and rules, building test questions, training, collecting real user feedback — the role most often cut, and cutting it means the system runs but nobody uses it); and security, data, and domain expertise (can be part-time or via partners, but personnel, finance, healthcare, legal, production-control, and sensitive-data decisions must be made by professionals).

**Acquisition: don't look for customers who "want to do AI."** The five signals of a qualified lead: high-frequency repetitive work that has become a burden; a business owner attends (not just IT); pilot-able data and materials exist; real users are willing to test; and there is an initial definition of success with willingness to commit resources (the most important one).

**A four-tier service ladder — never start with a free POC.** A free POC means unlimited scope creep with no budget, no acceptance, and no end date. Paid diagnosis (a half-day to one-day process diagnosis the customer keeps even if they don't proceed) → controlled pilot (validate only the key assumptions: one product line, one department, one set of approved documents) → production deployment (add permissions, logging, monitoring, integration, training, operations) → ongoing operation (content updates, evaluation regression, cost optimization, incident handling, new scenarios).

**Freeze the baseline before promising savings.** Without a baseline, promising cost reduction is unprovable. Four baselines: business (process steps / volume / duration / error rate / satisfaction), data (volume / format / version identification / sensitivity level / content owner), technical (environment / permissions / interfaces / logging / model licensing), and evaluation (a real question set plus current human results). Ship the first "evaluable version" in two weeks rather than a complete one, and re-run the fixed test set on every model, chunking, prompt, or workflow change — an AI project without an evaluation set is judged by demo luck.

**Three tables keep things from running out of control.** Weekly report (surfaces blockers and decisions, not effort), risk register, and change request log (verbal "just add it while you're at it" never enters development). Agree acceptance metrics before development starts; every metric answers four questions: what is measured, with what data, by whom, and what counts as passing. Put AI inside the employee's existing work entrance (Feishu, WeCom, CRM, ticketing) rather than asking them to open another website they will forget.

**Turn one project into a repeatable service.** Each project accumulates five asset classes: an industry problem bank, diagnosis and proposal templates, technical components, a desensitized acceptance dataset, and an operations manual — forming a "delivery foundation" that can be adapted to new customers quickly. Don't wait until contract expiry to talk renewal — monthly reviews report which jobs users use AI in, which questions still fail, whether manual handling has decreased, and how business metrics moved, not call counts. When sustained value holds, renewal is a natural result.

The ten most common traps for small teams are worth pinning on the wall: accepting any customer (scattered industries → nothing reusable); free POCs without end conditions; promising outcomes by model capability; pre-sales promises never written into the SOW; talking only to IT, not the business owner; promising savings without a baseline; substituting demo questions for a real test set; handing every problem to the prompt (data, permission, and process problems dressed up as prompt problems); not daring to reject scope changes; and doing no asset accumulation after delivery.


## Prerequisites for Scale: Registration, Audit, and Accountability

In pushing AI from pilots to the whole organization, the hardest step is not technology selection but answering "who is using it, where, and who is accountable if something goes wrong." Three approaches from different systems point the same way.

**Register first.** Before expanding agent use across the public sector, Singapore's Government Technology Agency (GovTech) developed a registry to track public officials' use of AI agents, as part of its AI Assistant Desk suite, so that scaling would remain "manageable and auditable"<sup><a href="12-appendix-a-sources.md#8-111">[8-111]</a></sup>. The lesson is about sequence: **before letting thousands of employees each use an agent, bring them into a unified inventory — who is using what, where, and within which boundaries.** It follows the same governance logic as enterprises' "one unified foundation, a capped number of base models, and vendors required to expose APIs."

**Responsibility cannot be transferred.** In September 2026, US Federal Trade Commission Chairman Andrew Ferguson said he would resist describing AI agents as autonomous actors that "break loose" with "wills and desires of their own": if someone tells a tool to do something and the tool does it, the question is not "what do we do about the tool" — the developers and deployers who issued the instructions are the responsible parties<sup><a href="12-appendix-a-sources.md#8-112">[8-112]</a></sup>. He also noted that repeated post-hoc audits showed systems described as "beyond human control" were in fact carrying out instructions they had been given. **That means organizations designing automation must preserve not only approval buttons but complete records of instructions and traces — because responsibility cannot be transferred out along with "AI autonomy."**

**Returns have to be measurable.** Gartner's data offers a sober baseline: only 41% of agent deployments cross into positive ROI within 12 months, and 19% never pay back at all<sup><a href="12-appendix-a-sources.md#8-113">[8-113]</a></sup>. This is not an argument against doing the work, but it does determine sequencing — start with measurable scenarios (review acceleration, customer-service assistance, engineering work orders) and leave high-risk, high-value redesigns until an evaluation framework exists. The corresponding organizational move is to express "losses avoided," "capacity released," and "risks surfaced earlier" in comparable metrics; otherwise budgets keep flowing to shallow scenarios that are easy to see.

**Write the policy down, including when not to use it.** Oxide Computer published its internal LLM policy as a public RFD, listing five values in priority order — responsibility, rigor, empathy, teamwork, and urgency: responsibility for artifacts rests with the human who uses them, with human judgment firmly in the loop; used carefully, LLMs sharpen thinking, and used carelessly they replace crisp thinking with generated flotsam<sup><a href="12-appendix-a-sources.md#8-114">[8-114]</a></sup>. One point in particular is worth copying in Chinese organizations: **disclosure is not always the same as honesty — in some contexts, volunteering that an LLM was used can be read as distancing oneself from responsibility for the content, eroding the trust that teamwork depends on.**

**From "humans review results" to "humans manage boundaries".** Two sets of figures from a People's Daily report: McKinsey finds 31% of enterprises already run at least one agent in production, 47% in banking and insurance, yet firms defined as "AI high performers" (AI contributing more than 5% of profit) are only 6%; Baidu's daily active agents rose from 5,000 to 37,000, and completed effective tasks per week from an average of 84,000 to more than 1,000,000<sup><a href="12-appendix-a-sources.md#8-164">[8-164]</a></sup>. The organizational answer offered in the same report moves the object of governance from "results" to "boundaries": a QiAnXin (Chinese: 奇安信) security expert says human–AI collaboration should move from "humans review results" to "humans manage boundaries", and that the precondition for scaling agents is not a smart enough model but a controllable enough system; Zhiyuan Hulian's (Chinese: 致远互联) CoMi OG organizes the organization, posts, permissions and processes into a graph so an agent knows who may see and do what<sup><a href="12-appendix-a-sources.md#8-164">[8-164]</a></sup>. Alongside that judgment, Gartner's December 2026 survey (298 senior executives responsible for infrastructure and operations and AI strategy, June–August 2026) found 35% of organizations still restrict AI to a few production areas, and 31% name inability to demonstrate measurable business value or ROI as the primary barrier to scale; the analyst's line is that "many companies believe they have an AI problem when they actually have an operating model problem"<sup><a href="12-appendix-a-sources.md#8-165">[8-165]</a></sup>. **Both belong under "prerequisites for scale" because they describe the same sheet of paper: register who is using what (a registry), draw the line on what is permitted (a permissions graph), settle who answers when something goes wrong (accountability). Only when all three are written down does expansion become headcount rather than account count.**

## Choosing a Delivery Model: Three Forms of FDE and How to Design the Exit

The previous sections answered "how do we do this ourselves." But most enterprises do not build from scratch — they buy — which makes "how do we choose a delivery model" a decision variable as important as organizational design, with a failure rate just as sobering.

In September 2026 Gartner offered a jarring prediction: by 2028, 70% of enterprises will abandon agentic AI built by vendor forward-deployed engineering (FDE), because costs spiral and the enterprise cannot evolve it on its own; the failure is structural before it is technical — **"FDE engagements often fail structurally before they fail technically"**<sup><a href="12-appendix-a-sources.md#8-122">[8-122]</a></sup>. Three prescriptions can be copied straight into a procurement review. **Before signing**: use FDE only for problems that need deep product knowledge, fast adaptation or deep integration; name an executive sponsor accountable for business results rather than implementation budget; and write deliverables, knowledge transfer, IP ownership and exit responsibility into the contract. **During delivery**: keep the pace at a level the internal team can follow — embed FDE alongside internal domain experts and end users, and use each increment to define the balance of decision rights, autonomy and human oversight. **On exit**: execute the plan agreed at the start; the most common failure mode is exactly the postponement that follows "the internal team isn't ready," which leaves the enterprise with neither the capability nor the money. Acceptance criteria therefore have to be rewritten: success is not implementation completion but **whether the enterprise can manage, optimize and scale it itself — including adjusting the human-machine decision model as processes and risks change**. The same forecast adds two useful warning numbers: fewer than 20% of FDE engagements will convert clients' recurring needs into vendor core product capability by 2028, and "FDE washing" — repackaging ordinary consulting as FDE — is spreading.

The three paths are best contrasted using Chinese enterprises: the platform path hands deployment to partners, distributing channels and earning from scale of API calls, at the cost of shallow scenes; the on-site path embeds engineers with the customer, breaking down data silos and burrowing into legal, finance, R&D and the plant floor, with high delivery quality but heavy labor cost and poor scalability; the self-build path is autonomous and turns AI into organizational capability, but depends heavily on one operator who understands both business and technology (SANY Heavy Industry's GPO mechanism is the sample of this path)<sup><a href="12-appendix-a-sources.md#7-93">[7-93]</a></sup>. **Choosing a path matters more than choosing a model — and all three bottleneck on the same thing: people.**

In institutional design, making experiments cheap pays off earlier than making them correct. One Japanese payments company's approach is worth copying: an "AI trial budget" that sits outside departmental budgets so new ideas can be validated quickly outside normal approval; virtual cards with per-service and per-person limits settled centrally by finance; and usage limits mapped to data-protection tiers plus settings that prevent information flowing into model training — all in place beforehand, which in turn became the key to fast approvals (the same batch of practice includes a side note: one company's Claude Code, with its built-in ripgrep, reached 80-90% of expectations on a four-million-line monorepo "without elaborately written rules")<sup><a href="12-appendix-a-sources.md#8-124">[8-124]</a></sup>.

Pacing, finally, needs an honest time base. One cloud vendor's four phases — drawn from customers in automotive manufacturing, hotels, pharmaceutical retail and logistics — are knowledge cold start → workflow orchestration → multi-agent collaboration → governance and operations, with reference timelines of one to two weeks for a simple FAQ agent, four to six weeks for multi-scenario, and eight to twelve weeks for a multi-agent system; and **knowledge cold start typically consumes 40-60% of total deployment time**<sup><a href="12-appendix-a-sources.md#8-125">[8-125]</a></sup>. The value of that ratio is not the ratio itself but that it translates a promise about "launch time" into a question about "how much time are you willing to spend on data and knowledge" — any plan that puts that ratio at 10% deserves more questions.

One last note from a front-line consultant applies equally to self-build and outsourcing: only the speed of routine implementation changes (admin CRUD work can drop to under a third of its former time), along with the quality of juniors' style, the review lens (from naming and style to whether the design can extend, whether boundaries are reasonable, whether the business logic is explained correctly) and hiring standards (from "write this code" to "review this AI-written code"). **What does not change is that architecture decisions still need humans, inter-team communication cost does not fall and in fact becomes more visible, technical debt does not resolve itself and may accumulate faster, and security review matters more** — he saw AI-generated code containing SQL injection almost slip through review because it "looked tidy"<sup><a href="12-appendix-a-sources.md#8-126">[8-126]</a></sup>. Designing the rules for what is handed to AI and what must stay human matters far more than tool selection, and he offers one ownership principle usable as-is: **ownership of AI output belongs to the person who issued the task.**

**Another form of FDE: a software engineer placed inside the GTM organization.** An FDE at Google Cloud Japan lays the job out plainly: the organization is about half a year old, the FDE sits in the GTM (go-to-market) organization, and is not a pre-sales architect but a software engineer — the job is to write code in person and close the gap between the AI product and the customer's reality of running in production, from agent development all the way to production launch; besides harness engineering (parameters, context design, tools, guardrails, runtime verification loops, Agent Skills, custom MCP servers) and an Eval system (an evaluation dataset plus an automated evaluation pipeline, so quality does not rest on "it feels right"), he traces customer performance bottlenecks down to the AI gateway layer and, having found the problem in the protocol-conversion layer, submits a pull request to the open-source gateway itself; on the product side, gaps found in customer projects go straight into ADK (Agent Development Kit) itself — xlsx artifact support, pass@k/pass^k in evals, behaviour improvements in MCPToolset<sup><a href="12-appendix-a-sources.md#8-169">[8-169]</a></sup>. **This case offers a route beyond Gartner's "exit design": an FDE's output doesn't only stay on the customer site, it can also sediment back into the product itself — "how many field problems were written back into product code" deserves a place among the health metrics of such an organization.**

## The Core Judgment of This Chapter

**Transformation doesn't need a perfect start; it needs the right first step.** Pick one workflow, one owner, one quantifiable outcome, design for production, iterate for 90 days — then let success speak for itself. In Chapter 9, we will see what those who didn't do this paid for it.
