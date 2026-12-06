# Phase 1 Roadmap — Instrumentation and Baseline

> **Timeline:** Months 1–6
> **Status:** Complete
> **Exit criteria:** All six deliverables finished, workshop paper submitted,
> Phase 2 research design approved.

---

## 1. Goal

Phase 1 builds the *instrument*, not the full experiment. The deliverable
is a reproducible testbed plus a first measurable baseline. This is the
foundation everything else in the PhD rests on.

A common failure mode in applied-AI PhDs is spending 12 months building
infrastructure before a single result exists. The roadmap is deliberately
structured to produce a quantitative result by **Month 4** small (n=3),
but real so that the evaluation challenges are confronted before the
dataset grows.

---

## 2. Deliverables

| # | Deliverable | Status | Outcome |
|---|---|---|---|
| 1 | One-command testbed (`make up`) | ✅ Complete | Kind + Prometheus + Loki + Tempo + OTel |
| 2 | Telemetry normalization layer | ✅ Complete | Unified `TelemetryEvent` stream |
| 3 | Failure injection library | ✅ Complete | 3 labeled chaos scenarios |
| 4 | Baseline RCA agent | ✅ Complete | Ollama-backed, structured output |
| 5 | Evaluation harness | 🔜 Next | Automated scoring across scenarios |
| 6 | Workshop paper draft | ⏳ Pending | 4–6 pages |

---

## 3. Deliverable-by-Deliverable Detail

### Deliverable 1 — One-Command Testbed

**Goal:** `make up` spins up the entire stack from a fresh clone.

**Components delivered:**

- Kind multi-node cluster (1 control-plane + 2 workers) with `extraPortMappings`
- `kube-prometheus-stack` (admission webhooks disabled for Kind)
- Loki (single-binary, filesystem storage, gateway exposed)
- Tempo (OTLP receivers, metrics generator)
- OTel Collector (daemonset)
- Online Boutique (11 instrumented microservices + load generator)
- `scripts/preflight.sh` (fail-fast if dependencies are missing)
- `scripts/wait-for-observability.sh` (in-cluster readiness checks via Jobs)

**Key debugging lessons (worth recording for future-me):**

| Symptom | Root cause | Fix |
|---|---|---|
| `nodePort: Invalid value: 3000` | NodePort must be in 30000–32767 | Use 30300/30090/30310/30320 |
| `timed out waiting for the condition` | Admission webhook pre-install job hangs on Kind | Disable admission webhooks |
| `Additional property minio is not allowed` | Loki chart 20+ removed MinIO | Remove `minio`/`ignoreMinioDeprecation` keys |
| `Cannot run scalable targets without object storage` | Single-binary mode requires explicit replicas | Set `singleBinary.replicas: 1`, zero others |
| `incompatible types for comparison` (cilium) | Loki chart 15+ removed Cilium support | Pin an older chart version, or remove all cilium config |
| `Tempo not ready` | Readiness check used `localhost:30320` (NodePort) instead of in-cluster DNS | Use in-cluster Job to query `tempo.observability.svc.cluster.local:3200` |
| `bad address` from busybox `nc` | `otel-collector` service actually missing | Verify `kubectl get svc -n observability` |

**Reproducibility properties:**

- Idempotent `make up` (safe to run twice)
- Pinned chart versions
- Zero `port-forward` in the automation path

### Deliverable 2 — Telemetry Normalization

**Goal:** One schema, one normalizer, one CLI.

**Components delivered:**

- `TelemetryEvent`, `MetricSample`, `Alert`, `Incident` Pydantic schemas
- Deterministic `event_id` (SHA-256 of source, timestamp, service, message)
- `PrometheusClient`, `LokiClient` with shared `BackendClient` base
- `TelemetryNormalizer` producing a chronological unified stream
- `aegisops-collect` CLI for manual inspection
- Unit tests for schema determinism and normalizer mapping

**Key design decisions:**

- **Deterministic event IDs** enable deduplication and reproducible
  benchmark runs.
- **Backend-specific labels are preserved** in `raw_payload`, so downstream
  analysis can revisit the original response.
- **Tempo is deferred** to Phase 3, when the agentic RCA design clarifies
  what trace shape the agent needs.

**Verification:** `aegisops-collect` produces a mixed Prometheus + Loki
stream in chronological order, with correct severities and services.

### Deliverable 3 — Failure Injection Library

**Goal:** Inject a named, labeled failure on demand.

**Components delivered:**

- Chaos Mesh 2.7.4 installed via Helm with Kind containerd settings
- Three-tier taxonomy (T1 resource, T2 availability, T3 communication)
- Three scenario manifests: `pod-kill-frontend`, `network-delay-frontend-to-cartservice`, `stress-cpu-productcatalogservice`
- `chaos/runner/inject.py`: automated injection with ground-truth recording
- `benchmarks/chaos-ground-truth/` populated with JSON records

**Key design decisions:**

- **Taxonomy first, YAML second.** The taxonomy determines evaluation
  questions, so it must be designed before the manifests.
- **`expected_symptoms` in the ground truth** turns an injection log into a
  benchmark it defines what "correct diagnosis" means for that scenario.
- **Ground truth records are never deleted.** Invalidated records get a
  `notes` field instead.

**Verification:** After injecting `frontend-pod-kill`, `aegisops-collect`
shows a temporal cluster of events around the injection timestamp.

### Deliverable 4 — Baseline RCA Agent

**Goal:** LLM-driven diagnosis of a telemetry window, with structured output.

**Components delivered:**

- `LLMProvider` interface enforcing Pydantic-validated output
- `OllamaProvider` with `temperature=0.0` for reproducibility
- `RCAAgent` mapping `TelemetryEvent` list → `Incident`
- `LLMIncidentDiagnosis` intermediate model separating LLM judgment from
  domain severity mapping
- `aegisops-rca` CLI for end-to-end verification
- Unit tests for agent mapping and rejection of empty events

**Key design decisions:**

- **`temperature=0.0`** is non-negotiable for a benchmark. Without it,
  cross-run comparisons are meaningless.
- **`format="json"`** in Ollama's chat API eliminates the most common LLM
  failure mode (prose before JSON).
- **Severity is derived deterministically** from `failure_class`, not
  asked of the LLM. The LLM reasons; the agent enforces domain invariants.
- **`correlated_events` records every event_id** the agent saw, making the
  incident fully traceable.

**Verification:** After injecting `frontend-pod-kill` and running the agent,
the `Incident.title` contains `T2.availability.pod-kill` and the title
mentions `frontend`.

### Deliverable 5 — Evaluation Harness

**Goal:** Automate scoring across scenarios and models.

**Planned components:**

- `eval/runner.py`: orchestrates inject → collect → analyze → score
- `eval/metrics.py`: accuracy, MTTR, tool-call efficiency, calibration
- `eval/scorers.py`: matching rules from `benchmark-spec.md`
- Results matrix: scenarios × models × metrics, output as CSV + Markdown

**Design questions to resolve:**

- How to handle invalid runs (agent timed out, LLM errored)?
- How to record and compare confidence calibration?
- How to version results alongside benchmark version?

**Target:** Run all three scenarios against two models (`qwen2.5:7b`,
`qwen2.5:14b`) and produce a 6-row results table.

### Deliverable 6 — Workshop Paper Draft

**Goal:** A citable artifact describing the testbed and the first results.

**Outline:**

1. **Introduction** — the AIOps scaling problem, why a reproducible
   testbed is needed.
2. **Related work** — LogSage, SHIELD, HolmesGPT, KubeHeal; what is missing.
3. **AegisOps architecture** — the six-layer view, key design decisions.
4. **Failure benchmark** — taxonomy, ground-truth schema, 3 scenarios.
5. **Baseline RCA agent** — LLM provider abstraction, structured output,
   severity derivation.
6. **First results** — accuracy on 3 scenarios × 1 model.
7. **Limitations** — small sample, single workload, no safety gate yet.
8. **Future work** — Aegis-CI, Aegis-Heal, the evaluation harness.

**Target venues:** MSR (data track), AIOps workshop at ICSE/FSE, or the
USENIX Workshop on Operational Systems (WOS).

**Length:** 4–6 pages plus references.

---

## 4. Month-by-Month Schedule

| Month | Focus | Milestone |
|---|---|---|
| 1 | Testbed bootstrap | `make up` works from fresh clone |
| 2 | OTel Collector + Online Boutique | Traces visible in Tempo |
| 3 | Telemetry schemas + normalizer | `aegisops-collect` produces unified stream |
| 4 | Chaos Mesh + first injections | `frontend-pod-kill` recorded with ground truth |
| 5 | LLM provider + RCA agent | First end-to-end diagnosis |
| 6 | Evaluation harness + paper draft | Results table + submission |

**Critical checkpoint at Month 4:** The first end-to-end run (inject,
collect, diagnose) must work even if accuracy is low. This is the moment
the project transitions from "infrastructure" to "research."

---

## 5. Exit Criteria

Phase 1 is complete when all of the following are true:

1. ✅ **`make up` works from a fresh clone** on a developer machine that
   has never seen the repo. Verified by a colleague running it without help.
2. ✅ **At least 3 labeled failure scenarios** exist with ground-truth
   records.
3. ✅ **`aegisops-rca` produces a structured `Incident`** for at least one
   injected failure.
4. ✅ **`aegisops-collect` shows a unified stream** from at least two
   backends (Prometheus + Loki).
5. ⏳ **A results table** exists showing accuracy across all scenarios.
6. ⏳ **A workshop paper draft** is submitted to an advisor for review.

Criteria 1–4 are met. Criteria 5–6 are the focus of the remaining Phase 1
work (Deliverables 5 and 6).

---

## 6. Risks and Mitigations

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Loki/Tempo chart breaking changes | High (observed) | Blocks testbed | Pin chart versions in Makefile; document workarounds |
| LLM too weak for RCA tasks | Medium | Low baseline accuracy | Try larger models; document as a finding, not a failure |
| Telemetry too sparse to reason over | Medium | Agent has nothing to analyze | Increase load generator rate; add more metric queries |
| Evaluation harness scope creep | Medium | Delays paper submission | Timebox to two models × three scenarios; defer the rest |
| Advisor expects more theory than empirics | Low | Feedback loop delays | Frame the benchmark as a theoretical contribution (methodology) |

---

## 7. Transition to Phase 2

Phase 2 (Months 7–12) focuses on **Thrust A: Aegis-CI**. Prerequisites
that must be satisfied before Phase 2 begins:

- [ ] Deliverable 5 (evaluation harness) complete
- [ ] Deliverable 6 (workshop paper) submitted
- [ ] Phase 2 research design approved by advisor
- [ ] CI failure dataset collection plan finalized
- [ ] Gatekeeper architecture specified in `docs/phase2-design.md`

The Phase 2 design document does not exist yet it is a Month 6
deliverable. Its absence is expected and does not block Phase 1 completion.
