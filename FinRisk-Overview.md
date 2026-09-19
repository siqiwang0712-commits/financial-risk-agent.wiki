# FinRisk

FinRisk is a research-oriented financial risk analysis system designed to turn company filings into traceable, evidence-backed risk decisions.

The project started from a simple question: if an annual report contains both hard financial data and management commentary, how can those two sources be analysed together without asking a language model to do work that normal software can do more reliably?

That question still defines the project today.

FinRisk uses deterministic code for financial calculations, rules and model evaluation. A language model is used mainly to interpret narrative disclosures. Evidence is checked before it is allowed to support an important conclusion, and the Agent coordinates the process rather than replacing the underlying analytical tools.

In other words, FinRisk is not built around the idea that an LLM should read a report and simply decide whether a company is risky. It is built around separating financial calculation, language understanding, evidence verification and decision-making into clearly defined parts.

---

## Why this Wiki was rewritten

The first FinRisk Wiki was written when the project had recently moved to a three-layer architecture:

```text id="ar5a7m"
Interface
    ↓
Agent
    ↓
Tools / Code
```

That model is still valid, and the main principles behind the original Wiki have not changed.

Financial arithmetic is still deterministic. The LLM is still treated as a fallible semantic component rather than a source of financial truth. Missing data is not treated as zero. Risk, evidence coverage and reliability are kept separate. `REVIEW` and `ABSTAIN` are still legitimate outcomes rather than failures of the system.

What has changed is everything built around those principles.

Since the first Wiki, FinRisk has added a shared fact model, stronger decision logic, explicit failure handling, persisted risk snapshots, content-addressed DecisionBundles, PostgreSQL-backed runtime state, replay and provenance controls, a more mature research framework, and a container release process that verifies the exact artifact that is published.

The old Wiki therefore became incomplete rather than incorrect.

This version keeps the original ideas, but describes the project as it exists now.

---

## What FinRisk actually does

The easiest way to understand FinRisk is to follow one filing through the system.

```text id="91awp2"
Annual report / SEC filing
            ↓
     Financial evidence
            ↓
     Shared fact model
            ↓
 Metrics · models · rules
            ↓
 Narrative interpretation
            ↓
 Evidence verification
            ↓
 Cross-check and fusion
            ↓
 PASS / FLAG / REVIEW / ABSTAIN
            ↓
 Snapshot + DecisionBundle
```

A filing first enters the ingestion layer. Financial values are extracted or normalized, and the system keeps track of where those values came from.

FinRisk then builds a structured set of facts, calculates financial metrics and trends, runs traditional financial models where they are applicable, and evaluates the project’s risk rules.

Narrative sections are handled separately. The language model can identify relevant claims in areas such as liquidity, refinancing, profitability, going-concern uncertainty or material weaknesses. Those claims are then checked against the source text before they are allowed to influence the analysis.

The final result is therefore not intended to be a single unexplained score.

The system tries to preserve enough information to explain what it found, what it calculated, which evidence was accepted, which components contributed, and why the final decision was made.

---

# Architecture

The original three-layer architecture is still useful for understanding the codebase, but the current system is easier to explain in five responsibilities.

```text id="o88o2q"
┌─────────────────────────────────────┐
│             Interface               │
│        Next.js + FastAPI            │
│                                     │
│ Inputs, workflow, evidence, result  │
└──────────────────┬──────────────────┘
                   ↓
┌─────────────────────────────────────┐
│        Agent Orchestration          │
│                                     │
│ Plan · call tools · cross-check     │
│ verify · review · reflect           │
└──────────────────┬──────────────────┘
                   ↓
┌─────────────────────────────────────┐
│     Financial Intelligence Core     │
│                                     │
│ Facts · metrics · models · rules    │
│ consistency · risk assessment       │
└──────────────────┬──────────────────┘
                   ↓
┌─────────────────────────────────────┐
│        Evidence & Decision          │
│                                     │
│ Provenance · fusion · trace         │
│ epistemics · DecisionBundle         │
└──────────────────┬──────────────────┘
                   ↓
┌─────────────────────────────────────┐
│       Runtime & Persistence         │
│                                     │
│ PostgreSQL · audit · auth           │
│ containers · release verification  │
└─────────────────────────────────────┘
```

These are responsibilities rather than five separate services.

The backend remains largely a modular monolith, which is intentional. At the current stage of the project, keeping transactions, provenance, tenant boundaries and decision logic easy to inspect is more useful than splitting the system into many distributed services.

---

## The financial core

The financial core is the part of FinRisk that should behave the same way every time it receives the same structured input.

It calculates ratios, financial trends and derived values, evaluates configured rules, and runs traditional models such as Altman Z-Score, Beneish M-Score, Piotroski F-Score and Ohlson O-Score.

These models are not simply run against every company. The system checks whether the required inputs are available and whether a model is appropriate for the company being analysed.

The same principle applies to missing data.

If a value is unavailable, FinRisk tries to keep it unavailable. It does not quietly convert the absence of information into zero.

```text id="qkcx5h"
missing ≠ zero
```

That distinction matters. A company with no debt and a company whose debt value is unknown are not the same case.

---

## One shared fact model

One of the more important changes in recent versions is the introduction of a single fact-building path.

Earlier versions could assemble parts of the Agent context and the deterministic assessment separately. That created the possibility that the same filing could produce slightly different rule inputs depending on which path was being inspected.

The current system instead builds one shared fact set containing reported financial values, calculated metrics, period changes, model outputs and accepted narrative signals.

Both the Agent and the deterministic assessment use that same factual foundation.

The purpose is straightforward: if FinRisk says a rule fired, the trace shown to the user should describe the same information that actually produced the decision.

---

## Where the LLM fits

The language model has a narrower role than the project name may initially suggest.

It is mainly used to interpret text.

Annual reports contain statements that are difficult to reduce to fixed numerical rules. Management may discuss liquidity, refinancing, future funding needs, going-concern uncertainty or material weaknesses. These passages are useful, but they require context.

The LLM can identify a candidate claim and return the passage it believes supports that claim.

FinRisk then checks it.

```text id="yrztyn"
Report text
    ↓
Candidate claim
    ↓
Source quotation
    ↓
Source verification
    ↓
Claim grounding
    ↓
Accepted narrative evidence
```

A quotation being real does not automatically make the interpretation correct.

The system therefore checks both whether the source text exists and whether it actually supports the claim being made.

The LLM does not calculate the authoritative financial ratios, and it does not directly set the final risk score.

Its job is to help with semantic work. The rest of the architecture is built around maintaining that boundary.

---

## The Agent

The Agent coordinates the analysis.

It creates an execution plan, calls registered tools, tracks the analysis state, cross-checks results, verifies material conclusions and decides whether the run can finish normally or needs review.

A typical path looks roughly like this:

```text id="cgve4w"
Plan
 ↓
Collect
 ↓
Run tools
 ↓
Cross-check
 ↓
Synthesize
 ↓
Verify
 ↓
Review
 ↓
Reflect
 ↓
Complete / Review / Abstain
```

The Agent does not contain its own hidden financial methodology. The domain work remains in explicit tools and financial components.

That separation is useful for two reasons. Calculations remain inspectable, and the execution trace can show what the system actually did without treating an opaque reasoning process as evidence.

The basic idea from the previous Wiki still holds:

> **The interface presents. The Agent coordinates. The tools calculate. The evidence grounds the result.**

---

# Evidence and provenance

FinRisk treats provenance as part of the analysis rather than as an annotation added afterwards.

A material finding should ideally be traceable through a path such as:

```text id="p5rebo"
Source document
      ↓
Page or XBRL fact
      ↓
Financial fact / narrative claim
      ↓
Metric / rule / model
      ↓
Risk dimension
      ↓
Final decision
```

That path allows a reviewer to ask practical questions.

Where did this number come from?

Which rule fired?

Which model contributed?

Was the source verified?

Which version of the policy was used?

Did the final decision depend on evidence that was incomplete or disputed?

This is why evidence is treated as part of the result itself.

A risk score may be useful on its own for a benchmark. It is much less useful when someone needs to defend, review or reproduce the decision later.

---

# Risk is not the same as certainty

FinRisk keeps several concepts separate because combining them into one number makes the result harder to interpret.

The main ones are:

* risk severity;
* evidence coverage;
* evidence quality;
* model disagreement;
* reliability;
* final decision.

A company can therefore show severe financial signals while the available evidence is incomplete.

For example:

```text id="k0yye4"
Risk severity:      High
Evidence coverage:  Limited
Decision:           REVIEW
```

That is not a contradiction.

It means the evidence that is available looks concerning, but the system does not consider the evidence base complete enough to automate the conclusion.

The same caution applies to the FinRisk score.

A score of 80 is not an 80% probability of default. The current score is an explainable risk index produced from the project’s rules, models and fusion logic.

Reliability remains explicitly uncalibrated unless an appropriate validation design supports a stronger claim.

---

# How the final decision works

FinRisk does not only return a score.

It also produces a disposition:

```text id="o06v60"
PASS
FLAG
REVIEW
ABSTAIN
```

`PASS` means the current policy does not require escalation.

`FLAG` means a material risk signal has been identified.

`REVIEW` means the result should be examined by a human because something important is uncertain, conflicting or unavailable.

`ABSTAIN` means the system does not have enough trustworthy information to make the decision safely.

The ordering is deliberately conservative:

```text id="14fdcb"
PASS < FLAG < REVIEW < ABSTAIN
```

A newly discovered failure may make the system more cautious, but it should not make it less cautious.

If evidence disappears, confidence should not increase. If the semantic provider fails, the system should not quietly replace it with a mock result and continue as though a normal analysis had completed.

This behaviour is one of the more important changes introduced in the recent versions of FinRisk.

---

# What happens when something fails

The earlier versions of FinRisk focused mainly on whether a financial conclusion could be explained.

Recent releases have spent much more time on another problem: what happens when the software itself is under stress.

That includes situations such as:

* the database being unavailable;
* the database schema being incomplete;
* the LLM returning invalid structured output;
* a required secret being unavailable;
* evidence being missing;
* different sources disagreeing;
* an analysis being submitted more than once;
* rate-limit capacity being reached;
* the API or frontend restarting.

The general rule is that these conditions should remain visible.

FinRisk is not designed to “always return an answer.” It is designed to distinguish a valid result from a run that should be reviewed, retried or withheld.

That is what fail-closed means in this project.

---

# DecisionBundle

A major addition since the original Wiki is the `DecisionBundle`.

A DecisionBundle is a structured record of a completed decision. It can contain the source document hashes, frozen input and output identity, risk state, evidence paths, calculations, Agent trace, component versions, final decision, epistemic information and component telemetry.

The bundle is content-addressed, which means its important contents can later be checked for changes.

This matters because financial analysis often needs to be revisited after the original run.

Someone may want to know which filing was used, which rule version was active, which model or prompt version was involved, which evidence path produced the result, or whether the output changed after an upgrade.

A DecisionBundle is intended to preserve that context.

---

# Time and replay

FinRisk increasingly treats financial risk as a changing state rather than a sequence of unrelated scores.

The basic idea is:

```text id="wdyj6j"
Previous state
      ↓
New filing / evidence
      ↓
Current state
      ↓
What changed?
```

The system can persist risk snapshots and compare them over time.

Replay follows the same philosophy.

Historical results are not silently overwritten using newer code. Older experiments remain frozen, while newer versions can replay or compare against them separately.

This distinction is especially important on the research side of the project. A software fix made today should not rewrite what an older experiment originally produced.

---

# The enterprise layer

The analysis engine answers a technical question:

> What does the available evidence suggest?

An organization has another problem after that:

> What should happen next?

The enterprise layer exists to explore that second question.

It introduces concepts such as organizations, entities, roles, policies, risk cases, human overrides, audit events, risk snapshots and DecisionBundles.

A finding can therefore enter a workflow such as:

```text id="6qkybl"
Analysis
   ↓
Risk finding
   ↓
Risk Case
   ↓
Reviewer
   ↓
Action / mitigation
   ↓
Resolution
   ↓
Audit history
```

This part of FinRisk should be understood as an enterprise architecture prototype rather than as a claim that the project is already a production risk-management platform.

The distinction between “implemented” and “validated in production” is maintained deliberately throughout the repository.

---

# Research and engineering are different questions

FinRisk is both an engineering project and a research project.

The engineering side asks whether the analysis can be reproduced, whether evidence can be traced, whether the system behaves correctly when PostgreSQL disappears, whether failures remain visible, and whether the published container is the same artifact that passed verification.

The research side asks a different question:

> Does the more complicated hybrid architecture actually improve financial-risk analysis?

The project does not assume that the answer must be yes.

That has become an important part of FinRisk’s development.

---

# What the early experiments taught us

One of the most useful results in the project was not a strong benchmark score.

It was a failure.

In the early three-company public pilot, a simple ratios baseline performed better on the frozen risk-classification task than the Full Hybrid configuration.

The sample was far too small to support any broad conclusion about which method is better.

But it exposed an important weakness in the earlier design assumption: adding more components does not automatically produce a better decision.

An Agent, an LLM, traditional models and a large rule set can all be reasonable individually and still combine badly.

That result pushed later work toward better fusion logic, model applicability, evidence quality, component telemetry, explicit abstention and more serious error analysis.

The current project therefore treats complexity as something that has to justify itself.

That principle is carried forward directly from the original Wiki.

---

# How the project has changed

FinRisk has gone through several distinct phases.

```text id="ud4fcw"
v0.1
Evidence-grounded hybrid analysis

        ↓

v0.2
Research and evaluation infrastructure

        ↓

v0.2.1
Three-layer Agent architecture

        ↓

v0.3.x
Decision-grade risk intelligence

        ↓

v0.3.1
Decision integrity

        ↓

v0.3.2
Reproducibility and runtime integrity

        ↓

v0.3.3
Operational integrity and container release
```

The progression matters because each stage asked a different question.

The early versions asked whether deterministic finance and semantic analysis could work together.

The middle versions asked whether the system could be tested, replayed and audited.

The recent versions ask whether those same principles still hold when the system is running with real persistence, real failure modes and distributable artifacts.

That is the main reason this Wiki needed to be rewritten.

The project did not abandon the architecture described in the first Wiki. It grew around it.

---

# Two trust chains

The current FinRisk system now has two different kinds of traceability.

The first concerns the financial decision itself:

```text id="vnk9q8"
Source
  ↓
Evidence
  ↓
Facts
  ↓
Analysis
  ↓
Verification
  ↓
Risk signal
  ↓
Decision
```

This answers:

> Why did FinRisk reach this conclusion?

The second concerns the software being distributed:

```text id="gdts04"
Source code
    ↓
Build candidate image
    ↓
Run the real stack
    ↓
Runtime verification
    ↓
Security scan
    ↓
SBOM + provenance
    ↓
Promote the same digest
    ↓
Published container
```

This answers:

> Is the artifact being distributed actually the one that was tested?

These two chains solve different problems, but they come from the same design preference: preserve enough provenance that the user does not have to trust an unexplained result.

---

# Current runtime

FinRisk can be run from source or through its published container stack.

The current runtime uses a FastAPI backend, a Next.js Workbench and PostgreSQL for persistent state. The published stack contains separate API and Web images, while PostgreSQL remains the official upstream image.

Recent versions also distinguish liveness from readiness.

A process can be running while the service is still not ready to handle a valid request—for example, when the database schema is incomplete or the backing datastore is unavailable.

That distinction is part of a broader effort to make runtime status reflect the real state of the system rather than simply report that a process exists.

Detailed deployment instructions, image digests, environment variables and release mechanics are kept in the repository documentation rather than duplicated here.

---

# What FinRisk is not

FinRisk is not currently a probability-of-default model, a credit rating, a fraud determination system or an investment recommendation engine.

It is also not a regulator-approved or externally validated production financial-risk platform.

The project is better described as an evidence-grounded financial risk research and enterprise-architecture prototype.

That wording is intentionally conservative.

A capability can exist in code without having enough empirical evidence to claim that it performs well in the real world.

The repository tries to keep those two statements separate.

---

# Current scope

The current repository contains working implementations of the main ideas described in this Wiki, including financial metrics and trend analysis, traditional financial models, a versioned risk-rule engine, PDF and XBRL ingestion, structured LLM narrative extraction, evidence verification, narrative–numeric consistency analysis, Agent orchestration, failure-aware decision logic, DecisionBundles, replay, temporal risk components, enterprise workflow objects, PostgreSQL persistence, API authentication, the analyst Workbench and container-based distribution.

There are also clear areas that remain unfinished or insufficiently validated.

These include larger independently adjudicated datasets, meaningful reliability calibration, broader sector testing, real human–AI studies, production OCR, production identity infrastructure and large-scale external deployment validation.

Those gaps are part of the current project status rather than something the Wiki tries to hide.

---

# Where to go next

This Wiki is intended to explain the system rather than duplicate every technical specification in the repository.

The detailed sources remain:

* `README.md` for the project landing page and quick start;
* `PROJECT_STATUS.md` for the current implemented / partial / not-implemented state;
* `CHANGELOG.md` for release history;
* `docs/enterprise_platform.md` for enterprise boundaries;
* `docs/decision_grade_controls.md` for governance and decision controls;
* `docs/CONTAINER_RELEASE.md` for the container release chain;
* `docs/temporal_risk_intelligence.md` for temporal analysis;
* `docs/capability_maturity_matrix.md` for capability maturity;
* `research/` for methodology, datasets, results, error analysis and limitations.

The Wiki explains how the pieces fit together.

Those documents define the details.

---

# The shortest explanation

FinRisk separates financial calculation from language understanding and keeps the evidence that connects the two.

Deterministic code handles the numbers.

The language model helps interpret written disclosures.

The Agent coordinates the process.

The decision layer determines whether the available evidence is strong enough to support a result.

And the system keeps enough provenance to explain how that result was reached.

That is what FinRisk is trying to build.
