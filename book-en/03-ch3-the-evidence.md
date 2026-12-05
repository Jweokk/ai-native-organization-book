# Chapter 3: The Evidence — What the Empirical Research Says

The first two chapters were about concepts and cases. This chapter looks only at evidence: what academic research and authoritative institutions' data actually say about AI-native organizations. To avoid "cherry-picking evidence that favors our argument," I will also list the limitations of every study.

## 3.1 HBS's *AI-Native Firms*: The Strongest Firm-Level Evidence

*AI-Native Firms* (HBS Working Paper 26-090, 2026)<sup><a href="12-appendix-a-sources.md#1-29">[1-29]</a></sup>, a working paper by Harvard Business School's Rembrand Koning and INSEAD's Hyunjin Kim and colleagues, is currently the hardest first-hand evidence at the firm level.

**Method**: All 2,891 YC startups from the W20–F24 cohorts (11 batches), plus 41,214 US VC-backed startups from PitchBook<sup><a href="12-appendix-a-sources.md#1-29">[1-29]</a></sup>, linked to micro-level labor data and compared against non-AI startups of the same industry and period.

**Core findings**:

| Dimension | AI-native firms vs. non-AI peers |
|------|--------------------------|
| Team size | **~25% smaller** (YC firms roughly half the size after three years) |
| Share of engineers | ~13 percentage points higher |
| Entry-level employees | ~15% fewer |
| Senior employees | ~20% more |
| Management layers | **Half a level flatter** |
| Managers | ~15% fewer |
| Funding / valuation | Comparable → ~20% more funding per capita, higher valuation per capita |

In one sentence: **AI-native companies are smaller, flatter, more engineer-dense, and more senior, with comparable valuations — and higher output per capita.**<sup><a href="12-appendix-a-sources.md#1-29">[1-29]</a></sup>

The paper's most important theoretical contribution is distinguishing two channels:

- **The process channel**: AI as an internal production tool that changes how employees do their work (agentic coding, AI customer service, automated sales) — this is where most existing research focuses;
- **The product channel**: AI capabilities embedded into the product, so customers generate deliverables directly inside the product — **knowledge work moves out of the internal organization and into the product**, scaling through compute rather than headcount.

**The decisive evidence: the process channel cannot predict smaller organizations.** AI startups are 2.6 times<sup><a href="12-appendix-a-sources.md#1-29">[1-29]</a></sup> more likely than non-AI peers to name ChatGPT/Copilot/Cursor in job postings — but that indicator cannot predict smaller teams. After controlling for the process channel, product-embedded AI remains significantly associated with fewer people and flatter structures.

**The largest differences appear in service businesses**: in service startups such as therapy, tutoring, and telemedicine, AI startups are about 70%<sup><a href="12-appendix-a-sources.md#1-29">[1-29]</a></sup> smaller than non-AI peers. Cases: Gamma (AI presentations; roughly 30 people reached $50 million in annual revenue within two years); FazeShift (an accounts-receivable AI agent; 10 people won dozens of enterprise clients, replacing the AR team at each client).

**A cautious conclusion about the labor market**: every AI-native company is smaller, but total employment need not fall — AI dramatically increases the number of startups (PitchBook's 2024 AI seed funding was about 8 times the 2020 average)<sup><a href="12-appendix-a-sources.md#1-29">[1-29]</a></sup>. Extrapolating from the firm level to the market level requires caution.

**Limitations**: the sample is YC/VC-backed startups, which may not generalize to mature large enterprises; the "AI-native" classification is the researchers' own definition; and the working paper has not been peer-reviewed.

## 3.2 The INSEAD/HBS Field Experiment: Rare Causal Evidence

The randomized controlled trial of 515 startups mentioned in the previous chapter (*Mapping AI into Production*, 2026)<sup><a href="12-appendix-a-sources.md#1-33">[1-33]</a></sup> is the scarcest kind of causal evidence in AI organization research: tools, skills, and budgets were fully equalized, and only the "organizational search space" was changed (the treatment group was shown how AI-native organizations restructure). The result: treatment-group use cases +44%, revenue 1.9x, external funding needs −39.5%.

**The "mapping problem"**: what limits AI gains is not the cost of technology or skills, but the cognitive bottleneck of "discovering where and how AI creates value in your own production process."

**Limitations**: a 10-week short-term experiment; a startup sample; the 1.9x revenue figure is a short-term relative increment with small absolute values (on the order of, say, $40,000).

## 3.3 WEF's *AI-First Operating Models*: A Systematic Framework for Operations

The World Economic Forum's (2026) core proposition: **layering AI on top of operating models designed for the pre-AI world (linear processes, static roles, incremental optimization) is a structural failure.** Global AI investment exceeded $250 billion in 2024, yet in most organizations "AI has not fundamentally changed the way they operate."

Three shifts:

1. **Work and teams: from process management to human–AI collaboration** — early AI-first organizations already have **human-to-AI ratios exceeding 10:1** (1 human : 10+ AI); delegation is a management skill that requires training and certification (the You.com CEO: adoption in mature organizations only really took off after a training-and-certification program was launched);
2. **Workflows: from linear processes to dynamic AI systems** — the Rubrik CEO's implementation path: **"go business line by business line; in each line, find 3–5 workflows that are purely manual or SaaS-plus-human, and define end-to-end AI-driven outcomes"**; the starting question determines everything (Lightspeed: "If we had unlimited intelligence, what would we build?");
3. **Metrics: from process optimization to dynamic value creation** — outcome-oriented, with reliability/accuracy/governance first to build trust.

Key judgment: **competitive advantage comes from orchestration, not experimentation.** Successful leaders treat capability, process, outcome, and business-model redesign as a single integrated evolution.

## 3.4 Tencent Research Institute's *AI-Native Work Report*: A Complete Framework from a Chinese Perspective

Tencent Research Institute (Chinese: 腾讯研究院) published a 40,000-character report in May 2026, with lead authors Si Xiao, Yuan Xiaohui, and Yu Yi (Chinese: 司晓、袁晓辉、余一). The most widely circulated part is its **competitiveness formula**:

> **Organizational competitiveness = talent density × AI leverage ÷ organizational friction**

If the numerator doubles but the denominator stays fixed, the net effect is discounted; **halving the denominator is equivalent to doubling the numerator** — reducing organizational friction (waiting/approvals/alignment/information decay) is usually easier to move than piling on talent.

The report defines four structural characteristics of the "Super-Individual" (all required):

1. **An AI-first workflow**: AI is the default starting point — "I let AI run first, then judge and correct on top of its output";
2. **An order-of-magnitude leap in capability boundaries**: 10x+ output; one person runs the full chain from idea to delivery;
3. **Extreme proactivity**: doesn't wait for organizational assignment; a natural boundary explorer;
4. **Influence spillover** (the key threshold for identifying Super-Individuals): **efficient individuals only make themselves faster; Super-Individuals make the team faster.**

It also outlines four emergence paths (bottom-up spontaneity / organizational selection and cultivation / atmosphere creation / founder-driven), three team forms (node-radiation / network collaboration / AI-hub), and one harsh judgment about the capability reshuffle: **AI is an accelerator of divergence, not an equalizer — only those who were already excellent become more excellent, and the gap widens.**

**We must emphasize the report's sample bias** (this is the knowledge base's systematic critique of the report): roughly 80% of its cases come from information-intensive, digital-native industries with fewer than 500 employees, with zero coverage of physical-world industries (manufacturing lines / medical clinical settings / logistics). The evidence in the report supports only this: **in information-intensive, small-team, digital-native industries, AI-native organizations can dramatically accelerate.** Before applying it to physical industries or large organizations, ask first: is this industry's bottleneck information processing, or the physical world?

## 3.5 Large-Sample Data from Authoritative Institutions

**McKinsey, *State of AI 2025* (November 2025)**: 88% of organizations regularly use AI<sup><a href="12-appendix-a-sources.md#1-03">[1-03]</a></sup> in at least **one business function** (78% last year); but about two-thirds are still in the experiment/pilot stage and only about one-third have begun scaling; only 39% attribute any degree of EBIT impact to AI, and most of them say the contribution is under 5%; "AI high performers" (EBIT impact ≥5%) account for only about 6%<sup><a href="12-appendix-a-sources.md#1-03">[1-03]</a></sup>. **Many companies use AI; very few make money from it.**

**BCG's *AI at Work* series**: a clear leadership–frontline gap — more than three-quarters of leaders use GenAI multiple times a week, while frequent frontline use stalled at 51%<sup><a href="12-appendix-a-sources.md#1-04">[1-04]</a></sup> in 2025 before jumping to 74%<sup><a href="12-appendix-a-sources.md#1-06">[1-06]</a></sup> in 2026 (+23 percentage points). Half of companies are moving from "Deploy" to "Reshape" (redesigning workflows).

**Microsoft's *Work Trend Index***: in 2024, 75% of knowledge workers already used AI<sup><a href="12-appendix-a-sources.md#1-13">[1-13]</a></sup>; in 2025 it introduced the "Frontier Firm" concept<sup><a href="12-appendix-a-sources.md#1-14">[1-14]</a></sup> (about 9.3% of surveyed leaders) — 71% of frontier-firm leaders say their company is "thriving," versus only 39% of employees globally; the most important finding of 2026: **organizational factors (culture, manager support, talent practices) contribute twice as much to AI impact as individual effort** (based on a permutation-importance analysis of 29 factors, R² ≈ 0.68–0.69).

**Stanford HAI's *AI Index 2025***: in 2024, 78% of organizations reported using AI<sup><a href="12-appendix-a-sources.md#1-16">[1-16]</a></sup> (55% in 2023).

**IMF**: AI will affect about 40% of jobs globally; roughly 60% in advanced economies, 40% in emerging markets, and 26%<sup><a href="12-appendix-a-sources.md#1-20">[1-20]</a></sup> in low-income countries — note that these are "exposure" estimates, not unemployment forecasts, and about half of exposed jobs may be augmented rather than replaced.

**WEF's *Future of Jobs 2025***: by 2030, job disruption will equal 22% of current jobs: 170 million created, 92 million eliminated, a net gain of 78 million<sup><a href="12-appendix-a-sources.md#1-27">[1-27]</a></sup>; 77% of employers plan to upskill their workforce, and 41% plan to reduce headcount because of AI automation — expectations, not facts.

**JetBrains' *2026 Developer Ecosystem Survey* (August 2026; 15,000+ professional developers)**: the adoption curve of AI coding agents is the hardest leading indicator on the engineering side — 90% of professional developers use AI coding agents weekly and 68% daily; Claude Code's workplace adoption rose from 18% in January to 39% (47% in the US), and 31% of developers use it as their only primary tool; GitHub Copilot fell from 29% to 21% and lost the top spot, while OpenAI Codex climbed from 3% to 16%<sup><a href="12-appendix-a-sources.md#1-36">[1-36]</a></sup>. Tool rankings change, but the pattern does not: the adoption curve always arrives first where output is most measurable and feedback loops are shortest — the order in which AI penetrates an organization is the order of value measurability.

**UK Department for Business and Trade Copilot pilot (officially published)**: 1,000 licenses were rolled out over three months, producing an average of just 1.14 Copilot actions per user per day. PowerPoint decks came out 7 minutes faster (18 down to 11 minutes) but at half the quality score; Excel analysis was actually completed more slowly and at lower quality; email time savings were, in its own words, "extremely small." The official conclusion, verbatim: **"We did not find robust evidence to suggest that time savings are leading to improved productivity." And yet 72% of users said they were satisfied or very satisfied**<sup><a href="12-appendix-a-sources.md#8-89">[8-89]</a></sup> — satisfaction decoupled from output, the cleanest controlled demonstration that individual gains do not equal organizational gains.

**Faros AI telemetry across 22,000 developers (2025)**: after AI adoption, individual throughput did rise, but in the same period median time in PR review increased by 441%, bugs per developer rose 54%, and incidents per PR rose 242%<sup><a href="12-appendix-a-sources.md#8-90">[8-90]</a></sup>. McKinsey's comparison is blunter: when developers do not adequately verify AI-generated code, bug density in those projects runs 23% higher than in projects where human oversight is maintained<sup><a href="12-appendix-a-sources.md#8-90">[8-90]</a></sup>. **Output went up, system quality went down — teams watching only speed metrics never see it.**

**NBER Working Paper w35559, "Replaceable but Employed" (Joshua Gans, 2026)**: automation can harm workers without displacing them. In the model, workers value both producing useful outcomes and the meaning that comes from the outcome depending on their own contribution; a credible machine substitute erodes the second source even if the firm keeps the worker. With fully adjusting wages the meaning loss is capitalized into compensation; with incomplete adjustment the worker bears part of it. And a "meaning externality" makes automation more likely, so profitable development can be socially harmful<sup><a href="12-appendix-a-sources.md#1-37">[1-37]</a></sup>. **The conclusion in one line: automation can reduce the value of work before it eliminates the job.**
**iResearch (Chinese: 艾瑞咨询), *Enterprise AI Agent Adoption: From "Shallow Prosperity" to a Value Loop* (August 2026, via 36Kr)**: in Q1 2026, AI adoption among large and mid-sized Chinese enterprises reached 90.9%, with 81.3% adoption for next-generation AI — yet 67.3% of companies remain at L1 (exploratory/pilot), 24.0% at L2 (localized enablement), and only 9.1% have reached L3 (systematic optimization), with L4 and L5 at zero. Project composition is even more telling: general-assistance scenarios account for 83.7% of enterprise agent projects against just 16.3% for deep professional scenarios, and roughly 30-40% of enterprise agent projects may stall or be shut down within 18 months because the expected ROI never materializes<sup><a href="12-appendix-a-sources.md#1-39">[1-39]</a></sup>. The value of the dataset is that it splits "adoption" and "maturity" into two separate rulers: **adoption measures what the organization bought; maturity measures what the organization changed — for large Chinese enterprises in 2026 the former is near saturation while the latter is still under one in ten.**


**Two sets of figures from the CAC and KPMG pull "adoption" and "return" apart:** an article on the Cyberspace Administration of China's site reports the scale — enterprise agent adoption rose from 17.3% at the end of 2024 to 40.3% in the first half of 2026, monthly active users of domestic AI-native applications reached 499 million, up 85.4% year over year, and on the institutional side three ministries issued implementation guidelines naming 19 typical scenarios, with seven national standards in place<sup><a href="12-appendix-a-sources.md#1-49">[1-49]</a></sup>. The same article cites KPMG's 2026 Global Technology Report for the other half: 88% of enterprises have integrated agents into their systems, but only 24% can show a return on investment. **Together the two make the contrast most worth remembering this year — adoption is no longer the threshold; return is. And the distribution of return follows the depth of organizational change.**

## 3.6 A Warning on Data Use (This Book's Citation Discipline)

Putting all the numbers above together, there are five citation disciplines:

1. **Definitions come first**: the "95% failure rate" (MIT, zero organizational return), "30% abandoned" (Gartner, after PoC), and "88% adoption" (McKinsey, at least one function) are not contradictory — they are three different denominators;
2. **Report conclusions vs. media retelling**: media retelling often distorts (e.g., Fortune reported the MIT report's sample as 150 interviews/350 questionnaires, while the report actually covered 52 organizations/153 executives)<sup><a href="12-appendix-a-sources.md#1-02">[1-02]</a></sup>; this book always follows the original report;
3. **Forecasts vs. facts**: most of the Gartner/Forrester/WEF numbers are forward-looking forecasts or employer expectations, not events that have already happened;
4. **Sample bias**: McKinsey/WTI/BCG skew toward white-collar workers, large enterprises, and self-selected survey participants; every "global" claim must be checked against the original sampling scope;
5. **Conflicts of interest**: Microsoft, BCG, and McKinsey all sell AI products/consulting to enterprises — keep their positions in mind when citing their conclusions.

## 3.7 Bounded Autonomy and Occupation-Level Exposure: Two Cross-Cutting Studies

The previous sections cover evidence at the company and operations level. Two cross-cutting studies published in the second half of 2026 fill in two cells that had been empty: one answers "what actually runs in production," the other "who is actually affected."

**The first is a retrospective on 150 production-grade agents.** The Brief Script team collected 392 public records and froze 150 qualifying deployments across 119 organizations (evidence cutoff 2026-09-02), then classified them by degree of autonomy. The central finding is that *bounded* autonomy, not full autonomy, is the center of gravity: 57/150 (38.0%) are autonomous actors with explicit boundaries, rising to 49.3% when the tier above is included; among the samples with the strongest evidence, 91.2% report quantified outcomes, 94.7% clear a "moderate or strong" evidence threshold, and the average evidence score is 76.6/100<sup><a href="12-appendix-a-sources.md#1-40">[1-40]</a></sup>. The other side matters just as much: first-order ROI mostly stays at the operational level — 71 cases report time or cycle effects and 50 report productivity or throughput, while only 22 disclose cost or financial impact and 10 disclose revenue; software-engineering deployments are unusually measurable (13 cases, all reporting quantified outcomes, 69.2% at high-autonomy tiers), whereas payments and treasury deployments are technically real but economically under-measured (19 cases, only 15.8% reporting quantified results). In other words, **the industry is currently best at proving that time was saved and worst at proving what the saved time is worth** — the mirror image of this book's recurring point in Chapter 5 that efficiency gains are not delivery gains.

**The second study breaks "AI impact" down from industry to occupation.** Research from the Washington Center for Equitable Growth (C. Combemale et al.) shows wide variation in generative-AI exposure across occupations within US logistics: cognitive-routine roles are the most exposed, while jobs requiring physical work and situational judgment are far less exposed<sup><a href="12-appendix-a-sources.md#1-41">[1-41]</a></sup>. The direct implication is that industry-level claims such as "logistics will be hit by AI" do not survive at the occupation level — what actually needs re-laying-out are desk-based functions such as dispatch, documentation, billing and customer service. Organizationally, the transformation cost lands first on two very different groups inside the same company: one group's job definitions have to be rewritten, the other's way of collaborating has to change alongside automated equipment and intelligent scheduling. This is the same mechanism seen from two angles as the skills gap in Chapter 6 and the "where do industries get stuck" analysis in Chapter 10.

## 3.8 What Actually Runs in Production: Automation Under Constraint

Section 3.7 used a public-record audit; this section adds a second measurement basis — practitioner self-report plus in-depth enterprise cases.

**UC Berkeley's *Measuring Agents in Production* takes a full reading of agents in production.** It covers 306 practitioners, 20 enterprise deployments and 26 industries. The motives are thoroughly practical: 73% name "increase productivity" as the primary goal, 63.6% want to cut manual hours and 50% want to automate routine labor; benefits that are hard to quantify rank far behind — risk avoidance at 12.1% and faster incident response at 18.2%. By industry, financial services and banking lead at 39.1%, followed by technology (24.6%) and enterprise services (23.2%)<sup><a href="12-appendix-a-sources.md#1-42">[1-42]</a></sup>.

**Almost all of these systems play assistant to a person, not decision-maker for a system.** 92.5% of agents serve human users directly, 52.2% of them internal employees; only 7.5% serve other software systems, so fully automatic agent-to-agent interaction remains distant. Latency is not the binding constraint either: 66% of systems tolerate minute-level or longer response times — against the hours or days a human needs for the same task, minutes are still an order-of-magnitude gain, so teams spend their effort on output quality and reliability rather than sacrificing capability for low latency.

**The engineering choices at production grade are far more conservative than the academic narrative.** Among the 20 deep cases, 85% use closed-source models; 70% do no weight fine-tuning at all, 78% build prompts manually (or with AI assistance), and 12% of prompts exceed 10,000 tokens; in the survey 60% said they were willing to use third-party frameworks, yet 85% of actual teams built their own and called model APIs directly, citing full control and less dependency bloat. Autonomy is strictly step-limited: 68% of systems run no more than 10 steps before human intervention, 47% fewer than 5; 80% use a predefined static workflow in which the agent may decide inside the process but cannot invent new steps. Evaluation is equally plain: 75% of teams use no public benchmarks at all because their business is too specific, and the rest build their own sets; 74.2% rely on human-in-the-loop validation, and 51.6% use an LLM as judge but all of them add human spot checks. The top challenge is reliability (37.9%), far ahead of compliance (17.2%) and governance (3.4%)<sup><a href="12-appendix-a-sources.md#1-42">[1-42]</a></sup>.

**Together the two bodies of evidence falsify the "fully autonomous agent" narrative twice over.** What runs in production is automation constrained on four sides: environment, step count, permissions and a human signature. The reliability problem is not solved by a stronger model but by shrinking the radius within which the agent can err. Organizationally, that shifts the point of capability building away from "pick the strongest model" toward four replicable constraint designs: separating write operations from read operations, sandboxing first, inserting an abstraction layer between the agent and production tools that exposes only the necessary capabilities, and governing the boundaries of inherited access rights.

## 3.9 Two New Pieces of Evidence: The 37% That Shows Up in the Accounts, and the Gap Between Writing Code and Shipping It

**CAICT has supplied a test anyone can run on the spot.** In October 2026 the China Academy of Information and Communications Technology's AI Research Institute published *AI Native (Report 1.0): An Enterprise AI-Native Transformation Framework and Practices*, which compresses "is this AI-native?" into one question: if you take the AI out, can the core business process still run?<sup><a href="12-appendix-a-sources.md#1-47">[1-47]</a></sup> The same report gives the official version of the gap this book keeps returning to: about 80% of enterprises acknowledge AI's productivity gains, but only 37% have actually booked enterprise-level financial returns. Most are still "stacking AI on top of existing processes," and the pain is not model capability but the missing redesign of organization, process, data and governance — "a powerful engine with gears that do not mesh"<sup><a href="12-appendix-a-sources.md#1-47">[1-47]</a></sup>. **Put the two numbers side by side and the story is complete: 80% believe, under 40% bank it, and the half that disappears in between is organizational redesign. This is the empirical basis for separating "band-aid AI" from "AI-native DNA" in this book — not for rhetorical symmetry, but because the two approaches genuinely land in different parts of the distribution.**

**The gap between code output and shipped results now has a decimal point.** NBER Working Paper 35275, drawing on more than 500,000 GitHub developers, finds that autonomous coding agents lifted commits by roughly 240% while actual releases rose only about 30%<sup><a href="12-appendix-a-sources.md#1-48">[1-48]</a></sup>. A team from UC Irvine and Microsoft Research interviewed 30 engineers, managers and product managers and named the gap "systemic conversion strain": the cost of generating code fell, the cost of getting it to a user barely moved, and expectations were raised against the former — review, testing, integration and release did not scale with it, so the extra output piled up in the middle<sup><a href="12-appendix-a-sources.md#1-48">[1-48]</a></sup>. The same body of work contains a comparison worth remembering: code-review agents' detection of known defects in real pull requests rose from 47.7% in February 2026 to 71.9% in July, while agent plus human review reached 82.1% — the two catch different bugs, humans being stronger on maintainability and agents on severity and reliability, which is why lights-off review only fits narrowly scoped, low-consequence changes<sup><a href="12-appendix-a-sources.md#1-48">[1-48]</a></sup>. **For organizational design the implication is direct: moving budget from "generation" to "verification and delivery" explains differences in delivery speed better than swapping in another generation of models.**

## 3.10 The Core Judgment of This Chapter

The evidence chain is complete: HBS shows AI-native companies are **smaller, flatter, and higher-output per capita**<sup><a href="12-appendix-a-sources.md#1-29">[1-29]</a></sup> (driven by the product channel, not the process channel); INSEAD/HBS shows that **organizational knowledge itself produces causal revenue differences**<sup><a href="12-appendix-a-sources.md#1-33">[1-33]</a></sup>; WEF shows that **operating models must be redesigned around AI**; Tencent shows that **competitiveness comes from talent density × AI leverage ÷ organizational friction**; McKinsey/BCG/Microsoft show that **a huge gap exists between tool adoption and organizational returns**.

**The evidence points exactly where Chapter 1 concluded: models are no longer scarce — what's scarce is organizations redesigned around AI.** In the next chapter, we look at what the inside of such an organization looks like.
