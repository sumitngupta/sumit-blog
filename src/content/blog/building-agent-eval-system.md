---
title: 'Building a Production Eval System for AI Agents'
description: 'How we built a quality measurement system for a 5-agent household AI, drawing on practitioner wisdom from Hamel Husain, Eugene Yan, Braintrust, and applied-llms.org.'
pubDate: 'Apr 07 2026'
---

*How we built a quality measurement system for a 5-agent household AI, drawing on practitioner wisdom from Hamel Husain, Eugene Yan, Braintrust, and applied-llms.org.*

> **Companion document**: There's an [LLM-optimized version of this research](/blog/agent-eval-reference-llm/) designed to be fed as context to Claude, ChatGPT, or any model working on eval systems. Dense, structured, no narrative — just the principles, frameworks, and source citations.

---

## The Problem

We run a household AI system called Archie — a multi-agent setup built on [Mastra](https://mastra.ai) with 5 specialized agents handling DevOps, research, email/calendar, building, and supervision. The agents were running on Claude Sonnet. We wanted to switch 5 of 6 to [Gemma 26B](https://ai.google.dev/gemma) running on local inference (a MacBook Pro M1 Max via Ollama). The remaining agent stays on Claude Haiku because its multi-step tool chains are too complex for current local models.

The immediate question: **how do we know the agents are still good after the switch?**

The deeper question: **how do we build a practice where we can prove agents are getting better over time?**

We had built custom eval infrastructure — an LLM-as-judge harness, a 3-tier model router, golden datasets — but we were missing the continuous production quality loop. We had measurement tools but no measurement practice.

Before writing code, we spent time reading what practitioners who've shipped production eval systems actually recommend. This post documents what we learned and what we built.

---

## The Research: What the Best Practitioners Agree On

We drew from five primary sources. Each brought a different angle, but they converge on the same core principles.

### Sources

| Source | Key Contribution |
|--------|-----------------|
| [Braintrust](https://braintrust.dev/blog/evals-are-the-new-prd) | Flywheel model, maturity stages, aspirational evals |
| [Hamel Husain](https://hamel.dev/blog/posts/evals/) | Domain expert calibration, binary scoring, Critique Shadowing, 6 eval skills |
| [Eugene Yan](https://eugeneyan.com/writing/product-evals/) | AlignEval data-first workflow, LLM judge bias research, task-specific evals |
| [applied-llms.org](https://applied-llms.org) | Intern test, Goodhart's Law, hallucination baselines, assertion-based testing |
| [Langfuse docs](https://langfuse.com/docs/scores/custom) | Score API types, annotation queues, dataset-experiment integration |

### Principle 1: Binary Pass/Fail Over Likert Scales

Every source either states or implies this. Hamel is the strongest advocate: "A binary decision forces everyone to consider what truly matters."

Likert scales (1-5 scores) create ambiguity. Is a 3 acceptable? Different reviewers interpret differently. Binary forces a decision. When you fail something, you write a critique explaining why — and the critique is more valuable than any number.

Our system had 0-5 integer scores from the eval harness and 0-1 floats from Mastra's production scorers. We kept those as health signals but made all quality decisions binary.

### Principle 2: The Domain Expert is the Benevolent Dictator

From Hamel: one person's judgment calibrates the entire system. Not a committee, not a rubric designed by consensus.

Eval criteria drift as you see more data — what you think "good" means on day 1 is different from day 30. That's expected and healthy. But it must be one person's evolving judgment, not averaged across people with different standards.

In our case, that's one person reviewing traces, making pass/fail calls, writing critiques. Those critiques become the few-shot examples that train LLM judges. The judges are calibrated to that person's judgment, not to abstract rubrics.

### Principle 3: Look at the Data (60-80% of Effort)

All sources unanimously agree: most eval effort should be spent reviewing actual agent outputs, not building infrastructure.

Hamel: "The real value of this process is looking at your data and doing careful analysis."

Infrastructure is only valuable insofar as it removes friction from looking at data. If you build a fancy scoring pipeline but never review traces, you've built the wrong thing. The eval workbench is a trace review tool first, a scoring system second.

### Principle 4: Custom Scorers, Not Generic Ones

Hamel, Eugene Yan, Braintrust: "Generic metrics embed someone else's requirements, not yours."

Off-the-shelf metrics (helpfulness, coherence, hallucination) measure what someone else decided matters. One agent's failure mode (poor source synthesis) is completely different from another's (broken tool chains) or another's (wrong API action). A generic "helpfulness" scorer can't distinguish these.

Start with generic scorers for initial signal. As you accumulate critiques, build per-agent binary judges calibrated to the specific failure modes you've observed.

### Principle 5: Guardrails Are Not Evals

Eugene Yan, applied-llms.org: guardrails run synchronously in the request path (fast, cheap, block bad output). Evals run asynchronously post-response (expensive, subjective, feed improvement loops).

Conflating them leads to either slow responses (running expensive judges synchronously) or missed insights (only running cheap checks). They serve different purposes: guardrails prevent harm, evals drive improvement.

### Principle 6: The Flywheel

Braintrust describes this most concretely, but all sources describe the pattern:

```
Production trace → human judgment → becomes eval case → hardens suite
→ automated judge learns from critiques → monitors production
→ surfaces new traces for review → repeat
```

Every production failure is a candidate for your eval suite. Without this loop, your eval suite is frozen in time — it tests what you imagined users would do, not what they actually do.

### Principle 7: Aspirational Evals

From Braintrust: write evals that currently score 10% but become viable when better models arrive.

We kept multi-step chaining evals for our weakest agent even though Gemma fails them today. Tagged as aspirational. When a new model drops or a better GPU arrives, these evals are already written and answer "is this model ready?" without having to think about what to test.

---

## The Biases: What Can Go Wrong with LLM Judges

Eugene Yan's [comprehensive survey](https://eugeneyan.com/writing/llm-evaluators/) of the research literature on LLM evaluators surfaced specific, quantified biases:

| Bias | What Happens | Mitigation |
|------|-------------|------------|
| **Position bias** | Judge prefers whichever response appears first in pairwise comparison. Claude-v1 had ~70% position bias. | Run comparisons twice with swapped order. For binary pass/fail of a single output: doesn't apply. |
| **Verbosity bias** | Judge prefers longer responses. Both Claude and GPT showed >90% preference for verbose output. | Penalize unnecessary verbosity in judge prompt. |
| **Self-enhancement bias** | Models rate their own outputs higher. GPT-4: 10% boost. Claude-v1: 25% boost. | Use a different model family for judging than for generation. We generate with Gemma, judge with GPT-4.1-mini — ideal separation. |
| **Criteria drift** | What "good" means changes as you see more data. | Expected and healthy. Document the evolution. Re-calibrate judges periodically. |

### The Panel Approach (PoLL)

Research finding: an ensemble of three smaller LLMs with majority voting **outperformed GPT-4 alone** as a judge. Also: explicitly instructing GPT-4 "don't overthink" improved its judging performance significantly.

Practical takeaway: if your single judge model isn't reliable enough, try a panel of 2-3 cheap models with majority voting before upgrading to a more expensive judge.

### Hallucination Baselines

From applied-llms.org: "Hallucinations baseline at 5-10% and remain difficult to suppress below 2%, even on straightforward tasks."

Don't set a goal of 0% hallucination. Set a goal of knowing your hallucination rate and monitoring for increases. A 5% rate that stays at 5% is fine. A 5% rate that jumps to 15% after a model swap is the real problem.

---

## The Practice: How We Actually Review Traces

### The Review Session

Based on Hamel's "Critique Shadowing" process and Braintrust's cadence:

1. Open the review workbench
2. Queue shows traces sorted by "interestingness" (see sampling below)
3. For each trace: read the conversation, look at tool calls, read the response
4. Decide: Pass or Fail
5. If Fail: write a one-line critique and tag the failure category
6. Move to the next trace (keyboard: `j` for next, `p` for pass, `f` for fail)
7. After 20-30 traces, stop. Diminishing returns after that per session.

The goal is not to review everything. It's to build a representative sample of judgment that can train an automated judge.

### Smart Trace Sampling

Don't review random traces. Surface traces most likely to reveal problems:

| Priority | Signal | Score |
|----------|--------|-------|
| 1 | New model traces (recently switched to Gemma) | +100 |
| 2 | Tool errors (observations with ERROR level) | +80 |
| 3 | High latency outlier (>2x rolling mean) | +60 |
| 4 | High token usage (>90th percentile) | +50 |
| 5 | Low automated score (<0.5) | +40 |
| 6 | Unreviewed (no human judgment yet) | +20 |

### Writing Good Critiques

The critique becomes a few-shot example for the LLM judge. Good critiques:

- **Name the failure mode**: "Called gmail_search instead of gmail_read for a specific email" not "wrong tool"
- **Explain why it matters**: "This would send the user's email to the wrong recipient"
- **Are specific to the output**: Reference actual content, not abstract principles
- **Are short**: One to two sentences. The judge needs to pattern-match, not read an essay.

### Failure Category Taxonomy

Start broad, refine as you see patterns:

| Category | Description |
|----------|-------------|
| `wrong_tool` | Called the wrong tool for the task |
| `hallucinated_tool` | Invented a tool that doesn't exist |
| `missing_action` | Understood the request but didn't act |
| `wrong_args` | Right tool, wrong arguments |
| `poor_synthesis` | Returned raw data without analysis |
| `tone_mismatch` | Response tone doesn't match agent personality |
| `incomplete_chain` | Started multi-step task but didn't finish |
| `wrong_delegation` | Delegated to the wrong sub-agent |

Don't predefine these exhaustively. Let them emerge from actual failures.

---

## The Architecture: What We Built

### Two Tracks

**Track 1: Infrastructure Safety Net (archie-core)**

Lives in the application code, runs automatically:

- **Per-agent model routing** (`agent-models.ts`): Environment variables control which model each agent uses. `AGENT_MODEL_RUSTY=gemma4:26b`, `AGENT_PROVIDER_RUSTY=openai-compatible`, etc. Falls back to the default model router.
- **Production scoring** (`score-response.ts`): Fires asynchronously after each response. Mastra's prebuilt scorers (hallucination, toxicity, relevance) run on sampled traffic. Scores write to Langfuse.
- **Failure alerting** (`failure-alerter.ts`): Telegram notification when an agent conversation errors out. Throttled to 1 alert per agent per 5 minutes.
- **Quality monitoring** (6-hour cron): Queries Langfuse for rolling 24h averages per agent. Alerts on >15% score drops.

**Track 2: Eval Workbench (baymax-lab)**

A keyboard-driven review UI built into the admin dashboard:

- **Review queue API**: Fetches recent traces from Langfuse, filters out eval harness traces, scores by interestingness, returns the top N with full trace detail.
- **Judgment API**: Writes human pass/fail verdicts to Langfuse as boolean scores with critique comments.
- **Calibration API**: Computes four-box confusion matrix (TP/FP/FN/TN) per automated scorer against human judgments. Reports precision, recall, F1, and Cohen's kappa.
- **Review UI**: Three-panel layout — queue list, trace conversation (chat bubble renderer), judgment panel with keyboard shortcuts.

### Judge Architecture

- **Generation models**: Gemma 26B (5 agents), Claude Haiku (1 agent)
- **Judge model**: GPT-4.1-mini — different model family from generation, which avoids self-enhancement bias. Cheap enough for sampled production traffic.
- **Score storage**: All scores in Langfuse (boolean, numeric, categorical types). Single source of truth, queryable, visible in trace detail.

### Data Flow

```
User message → Agent generates response
                    ↓
          Response sent to user
                    ↓
          scoreResponse() fires (async, sampled)
                    ↓
          Langfuse scores attached to trace
                    ↓
          Review workbench surfaces interesting traces
                    ↓
          Human reviews: pass/fail + critique
                    ↓
          Critiques become few-shot examples for judge
                    ↓
          Updated judge runs on future traces
```

---

## What We Learned Building It

### The Eval Harness Was Scoring Its Own Traces as "Reviewed"

Our eval harness wrote scores named `human-judgment` on traces as part of automated scoring. The review workbench checked for any score named `human-judgment` to determine if a trace had been reviewed. Result: every trace showed as "already reviewed" even though no human had touched it.

Fix: renamed the workbench score to `review-judgment`. Lesson: namespace your scores carefully when multiple systems write to the same data store.

### Most Traces Are Eval Harness Noise

Out of 3,193 Langfuse traces, only ~107 were real agent conversations. The rest were eval harness runs (`eval:sheila:S-10`) and observatory traces (`observe:extract:RUN-3411`). The review queue had to paginate through 15 pages of 100 to find real traces.

Fix: filter by trace name prefix and paginate deeper. Lesson: your eval infrastructure generates more traces than your production traffic, at least early on.

### Mastra's Input Format Surprised the Parser

Mastra stores agent input as a bare array `[{role: "user", content: "..."}]`, not the `{messages: [...]}` format we expected. The trace conversation renderer showed blank inputs until we added `Array.isArray(input)` as the first check.

### "Dynamic" Model Strings Are Useless

After adding per-agent model routing, the `/agents` metadata endpoint showed `model: "dynamic"` for every agent. Not helpful for anyone trying to understand what's actually running. We added `getAgentModelInfo()` to resolve the live model string, but this is easy to forget when model config is environment-driven.

---

## What We Haven't Built Yet

- **Promote-to-eval-suite button**: One-click promotion of a reviewed trace into the golden dataset. Currently manual.
- **Per-agent custom judges**: We have the framework (judge prompt + few-shot from critiques) but need 20+ critiques per agent to build meaningful judges. That requires real traffic.
- **CI quality gates for agent changes**: Level 1 (assertion tests) and Level 2 (golden dataset smoke tests) are designed but not wired into the deploy pipeline.
- **Judge calibration loop**: The calibration API computes metrics, but we haven't closed the loop of iterating on judge prompts based on disagreements.

---

## Sources

| Source | URL |
|--------|-----|
| Braintrust: "Evals are the new PRD" | braintrust.dev/blog/evals-are-the-new-prd |
| Braintrust: "Five hard-learned lessons" | braintrust.dev/blog/five-lessons-evals |
| Braintrust: "I ran an eval. Now what?" | braintrust.dev/blog/after-evals |
| Hamel Husain: "Your AI Product Needs Evals" | hamel.dev/blog/posts/evals/ |
| Hamel Husain: "LLM-as-Judge Complete Guide" | hamel.dev/blog/posts/llm-judge/ |
| Hamel Husain: "Evals FAQ" | hamel.dev/blog/posts/evals-faq/ |
| Hamel Husain: "Selecting Eval Tools" | hamel.dev/blog/posts/eval-tools/ |
| Hamel Husain: "Field Guide to Rapidly Improving AI" | hamel.dev/blog/posts/field-guide/ |
| Hamel Husain: evals-skills (Claude Code skills) | github.com/hamelsmu/evals-skills |
| Eugene Yan: "Product Evals in Three Steps" | eugeneyan.com/writing/product-evals/ |
| Eugene Yan: "LLM-as-Judge Won't Save The Product" | eugeneyan.com/writing/eval-process/ |
| Eugene Yan: "Evaluating LLM-Evaluators" | eugeneyan.com/writing/llm-evaluators/ |
| Eugene Yan: "AlignEval" | eugeneyan.com/writing/aligneval/ |
| Eugene Yan: "Task-Specific Evals" | eugeneyan.com/writing/evals/ |
| Eugene Yan: "LLM Patterns" | eugeneyan.com/writing/llm-patterns/ |
| applied-llms.org | applied-llms.org |
| Langfuse Score API docs | langfuse.com/docs/scores/custom |

---

*This documents a system built for a self-hosted multi-agent AI setup. The principles and patterns apply to any production AI system — the specifics (Mastra, Langfuse, local inference) are implementation details.*
