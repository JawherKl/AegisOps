Below is complete, research-grade content for `docs/related-work-log.md`. It is structured as a **living document** — a novelty-risk register, a competitor map, an interoperability plan, and a repeatable quarterly review protocol — rather than a static bibliography. Paste it as-is; the tables are designed to be appended to every quarter.

---

# Related Work Log — Novelty Risk Register & Literature Watch

> **Status:** Living document. Last full review: **2026-Q4**.
> **Owner:** [Your name]
> **Review cadence:** Every quarter (January, April, July, October).
> **Purpose:** Track the fast-moving AIOps/LLM-DevOps landscape, quantify the
> novelty risk to AegisOps, and maintain an explicit record of how the
> project's contribution is differentiated from contemporaneous work.

---

## 1. Why This Log Exists

The AIOps + LLM field is moving at a pace where a benchmark or framework can
appear and become the de-facto standard within **nine months**. Cloud-OpsBench,
for example, went from first arXiv submission (February 2026) to a 754-case,
57-fault-type evaluation infrastructure covering the same Online Boutique
workload AegisOps uses, by November 2026 . If AegisOps's contribution
were framed as "a testbed for LLM-driven RCA," that contribution would already
be substantially pre-empted.

This log exists to make that risk **explicit, dated, and manageable**. It is
not a literature review chapter. It is an operational instrument with three
functions:

1. **Novelty risk register** — what exists, what it claims, how close it is
   to our contribution, and what we do about it.
2. **Quarterly re-search protocol** — a repeatable procedure so the log does
   not silently go stale.
3. **Interoperability plan** — the concrete engineering work required so that
   AegisOps's safety layer can be evaluated *on top of* AIOpsLab and
   Cloud-OpsBench problems rather than competing with them.

A secondary function, no less important: this log is the raw material for
the **Related Work section** of every paper the PhD produces. Writing that
section from a maintained register is dramatically cheaper than
reconstructing it from scratch at submission time.

---

## 2. The Strategic Positioning Decision

### 2.1 The problem with "testbed as headline"

A testbed contribution is evaluated on adoption: does anyone else use it?
Against AIOpsLab (Microsoft, 48 problems, 288 evaluated cases, push-button
deployment) and Cloud-OpsBench (754 cases, 57 fault types, state-snapshot
replay), AegisOps cannot win the adoption race on scale. AIOpsLab already
provides a holistic framework that deploys services, injects faults,
generates workload, orchestrates agent–cloud interaction, and analyzes
results . Cloud-OpsBench already provides matched comparisons via
diagnostic evidence graphs and a Joint RCA Accuracy metric .

**Decision:** the testbed is *infrastructure*, not the contribution. It is
documented (see `docs/architecture.md`, `docs/phase1-roadmap.md`) and released,
but it is not what the thesis claims as novel.

### 2.2 The headline contribution: the safety layer

The open problem the field has *not* solved is what happens **after** the
agent decides to act. A 2026 survey of 23 papers on automated fault
remediation in Kubernetes found that the corpus "diverges sharply … on what
constitutes a verified recovery, with seven core systems applying seven
largely incompatible definitions, and no core system reports a rollback rate
measured over a population of remediation attempts" . The same
survey identifies the field's open problems as concentrating "after an action
executes rather than in how the action is selected" .

This is precisely the gap AegisOps targets. The safety layer — a formal,
auditable gate that validates a proposed remediation against SLO invariants
and blast-radius limits before execution — is the novel artifact. Diagnosis
accuracy is a *means*; safe action is the *end*.

Adjacent work confirms the gap is real and unclaimed:

- **"Escalate or Act? Calibrating the Safe-Autonomy Boundary"** (ThakiCloud,
  July 2026) quantifies the escalate/auto-remediate trade-off and reports
  52.2% MTTR reduction at a 2% catastrophic-escape ceiling using a *human-authored
  risk-scoring formula* . This is the closest work to
  AegisOps's safety layer — and it uses a hand-crafted formula, not a formally
  specified invariant set. That is the delta.
- **HolmesGPT** (CNCF sandbox) is a production-grade investigation agent with
  multi-provider LLM support , but it is an *investigation* tool;
  it does not execute remediation under a safety contract.
- The **Kubernetes self-healing survey** explicitly lists "safety mechanisms"
  and "rollback" as comparison dimensions and finds them inconsistently
  addressed across systems .

### 2.3 One-line positioning statement

> *AegisOps does not compete with AIOpsLab or Cloud-OpsBench on benchmark
> scale. It provides the safety-constrained remediation layer that those
> benchmarks can evaluate but do not themselves supply — and it is designed
> to plug into their problem formats so that the layer can be scored on their
> incidents.*

---

## 3. Competitor and Adjacent-Work Map

The table below is the core of the register. Each row is a system, benchmark,
or paper that constrains AegisOps's novelty claim. **Threat level** is a
judgment about how much of the thesis contribution it pre-empts.

| Work | Type | What it claims | Overlap with AegisOps | Threat | Response |
|---|---|---|---|---|---|
| **Cloud-OpsBench** (arXiv 2603.00468, v1 Feb 2026, v3 Nov 2026) | Benchmark | 754 runtime-verified cases, 57 fault types, two microservice workloads, state-snapshot replay, evidence graphs, Joint RCA Accuracy  | Uses Online Boutique; evaluates agentic RCA; measures evidence closure | **High** (for RCA thrust) | Do not claim RCA benchmarking as novel. Cite as the evaluation substrate; contribute safety layer on top. Adopt JRA + evidence-closure as secondary metrics for comparability. |
| **AIOpsLab** (Microsoft, FSE'25 tutorial) | Framework + benchmark | End-to-end orchestration: deploy, inject, workload, agent–cloud interaction, evaluation. 48 problems, 288 cases. Problem tuple `P = ⟨T, C, S⟩`; APIs `get_logs`, `get_metrics`, `exec_shell`; TTD/TTM metrics  | Full-stack AIOps evaluation; fault injection; observability | **High** (for testbed) | Same as above. The safety layer becomes an agent wrapper that registers with AIOpsLab's `Orchestrator` and consumes its problem definitions . |
| **LogSage** (ByteDance, ASE'25 / arXiv 2506.03691) | System | LLM-based CI/CD failure detection + remediation; 1.07M executions in year-long deployment; >80% end-to-end precision  | CI/CD remediation (Thrust A) | **High** (for Thrust A) | Thrust A must differentiate on the *gatekeeper economics* (cost/latency trade-off) and cross-language generalization, not on "LLM fixes CI." |
| **SHIELD** (2026) | System | Self-healing CI/CD with AI agents; 74.3% MTTR reduction, 82.6% first-attempt fix success  | CI/CD autonomous remediation | **Medium-High** | Same as LogSage. Also: SHIELD does not report a safety/rollback rate — that remains open. |
| **HolmesGPT** (CNCF sandbox) | Tool | Multi-provider SRE investigation agent; Kubernetes, VMs, cloud, databases  | LLM-driven RCA over heterogeneous telemetry | **Medium** | Use as a baseline in the evaluation harness (as planned in Deliverable 5). Do not claim "LLM SRE agent" as novel. |
| **"Between Promise and Pain"** (APSys'25) | Empirical study | Systematic evaluation of tool-augmented LLM agents for microservice RCA; documents hallucinated reasoning paths and inefficient context use  | Failure-mode taxonomy for LLM RCA | **Medium** (pre-empts part of Thrust B's RQ-B2) | Thrust B must go beyond *documenting* failure modes to *mitigating* them (escalation policy, evidence-closure checks). |
| **Kubernetes self-healing survey** (2026, 23 papers) | Survey | 13-dimension comparison; finds no standard for post-remediation verification or rollback rates  | Defines the gap AegisOps fills | **None — enabling** | Cite as the primary motivation for the safety layer. Quote the "post-remediation evaluation is not standardized" finding in the introduction. |
| **"Escalate or Act?"** (ThakiCloud, Jul 2026) | Method | Per-incident-type escalation thresholds; 52.2% MTTR reduction at 2% catastrophic-escape ceiling; human-authored risk formula  | Safe-autonomy boundary | **High** (closest to safety thrust) | Differentiate on *formal* invariants vs. hand-authored risk scores, and on *replayable* evaluation vs. synthetic 176-event benchmark. |
| **Low-parameter LLMs for K8s self-healing** (ACM, 2026) | System | Argues most systems rely on large proprietary models; explores small-model self-healing  | Cost-efficient local inference | **Low-Medium** | Aligns with AegisOps's Ollama-first design. Cite as supporting evidence for the zero-cost constraint. |

### 3.1 What this map implies for the thesis narrative

Three implications, each of which should be reflected in `docs/research-agenda.md`:

1. **RCA and CI/CD remediation are crowded.** Thrusts A and B must be framed
   as *empirical studies with a safety dimension*, not as new systems.
2. **The safety layer is genuinely open.** No surveyed system reports a
   rollback rate over a population of remediation attempts .
   This is the thesis's defensible core.
3. **The benchmark is a means, not a claim.** AegisOps's failure library is a
   *local* instrument for developing the safety layer; Cloud-OpsBench and
   AIOpsLab are the *external* instruments for validating it.

---

## 4. Interoperability Plan (AIOpsLab & Cloud-OpsBench)

The strategic decision in §2 only pays off if AegisOps's safety layer can be
scored on problems defined by these external benchmarks. That requires
concrete engineering, not aspiration. This section is the backlog.

### 4.1 AIOpsLab compatibility

AIOpsLab formalizes a problem as `P = ⟨T, C, S⟩` where `T` is a task, `C` a
context, and `S` the expected solution (oracle), with per-task success
criteria and metrics . Agents interact through documented tool
APIs (`get_logs`, `get_metrics`, `exec_shell`) with no restriction on agent
implementation . Evaluation reports Time-to-Detect (TTD),
Time-to-Mitigate (TTM), and action count .

**Required work:**

| Task | Description | Effort |
|---|---|---|
| `AegisOpsAgentAdapter` | A class implementing AIOpsLab's `register_agent(agent, name)` interface , delegating to `RCAAgent` + safety gate | 2–3 days |
| Tool-API shim | Map AegisOps's `TelemetryNormalizer` outputs onto AIOpsLab's `get_logs` / `get_metrics` response shapes | 3–5 days |
| Metric exporter | Emit TTD and TTM from AegisOps runs in AIOpsLab's expected format | 1–2 days |
| Validation run | Score the safety gate on a subset of AIOpsLab's 48 problems | 1 week |

**Expected outcome:** a table in the thesis comparing "AegisOps agent with
safety gate" vs. "AegisOps agent without gate" vs. "AIOpsLab baseline agent,"
all on the same problem set. This is a far stronger result than an internal
benchmark alone.

### 4.2 Cloud-OpsBench compatibility

Cloud-OpsBench captures each fault as a **state snapshot** and replays it
through standard diagnostic interfaces (e.g., mocked `kubectl get pods`),
with outcome labels and diagnostic evidence graphs .
This is a different integration model from AIOpsLab's live cluster: the agent
talks to a replay interface, not a real one.

**Required work:**

| Task | Description | Effort |
|---|---|---|
| Replay-aware normalizer backend | A `CloudOpsBenchClient(BackendClient)` subclass that reads snapshot artifacts instead of live Prometheus/Loki | 3–4 days |
| Safety-gate evaluation mode | The gate must accept replayed proposed actions and validate them against the snapshot's resource state | 2–3 days |
| Metric alignment | Report Joint RCA Accuracy (JRA) and evidence-closure alongside AegisOps's own metrics  | 1–2 days |

**Expected outcome:** the safety layer can be evaluated on 754 cases across
57 fault types without re-running live chaos — zero-cost and 100%
reproducible, which is exactly the property Cloud-OpsBench was designed to
provide .

### 4.3 Compatibility is a novelty *multiplier*, not a dilution

The distinction matters for the viva. Contributing a layer that plugs into
two independent, externally maintained benchmarks is a stronger claim than
contributing a third benchmark that competes with them. It also means the
safety layer's evaluation is **not self-serving**: the problems were designed
by other groups, for other purposes, before AegisOps existed.

---

## 5. Quarterly Literature Search Protocol

The log is only as good as the discipline behind it. This section specifies
the procedure so that "re-run the search every quarter" is a checklist, not
a good intention.

### 5.1 Sources

| Source | Query focus |
|---|---|
| **arXiv** (`cs.SE`, `cs.DC`, `cs.AI`) | Preprints — the fastest signal, ~3–9 months ahead of venues |
| **ACM DL** | FSE, ASE, ICSE, EuroSys, SoCC, OSDI, NSDI |
| **IEEE Xplore** | ICSE, ASE, cloud venues |
| **USENIX** | OSDI, NSDI, ATC |
| **Google Scholar alerts** | Citation alerts on the 5 most-cited papers in the register |
| **GitHub trending / CNCF sandbox** | Tools that do not publish papers but may become de-facto baselines (HolmesGPT is the exemplar) |

### 5.2 Query strings (run verbatim, log the hit counts)

```
("LLM" OR "large language model" OR "agent") AND
("root cause analysis" OR "AIOps" OR "incident" OR "self-healing")
AND ("Kubernetes" OR "microservice" OR "cloud")

("CI/CD" OR "continuous integration") AND ("LLM" OR "agent")
AND ("failure" OR "remediation" OR "repair")

("safe" OR "safety" OR "guardrail" OR "rollback" OR "blast radius")
AND ("LLM" OR "agent") AND ("remediation" OR "autonomous" OR "action")
```

The third query is the **most important** one. It is the query that would
surface a direct competitor to the safety layer. If a quarter passes with
zero new hits on query 3, that is a *positive* novelty signal and should be
recorded as such.

### 5.3 Inclusion criteria

Include a paper in the register if it meets **any** of:

- It introduces a benchmark or evaluation framework for LLM-driven operations.
- It reports remediation *execution* (not just diagnosis) on Kubernetes or
  CI/CD.
- It addresses safety, rollback, blast radius, or escalation policy for
  autonomous operational agents.
- It is a survey that defines comparison dimensions for this space.

Exclude: pure anomaly-detection papers with no LLM component; LLM papers with
no operational/cloud setting; position papers with no artifact.

### 5.4 Per-quarter log template

Append a block like this every quarter:

```markdown
### 2027-Q1 (January 2027)

**Search date:** 2027-01-15
**Hit counts:** Q1=__ / Q2=__ / Q3=__
**New entries:** __
**Threat-level changes:** __

**New papers:**
| Work | Venue/ID | Threat | Action |
|---|---|---|---|
| ... | ... | ... | ... |

**Novelty delta:** [one paragraph: did anything appear that narrows the
safety-layer claim? If yes, what is the new differentiator? If no, state
that explicitly — a null result is a data point.]

**Interoperability status:** AIOpsLab adapter [done/in progress/blocked];
Cloud-OpsBench replay backend [done/in progress/blocked].
```

### 5.5 The "kill criteria" watchlist

These are the specific findings that would force a repositioning. Naming them
in advance prevents motivated reasoning later:

| If this appears… | Then… |
|---|---|
| A paper formalizing safety invariants for LLM remediation, with an artifact | The safety-layer claim narrows to *empirical comparison* of invariant sets; pivot to Thrust A/B as primary |
| AIOpsLab or Cloud-OpsBench adds a built-in safety/rollback dimension | Immediately integrate and reframe as "evaluated within the standard's own safety dimension" — still a contribution, but no longer a gap-filling one |
| A production system reports population-level rollback rates | The "no one measures rollback" motivation weakens; shift emphasis to *provable* invariants vs. empirical rates |
| A benchmark explicitly targets Online Boutique + LLM RCA + safety | Highest risk. Reposition to the CI/CD thrust (A) and treat the K8s thrust as a secondary study |

---

## 6. Novelty Risk Summary (as of 2026-Q4)

| Thesis component | Novelty risk | Justification | Mitigation |
|---|---|---|---|
| **Testbed / one-command environment** | **Very high** | AIOpsLab and Cloud-OpsBench both exceed it in scale and reproducibility  | Do not claim as contribution. Release as artifact; cite as infrastructure. |
| **Failure taxonomy (T1/T2/T3)** | **High** | Cloud-OpsBench covers 57 fault types; AIOpsLab has a task-level taxonomy  | Use locally; do not publish as a benchmark contribution. |
| **Unified telemetry schema** | **Medium** | Useful engineering, but schemas are not typically publishable claims | Fold into the systems description; do not headline. |
| **LLM-driven RCA** | **High** | Crowded: HolmesGPT, Cloud-OpsBench evaluations, "Between Promise and Pain," multiple 2025–2026 systems  | Position as an *empirical study* with model-size and cost analysis; use external baselines. |
| **CI/CD remediation (Thrust A)** | **High** | LogSage (industrial, 1.07M executions) and SHIELD (74.3% MTTR reduction) already occupy the space  | Differentiate on gatekeeper economics and cross-language generalization. |
| **Safety-constrained remediation (Thrust C)** | **Low–Medium** | Survey finds no standard post-remediation verification and no population-level rollback rates ; closest work uses hand-authored risk scores  | **This is the headline.** Formalize invariants; report rollback rates; evaluate on AIOpsLab/Cloud-OpsBench problems. |
| **Evaluation methodology** | **Medium** | AIOpsLab and Cloud-OpsBench already define metrics (TTD, TTM, JRA)  | Adopt their metrics for comparability; contribute only the *safety* metrics (escape rate, rollback rate, invariant-violation rate). |

**Net assessment:** the project has one clearly defensible novel core (the
safety layer), one partially defensible empirical contribution (CI/CD
gatekeeper economics and cross-language generalization), and several
components that must be demoted from "contribution" to "infrastructure" in
the thesis narrative. This is a healthy distribution for a systems PhD — but
only if the demotion is done deliberately and early, which is the purpose of
this document.

---

## 7. Maintenance Rules

1. **Append-only.** Never delete a prior quarter's entry. If a judgment
   changes, record the change in the new quarter and reference the old one.
2. **Every entry is dated.** An undated entry is worthless for establishing
   priority or tracking velocity.
3. **Every threat-level change requires a one-line reason.** "Moved from
   Medium to High because X" — not just a new label.
4. **The register feeds the paper.** Before writing any Related Work section,
   read this file end-to-end. The competitor table (§3) is the skeleton; the
   threat assessments are the argument.
5. **Null results are recorded.** A quarter with no new threatening work is
   evidence of a durable gap and should be stated explicitly in the thesis.

---

## 8. Reference Index

Primary sources cited in this log, for quick retrieval:

[1] Cloud-OpsBench — The closest external benchmark to AegisOps.

Chen, P., Huang, Y., Wang, Y., Lyu, M. R., Yu, G., Huang, H., & Wang, Z. (2026). Cloud-OpsBench: A Reproducible Benchmark for Agentic Root Cause Analysis in Cloud Systems. arXiv:2603.00468. First version Feb 2026; latest revision Nov 2026.

arXiv: https://arxiv.org/abs/2603.00468

DOI: https://doi.org/10.48550/arXiv.2603.00468

Role in this log: Uses the same Online Boutique workload; 754 cases, 57 fault types, state-snapshot replay, Joint RCA Accuracy and evidence-closure metrics. Cited as the primary reason AegisOps must not claim RCA benchmarking as a novel contribution (§3, §6).

[2] AIOpsLab — The external framework AegisOps is designed to plug into.

Ma, M., Clark, J., Zhang, S., Li, J., Montecchi, L., Poshyvanyk, D., & Zhang, D. (2025). AIOpsLab in Action: An Open Platform for AIOps Research. In Proceedings of the 33rd ACM International Conference on the Foundations of Software Engineering (FSE Companion '25), Trondheim, Norway, June 23–28, 2025 (pp. 1223–1227). ACM.

DOI: https://doi.org/10.1145/3696630.3728619

Role in this log: Defines the problem tuple P = ⟨T, C, S⟩, the agent tool API (get_logs, get_metrics, exec_shell), and TTD/TTM metrics. Cited as the target for the interoperability backlog in §4.1 and as evidence that the testbed layer is already occupied (§3).

[3] LogSage — The industrial-scale CI/CD remediation system.

Xu, W., Luo, J., Huang, T., Sui, K., Geng, J., Ma, Q., Akasaka, I., Shi, X., Tang, J., & Cai, P. (2025). LogSage: An LLM-Based Framework for CI/CD Failure Detection and Remediation with Industrial Validation. In 2025 40th IEEE/ACM International Conference on Automated Software Engineering (ASE), Seoul (pp. 3742–3753).

arXiv: https://arxiv.org/abs/2506.03691

DOI: https://doi.org/10.1109/ASE63991.2025.00310

Role in this log: Validated over 1.07M pipeline executions at ByteDance with >80% end-to-end precision. Cited in §3 and §6 as the dominant incumbent for Thrust A; AegisOps must differentiate on gatekeeper economics and cross-language generalization, not on "LLM fixes CI."

[4] SHIELD — The closest CI/CD self-healing system.

Ghodella, M., Jadhav, S., Patil, J., Patki, S., & Narwade, D. (2026). SHIELD: A Self-Healing AI Engine for Intelligent Log Diagnosis and Autonomous Remediation in CI/CD Pipelines. Multidisciplinary Journal of Research in Engineering and Technology (MJRET), 13(2S), 349–355. Published 2026-07-11.

Publisher page: https://journals.mriindia.com/index.php/mjret/article/view/4045

Role in this log: Reports 74.3% MTTR reduction and 82.6% first-attempt autonomous fix success. Cited in §3 as Medium-High threat for Thrust A; note that SHIELD does not report a population-level rollback rate, which preserves the safety-layer gap.

[5] HolmesGPT — The production-grade baseline the evaluation harness will use.

Robusta.Dev & Microsoft contributors. (2026). HolmesGPT — The CNCF SRE Agent (Version 0.x). Cloud Native Computing Foundation Sandbox project; accepted October 2025. Apache 2.0.

GitHub: https://github.com/robusta-dev/holmesgpt

Documentation: https://holmesgpt.dev/

PyPI: https://pypi.org/project/holmesgpt/

Role in this log: Multi-provider investigation agent with integrations for Kubernetes, VMs, cloud providers, databases, and SaaS. Cited in §3 as a Medium threat and in §6 as the concrete external baseline for Deliverable 5 (evaluation harness).

[6] "Between Promise and Pain" — The empirical study of LLM RCA failure modes.

Cornacchia, A., et al. (2025). Between Promise and Pain: The Reality of Automating Failure Analysis in Microservices with LLMs. In Proceedings of the 16th ACM SIGOPS Asia-Pacific Workshop on Systems (APSys '25), Seoul, October 12–13, 2025.

DOI: https://doi.org/10.1145/3725783.3764388

Author preprint: https://mcanini.github.io/

Role in this log: Documents hallucinated reasoning paths and inefficient context use in tool-augmented LLM agents for microservice RCA. Cited in §3 as Medium threat to Thrust B: Thrust B must go beyond documenting failure modes to mitigating them.

[7] Kubernetes self-healing survey — The source of the gap statement.

Sunita, J., Singh, A. U., Ananya, P., & Subhashini, B. (2026). Automated Fault Remediation and Self-Healing in Kubernetes: A Survey of Failure Scope, LLM Roles, and Post-Remediation Verification. International Journal of Engineering Research & Technology (IJERT), 15(9), September 2026. Paper ID IJERTV15IS090091. Published 2026-09-12.

Publisher page: https://www.ijert.org/automated-fault-remediation-and-self-healing-in-kubernetes-a-survey-of-failure-scope-llm-roles-and-post-remediation-verification-ijertv15is090091

DOI: https://doi.org/10.5281/zenodo.22719528

Role in this log: Surveys 23 papers (2022–2026) and finds that seven core systems apply seven incompatible definitions of "verified recovery," with no system reporting a rollback rate measured over a population of remediation attempts. This is the central motivation for the safety-layer contribution (§2.2, §6). The same finding is quoted in the introduction of every AegisOps paper.

[8] "Escalate or Act?" — The closest work to the safety thrust.

Han, H. (ThakiCloud AI Research). (2026, July 16). Escalate or Act? Calibrating the Safe-Autonomy Boundary for LLM Agents in Closed-Loop Kubernetes GPU Incident Remediation. ThakiCloud AI Research.

Paper artifact (Hugging Face): https://huggingface.co/datasets/thaki-AI/daily-paper-2026-07-16-safe-autonomy-k8s-remediation

Tech blog (Korean): https://thakicloud.github.io/ko/research/safe-autonomy-k8s-remediation/

Role in this log: Quantifies the escalate/auto-remediate trade-off (52.2% MTTR reduction at a 2% catastrophic-escape ceiling) using a human-authored risk-scoring formula. Cited in §2.2 and §3 as the closest competitor to AegisOps's safety layer; the differentiator is formal invariants vs. hand-authored risk scores, and replayable evaluation vs. a synthetic 176-event benchmark.
