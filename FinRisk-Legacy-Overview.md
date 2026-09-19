# FinRisk — Evidence-Grounded Financial Risk Intelligence

_This page documents an earlier stage of FinRisk. For the current architecture and project overview, see **FinRisk Overview**._

> **A student-led, AI-assisted project exploring a simple question: how can AI participate in financial-risk analysis without being blindly trusted?**

FinRisk is a financial-risk analysis and management research prototype that combines deterministic financial computation, traditional financial models, expert rules, constrained LLM reasoning, evidence verification, and auditable decision logic.

The project did not begin with the goal of building the largest possible AI system. It began with a much simpler idea: **could an Agent read a company’s annual report and help identify financial risk?**

At first, the most obvious architecture seemed straightforward:

```text
Annual Report
      ↓
     LLM
      ↓
Risk Analysis
```

But the more I developed the idea, the more I realised that this architecture had a fundamental problem.

An LLM may be very good at understanding management commentary, risk disclosures and complex financial language. However, financial-risk analysis also depends on tasks where approximate reasoning is not enough: financial values must be correct, units and fiscal periods must match, ratios must be reproducible, models must be applied appropriately, and important conclusions must be supported by identifiable evidence.

This changed the direction of the entire project.

Instead of asking:

> **How can I make an LLM do more financial analysis?**

I began asking:

> **Which parts of financial analysis should not be trusted to an LLM at all?**

That question became the foundation of FinRisk.

---

## The Core Idea

The current architecture follows one principle:

> **Use deterministic systems where correctness can be checked, use LLMs where genuine semantic understanding is needed, and require important conclusions to remain connected to evidence.**

In practice, this means:

- financial values are handled by structured extraction and normalization;
- ratios and financial calculations are performed by deterministic code;
- traditional financial models are implemented explicitly;
- interpretable financial-risk patterns are handled through versioned expert rules;
- the LLM is mainly used for narrative interpretation;
- narrative claims are checked against their source;
- conflicting numeric and narrative evidence is identified;
- risk, confidence and evidence coverage are kept separate;
- insufficient evidence can lead to review or abstention rather than forced certainty.

The aim is therefore not to create the most autonomous Agent possible.

The aim is to create a system where the boundaries of AI reasoning are clear enough that the result can still be **questioned, reproduced and audited**.

---

## Why FinRisk Is Not Just a Financial Chatbot

A normal financial chatbot may read a report and generate a convincing explanation.

FinRisk tries to answer a harder question:

> **Why should I trust this explanation?**

A useful financial-risk system should be able to show a reasoning path such as:

```text
Annual Report / XBRL
        ↓
Verified Financial Facts
        ↓
Ratios / Trends / Models / Rules
        ↓
Risk Signals
        ↓
Cross-Source Consistency Check
        ↓
Risk Assessment
        ↓
Evidence Path
```

This means that the final risk result is not treated as the only product.

The **evidence path behind the result** is also part of the product.

This idea gradually became one of the most important design principles of the project.

---

## Three-Layer Architecture

As FinRisk became more complex, I reorganised it into three main layers:

```text
             User
               │
               ▼
       Interface Layer
               │
               ▼
    Agent Reasoning Layer
               │
               ▼
       Tool / Code Layer
               │
               ▼
      Verified Evidence
               │
               ▼
   PASS / FLAG / REVIEW / ABSTAIN
```

### 1. Interface Layer

The Interface Layer is responsible for how an analyst sees and interacts with the system.

It presents information such as:

- company and portfolio information;
- risk cases;
- risk drivers;
- supporting evidence;
- scenarios;
- governance information;
- audit history.

A key design decision is that the interface should **display reasoning, not perform the core financial reasoning itself**.

This keeps presentation logic separate from analytical logic.

---

### 2. Agent Reasoning Layer

The Agent Layer coordinates the analysis.

Its role is not simply to “ask an LLM what it thinks”.

Instead, it coordinates structured analytical tools, checks whether enough evidence exists, compares different signals, detects contradictions, reflects on missing information, and determines whether the result is sufficiently supported.

The current architecture therefore uses **bounded agency** rather than unrestricted autonomy.

This led me to an important conclusion:

> **In a high-stakes system, greater autonomy is not automatically better.**

A system that knows when to stop, request review or admit insufficient evidence may be more useful than one that always produces an answer.

---

### 3. Tool / Code Layer

The Tool / Code Layer performs operations that should be reproducible.

These include:

- financial-data extraction;
- XBRL processing;
- normalization;
- financial ratios;
- multi-period trend analysis;
- traditional financial models;
- expert rules;
- evidence verification;
- contradiction detection;
- risk aggregation;
- scenario calculations;
- audit and replay logic.

The purpose of this layer is simple:

> **If a calculation can be performed deterministically, there is usually no reason to ask an LLM to guess it.**

---

## Financial Reasoning

FinRisk does not depend on one single model or one single score.

The system combines several types of financial evidence.

Traditional models currently include:

- **Altman Z-Score** — financial-distress screening;
- **Beneish M-Score** — earnings-manipulation risk screening;
- **Piotroski F-Score** — financial-strength signals;
- **Ohlson O-Score** — another perspective on financial distress.

The system also uses financial ratios, historical trends and a versioned expert-rule engine.

While developing this part of the system, I realised that simply implementing a formula is not enough.

For example:

> **A model producing a number does not mean that the model is appropriate for the company being analysed.**

Model applicability therefore matters as much as model output.

This is an example of how FinRisk gradually moved from simply “calculating more indicators” toward asking whether those indicators are actually meaningful.

---

## The Role of the LLM

The LLM is intentionally given a narrower role than in many AI applications.

Its main purpose is semantic interpretation.

For example, a company may write:

> “Management expects existing liquidity resources to remain sufficient.”

An LLM is useful for understanding that this is a positive statement about liquidity.

But FinRisk does not automatically accept the statement as financial truth.

The system can compare it with independently calculated evidence such as:

```text
Management:
"Liquidity remains strong."

            VS

Financial Evidence:
Cash declining
Current ratio weakening
Short-term debt increasing
Operating cash flow deteriorating
```

This created another major idea in the project:

> **Narrative–numeric consistency analysis**

Instead of only asking what management says, FinRisk asks:

> **Does what management says agree with what the financial evidence shows?**

This turns the project from a document summarisation system into a cross-source reasoning system.

---

## Risk Is Not Confidence

Another major design decision was separating **risk** from **confidence**.

Consider two results:

```text
Risk: 80
Confidence: 0.90
```

and:

```text
Risk: 80
Confidence: 0.35
```

They should clearly not mean the same thing.

The first suggests that strong evidence supports a high-risk assessment.

The second suggests that the available evidence appears concerning, but the assessment itself is uncertain.

FinRisk therefore separates concepts such as:

- risk severity;
- confidence;
- evidence coverage;
- disagreement between signals.

This also means that the FinRisk score should not be interpreted as a literal probability of bankruptcy.

The broader idea is:

> **A system should not express more certainty than its evidence allows.**

---

## Missing Evidence Is Also Information

One of the simplest ideas in the project became one of the most important:

> **Missing is not zero.**

If debt information is unavailable, the system must not silently interpret that as zero debt.

If narrative evidence cannot be verified, the system should not act as though the claim has been proven.

If too much information is missing, forcing a precise risk score can create false confidence.

This is why FinRisk includes failure-aware states such as:

- `REVIEW`
- `ABSTAIN`

I gradually came to see this not as a weakness of the Agent, but as part of responsible system design.

> **The ability to refuse an unsupported conclusion is itself a useful capability.**

---

## How the Project Evolved

FinRisk did not appear in its current form at once.

Its architecture developed through a sequence of problems.

### Stage 1 — Can an Agent analyse a financial report?

The original goal was mainly functional: create a system capable of combining company financial information with AI-based interpretation.

### Stage 2 — Where did the conclusion come from?

Once the basic workflow existed, evidence became the next problem.

A convincing answer was not enough if the system could not explain which financial facts or passages supported it.

This led to stronger provenance and evidence verification.

### Stage 3 — Does a more complex architecture actually perform better?

The project then moved toward research evaluation.

I introduced baseline comparisons, robustness testing and ablation-style experiments.

This changed the project from:

> **Can I build it?**

to:

> **Does the architecture actually help?**

### Stage 4 — Which component should be responsible for which task?

As the codebase became larger, I realised that interface logic, Agent reasoning and deterministic financial computation should not be mixed together.

This led to the current three-layer architecture:

```text
Interface
    ↓
Agent Reasoning
    ↓
Tool / Code
```

### Stage 5 — What would happen in a real organisation?

The next question was no longer only about analysis accuracy.

If such a system were ever used in a real company, it would also need:

- audit trails;
- human review;
- versioned policies;
- role-based permissions;
- immutable analysis snapshots;
- deterministic replay;
- model lifecycle controls.

These features do not mean that FinRisk is already a production enterprise system.

Instead, they explore another question:

> **What conditions would be necessary before AI-assisted risk analysis could responsibly enter a real organisational workflow?**

### Stage 6 — Risk is not only a state; it is also a trajectory

The current direction is moving beyond a single static risk score.

A company may currently have moderate risk but be deteriorating rapidly.

Another company may have relatively high risk but be recovering.

This means future versions increasingly need to distinguish:

```text
Current Risk
     +
Risk Trajectory
     +
Evidence Strength
     +
Signal Disagreement
     ↓
Decision
```

This idea of **temporal risk intelligence** is becoming an important direction for the project.

---

## A Result That Changed My Thinking

One of the most useful results in the project was actually a negative result.

In the current small public benchmark, the more complex **Full Hybrid** system did not outperform the simpler **Ratios Only** baseline.

The benchmark is still too small to support general statistical conclusions.

However, I deliberately kept this result rather than hiding it.

It forced me to question an assumption that had influenced some of the earlier development:

> **More components do not automatically create a better system.**

A hybrid architecture can introduce new problems:

- correlated signals may be counted multiple times;
- manually designed fusion weights may be poorly calibrated;
- narrative reasoning may introduce noise;
- different industries may require different thresholds;
- safer abstention may reduce apparent benchmark performance.

This changed how I think about the next stage of the project.

The priority is no longer:

> **Add more features.**

It is:

> **Determine which features actually improve the system and under what conditions.**

A principle that now guides FinRisk is:

> **Complexity must earn its place through evidence.**

---

## My Role in FinRisk

FinRisk is a **student-led, AI-assisted project**.

I initiated the project and have driven its main conceptual direction.

My role has focused on the questions and decisions that shape the system, including:

- identifying the original problem;
- defining the purpose of the project;
- deciding what should and should not be delegated to an LLM;
- developing the evidence-first philosophy;
- defining the three-layer architecture;
- separating risk from confidence and evidence coverage;
- developing the narrative–numeric consistency idea;
- deciding that the system should support review and abstention;
- pushing the project toward reproducibility and auditability;
- analysing experimental results;
- identifying weaknesses in earlier designs;
- deciding what each major iteration should attempt to solve;
- moving the project toward temporal and enterprise-oriented risk intelligence.

The development process I have followed is roughly:

```text
Problem
   ↓
Question
   ↓
Design Idea
   ↓
Architecture
   ↓
Implementation Requirements
   ↓
Implementation
   ↓
Testing
   ↓
Experiment
   ↓
Failure / Observation
   ↓
Next Design Decision
```

For me, ownership of the project therefore does not simply mean manually typing every line of source code.

The more important responsibility is deciding:

> **What problem are we actually solving, why should the system be designed this way, how should we test it, and what should change when the result does not support the original idea?**

---

## How Codex Was Used

OpenAI Codex has been used as an important implementation and software-engineering tool throughout the project.

My typical workflow is:

```text
My problem / idea
        ↓
Architecture and constraints
        ↓
Detailed implementation requirements
        ↓
       Codex
        ↓
Code / tests / refactoring
        ↓
Review and experimentation
        ↓
New problem discovered
        ↓
Next iteration
```

I use Codex to help translate architectural and research decisions into concrete software.

This includes tasks such as:

- implementing Python modules;
- restructuring the codebase;
- connecting components;
- creating APIs;
- implementing frontend interfaces;
- writing and expanding automated tests;
- performing larger refactors;
- fixing integration issues;
- translating detailed design requirements into working code.

I do not claim that every line in this repository was manually typed without AI assistance.

That would not accurately describe the development process.

Instead, I use Codex primarily for **implementation**, while I focus on the problem definition, system boundaries, architecture, research questions, evaluation logic and iteration direction.

This distinction became another lesson from the project:

> **AI can make implementation much faster, but faster implementation does not automatically produce better ideas or better systems.**

An AI coding tool can implement a requested architecture.

It cannot remove the need to ask whether that architecture is actually justified.

---

## What FinRisk Is Today

FinRisk should currently be understood as a:

> **financial-risk research and enterprise-architecture prototype**

rather than a finished commercial platform.

The current repository includes work on:

- structured financial-data processing;
- deterministic metrics and financial models;
- expert financial rules;
- constrained LLM narrative analysis;
- evidence verification;
- narrative–numeric consistency;
- risk and confidence separation;
- automated testing;
- reproducible evaluation;
- audit and replay;
- enterprise-oriented controls;
- temporal risk analysis.

At the same time, important limitations remain.

The public benchmark is still small.

Larger and independently labelled datasets are needed.

Industry-specific behaviour needs stronger study.

Fusion and confidence require better calibration.

Real LLM evaluation needs to be expanded.

Enterprise controls have not yet been externally validated in a real production organisation.

I consider documenting these limitations part of the project rather than something to hide.

---

## Where FinRisk Goes Next

The next stage is intentionally less focused on making the repository larger.

The main priorities are now:

1. expanding the evaluation dataset across more companies, years and industries;
2. creating stronger independent ground-truth labels;
3. conducting frozen real-LLM experiments;
4. investigating why simpler systems can outperform the Full Hybrid architecture;
5. reducing duplicated and correlated risk signals;
6. improving confidence and fusion calibration;
7. developing industry-sensitive risk logic;
8. strengthening temporal risk modelling;
9. testing realistic analyst-review and governance workflows.

The original project started with the question:

> **Can an AI Agent analyse corporate financial risk?**

After building and testing several versions, I now think that question is too simple.

The question that currently defines FinRisk is:

> **Under what constraints should AI be allowed to participate in financial-risk decisions, and how can those decisions remain evidence-grounded, reproducible, explainable and open to challenge?**

That shift in question is also the clearest summary of how the project itself has evolved.

---

## Repository

**GitHub Repository:**  
https://github.com/siqiwang0712-commits/financial-risk-agent

The main repository contains the implementation, research materials, tests, release history and technical documentation for FinRisk.
