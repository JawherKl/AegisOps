# AegisOps Research Agenda

> **Status:** Phase 1 complete. <br>
> This document articulates the PhD research questions, the three thrusts that address them, and the empirical contributions each thrust will produce.

---

## 1. The Research Problem

Modern DevOps has a scaling problem. As systems grow more distributed
(microservices, Kubernetes), the volume, velocity, and variety of
operational telemetry (logs, metrics, traces, alerts) explode. Human
operators cannot manually triage every build failure, interpret every alert
storm, or diagnose every pod crash in real time. The result is high Mean
Time to Recovery (MTTR), alert fatigue, and wasted engineering hours.

Large Language Models (LLMs) present a new opportunity: unlike previous
AIOps tools, an LLM can **reason across heterogeneous signals** and produce
explanations in natural language. But naively applying LLMs to DevOps is
dangerous an LLM that confidently recommends a wrong remediation is worse
than no automation at all.

**The central research question:**

> *How can LLMs and classical ML be composed into DevOps automation systems
> that are both **autonomous** and **provably safe**, and how do we
> **measure** their effectiveness rigorously?*

This question breaks into three thrusts, each with its own sub-questions,
methodology, and publication target.

---

## 2. Thrust A — Aegis-CI: Intelligent CI/CD Remediation

### Research questions

- **RQ-A1:** Can a hybrid ML + LLM architecture classify, prioritize, and
  remediate CI/CD build failures with higher precision and lower
  computational cost than either ML or LLM alone?
- **RQ-A2:** How far can a lightweight "gatekeeper" classifier reduce LLM
  calls without sacrificing accuracy?
- **RQ-A3:** Do gatekeeper models trained on one language ecosystem
  generalize to others (e.g., Python-trained → Go pipelines)?

### Motivation

Recent work (LogSage at ByteDance, SHIELD) demonstrates that LLM-based CI
remediation is feasible but expensive. Each LLM call costs money and time.
A two-stage architecture a cheap ML gatekeeper that filters noise, followed
by an LLM that reasons only about genuine failures has shown 97% test
accuracy at the gatekeeper stage in published results. Whether this scales
across ecosystems is unstudied.

### Method

1. Curate a labeled dataset of CI failure logs from public repositories.
2. Train a gatekeeper (gradient boosting / SVM) to classify failures as
   "actionable" vs. "transient/infrastructure noise."
3. Build an LLM-based remediator that generates candidate patches.
4. Evaluate on a hold-out set with cross-language generalization tests.

### Expected contributions

- A labeled CI-failure benchmark (public, citable)
- Empirical evidence for the gatekeeper-LLM composition
- Generalization study across language ecosystems

### Publication target

ICSE, FSE, ASE, or MSR (Mining Software Repositories).

---

## 3. Thrust B — Aegis-Observe: LLM-Driven Root-Cause Analysis

### Research questions

- **RQ-B1:** How accurately can LLM agents correlate heterogeneous
  telemetry (PromQL metrics, LogQL logs, Kubernetes events, OTLP traces)
  to produce actionable root-cause analyses?
- **RQ-B2:** What are the failure modes of agentic reasoning in this
  domain hallucination, over-confidence, tool-call inefficiency?
- **RQ-B3:** When should the system escalate to a human, and how should
  it present its reasoning to maximize trust and minimize verification time?

### Motivation

The "LLM as SRE" pattern is emerging in open-source tools (HolmesGPT,
Vigil, Octantis). These tools work, but their evaluation is ad-hoc:
there is no standard benchmark and no systematic study of failure modes.
This thrust fills that gap.

### Method

1. Extend the baseline `RCAAgent` into a full agentic loop with tool-calling
   over Prometheus, Loki, Tempo, and Kubernetes APIs.
2. Enforce hard budgets (tool calls, tokens) to study efficiency.
3. Build an evaluation benchmark from the Phase 1 failure library.
4. Conduct a user study comparing agent output to human SRE diagnosis.

### Expected contributions

- A reproducible RCA benchmark (public, extensible)
- A failure-mode taxonomy for LLM agents in operations
- Design guidance for human-in-the-loop escalation

### Publication target

EuroSys, SoCC, or an AIOps workshop at a top conference.

---

## 4. Thrust C — Aegis-Heal: Safe Self-Healing Kubernetes

### Research questions

- **RQ-C1:** What architectural patterns enable safe, autonomous
  remediation of Kubernetes failures (CrashLoopBackOff, OOMKilled,
  resource exhaustion) without risking cascading failures?
- **RQ-C2:** Can we *prove* that a proposed remediation action will not
  violate system invariants (e.g., "do not restart more than 20% of
  replicas simultaneously")?
- **RQ-C3:** How do safety guarantees trade off against MTTR reduction —
  and is the trade-off tunable?

### Motivation

This is the hardest and most impactful thrust. It moves the system from
*advice* to *action*. Open-source projects (KubeHeal, CrashSense,
genai-devops-platform) implement pieces of this, but none provides
formal safety guarantees. An LLM that autonomously restarts pods in
production without safety constraints is a liability, not an asset.

### Method

1. Design a safety gate that validates every proposed action against a
   formal invariant set (SLO thresholds, blast-radius limits, dependency
   graphs).
2. Integrate the gate with the `RCAAgent` output to form a closed loop.
3. Evaluate on chaos engineering scenarios (Chaos Mesh) with metrics:
   MTTR, SLO violations, blast radius, autonomous success rate.
4. Compare rule-based, ML-based, LLM-based, and LLM+gated remediation.

### Expected contributions

- A formal framework for safety-constrained autonomous remediation
- Empirical evidence on the safety/efficiency trade-off
- An open-source implementation usable in production-like settings

### Publication target

OSDI, NSDI, or a top cloud systems conference.

---

## 5. Cross-Thrust Contributions

Beyond the individual thrusts, the PhD will produce artifacts that serve the
entire community:

### 5.1 The AegisOps Testbed

A reproducible, zero-cost environment that any researcher can clone and run.
This is the kind of artifact that increases citation count independent of
the papers that use it.

### 5.2 The Failure Benchmark

A curated, labeled set of failure scenarios across the taxonomy (T1/T2/T3).
Designed to be extensible: new scenarios are a pull request, not a redesign.

### 5.3 Evaluation Methodology

A principled approach to measuring agent performance on operational tasks:
accuracy by class, by model, by scenario; MTTR; tool-call efficiency;
hallucination rate. This methodology is itself a contribution.

### 5.4 Reproducibility Standards

Deterministic event IDs, pinned Helm chart versions, `temperature=0.0` LLM
inference, and a `make doctor` target that verifies every dependency. This
sets a standard that future AIOps research can follow.

---

## 6. What This PhD Is Not

To clarify scope:

- **Not a new LLM.** The work uses existing open-weight and frontier models.
  The contribution is in *composition*, *safety*, and *evaluation*, not in
  pre-training.
- **Not a production deployment.** The testbed is a research environment.
  Production hardening (multi-tenancy, RBAC, audit logging) is out of scope,
  though the design is compatible with it.
- **Not a single-tool project.** AegisOps is a platform, not a product. Its
  value is in what it enables others to build and measure.

---

## 7. Success Criteria

The PhD is successful if, at completion:

1. **All three thrusts produce at least one peer-reviewed publication.**
2. **The AegisOps testbed is used by at least one external research group**
   (measured by citations or GitHub forks).
3. **The failure benchmark is adopted** as a standard for AIOps evaluation
   (measured by citations in subsequent papers).
4. **Safety-constrained remediation is demonstrated** to outperform
   unconstrained LLM remediation on at least one metric (MTTR or SLO
   violations) without sacrificing the other.

These criteria are measurable, falsifiable, and aligned with the standard
of a strong systems/AI PhD.