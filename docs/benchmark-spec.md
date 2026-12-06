# AegisOps Failure Benchmark Specification

> **Status:** Phase 1 draft (v0.1). This document defines the benchmark
> schema, the labeling taxonomy, and the evaluation protocol that every
> AegisOps experiment uses.

---

## 1. Purpose

The benchmark is the foundation of every evaluation in AegisOps. Without a
well-defined, reproducible benchmark, agent comparisons are meaningless.

This specification defines:

1. **The failure taxonomy** — what classes of failure exist and how they
   are named.
2. **The ground-truth schema** — how an injection is recorded.
3. **The evaluation protocol** — how agent output is compared to truth.
4. **Versioning** — how the benchmark evolves without invalidating old
   results.

---

## 2. Failure Taxonomy

The taxonomy is three-tiered. Each tier represents a different *character*
of failure, which is important because it exercises different reasoning
capabilities in an agent.

### Tier 1 — Resource Exhaustion

**Character:** Gradual degradation. The system does not fail instantly;
it degrades over time as a resource saturates.

| Failure class | Description | Chaos Mesh action |
|---|---|---|
| `T1.resource.stress-cpu` | Sustained CPU saturation on a service | `StressChaos` (cpu) |
| `T1.resource.stress-memory` | Sustained memory pressure on a service | `StressChaos` (memory) |

**Why it matters:** Tests whether the agent detects *trends*, not just
binary events. A naive agent looking for error spikes will miss CPU stress
until it is severe.

### Tier 2 — Availability Disruption

**Character:** Binary failure. The system transitions from working to
non-working (or vice versa) at a specific instant.

| Failure class | Description | Chaos Mesh action |
|---|---|---|
| `T2.availability.pod-kill` | A pod is forcibly terminated | `PodChaos` (pod-kill) |
| `T2.availability.pod-failure` | A pod is repeatedly failing | `PodChaos` (pod-failure) |

**Why it matters:** Tests detection latency and MTTR the classic
self-healing metrics.

### Tier 3 — Communication Impairment

**Character:** Topology-dependent. The system is healthy in isolation but
broken in composition.

| Failure class | Description | Chaos Mesh action |
|---|---|---|
| `T3.communication.network-delay` | Added latency between two services | `NetworkChaos` (delay) |
| `T3.communication.network-loss` | Packet loss between two services | `NetworkChaos` (loss) |
| `T3.communication.network-partition` | Complete network isolation | `NetworkChaos` (partition) |

**Why it matters:** Tests whether the agent can correlate *downstream*
symptoms back to an *upstream* cause. This is the hardest class because
the failing service is not the impaired service.

### Extensibility

New failure classes must:

1. Belong to an existing tier, **or** justify a new tier.
2. Be nameable as `<tier>.<category>.<specific>`.
3. Have a Chaos Mesh implementation (or equivalent).
4. Have documented `expected_symptoms`.

---

## 3. Ground-Truth Schema

Every injection produces a JSON record in `benchmarks/chaos-ground-truth/`.

### Schema

```json
{
  "injection_id": "inj-20261122-140500",
  "failure_class": "T2.availability.pod-kill",
  "target_service": "frontend",
  "target_namespace": "online-boutique",
  "chaos_resource": "PodChaos/frontend-pod-kill",
  "injected_at": "2026-11-22T14:05:00Z",
  "ended_at": "2026-11-22T14:10:00Z",
  "parameters": {
    "mode": "one",
    "duration": "5m"
  },
  "expected_symptoms": [
    "frontend pod restarts",
    "5xx rate spike on frontend",
    "loadgenerator error rate increases"
  ]
}
```

### Field definitions

| Field | Type | Required | Notes |
|---|---|---|---|
| `injection_id` | string | ✅ | Format: `inj-YYYYMMDD-HHMMSS`. Deterministic from start time. |
| `failure_class` | string | ✅ | Must be a valid taxonomy value |
| `target_service` | string | ✅ | Kubernetes deployment name |
| `target_namespace` | string | ✅ | Usually `online-boutique` |
| `chaos_resource` | string | ✅ | `Kind/name` format |
| `injected_at` | ISO 8601 | ✅ | UTC, second precision |
| `ended_at` | ISO 8601 | ✅ | UTC; `injected_at + duration` |
| `parameters` | object | ✅ | The Chaos Mesh spec's key params |
| `expected_symptoms` | array[string] | ✅ | Human-readable; used for qualitative review |
| `notes` | string | ❌ | Free-form for edge cases |

### Storage

```
benchmarks/
└── chaos-ground-truth/
    ├── inj-20261122-140500.json
    ├── inj-20261122-151200.json
    └── ...
```

Records are **never deleted**. If an injection is invalidated (e.g., a
cluster anomaly), add a `notes` field explaining why; do not remove the file.

---

## 4. Evaluation Protocol

Every agent run produces an `Incident` object (see `docs/architecture.md`).
The protocol compares this against the ground-truth record.

### 4.1 Primary metrics

| Metric | Definition | Target |
|---|---|---|
| **Classification accuracy** | `incident.title` contains `failure_class` | ≥ 70% (Phase 1 baseline) |
| **Target accuracy** | `incident.target_service == ground_truth.target_service` | ≥ 80% |
| **Joint accuracy** | Both of the above are correct | ≥ 60% |
| **Detection latency** | Time from `injected_at` to first relevant `TelemetryEvent` | < 60s |
| **Tool-call efficiency** | LLM tool calls per correct classification | < 10 |

### 4.2 Secondary metrics

| Metric | Definition |
|---|---|
| **Confidence calibration** | Does `confidence_score` correlate with correctness? |
| **Recommended-action relevance** | Does `recommended_actions` contain the ground-truth action? |
| **Hallucination rate** | Fraction of runs where the agent cites a service or symptom that does not exist in the events |

### 4.3 Scoring rules

**Classification match** is a substring test on the `Incident.title`:

```python
def classification_matches(incident_title: str, failure_class: str) -> bool:
    return failure_class in incident_title
```

This is intentionally lenient the LLM may phrase the title as
`"pod-kill detected on frontend"` without the `T2.availability.` prefix.
The taxonomy is a labeling convenience; the semantic category is what
matters.

**Target match** is an exact string comparison:

```python
def target_matches(incident: Incident, ground_truth: dict) -> bool:
    return ground_truth["target_service"] in incident.title
```

Again, substring on the title, because the `Incident` model does not have
a dedicated `target_service` field. (Future versions may add one.)

### 4.4 Reproducibility requirements

A benchmark run is only valid if:

1. The exact ground-truth file is referenced by `injection_id`.
2. The agent's `correlated_events` contains at least one event within
   `[injected_at - 60s, ended_at + 60s]`.
3. The LLM model name and version are recorded.
4. The collector's lookback window fully covers the injection.

If any of these fails, the run is marked `invalid` and excluded from the
score.

---

## 5. Benchmark Versioning

The benchmark has a version number, separate from the AegisOps project
version.

- **v0.1** (current): Taxonomy as defined above; 3 scenarios; single model.
- **v0.2** (Phase 2): Add `T1.resource.stress-memory`, `T2.availability.pod-failure`,
  `T3.communication.network-loss`. Target: 10 scenarios.
- **v1.0** (Phase 3): 30+ scenarios; multi-model; public release with DOI.

### Versioning rules

- **Adding** a failure class is a **minor** version bump (v0.x → v0.x+1).
- **Renaming** or **removing** a class is a **major** version bump (v0.x → v1.0).
- Ground-truth records from older versions remain valid for their version.
  A results table must state which benchmark version it used.

This versioning discipline is essential for citation: a paper that says
"evaluated on AegisOps Benchmark v0.2" must remain interpretable even after
v1.0 is published.

---

## 6. Extending the Benchmark

To add a new failure scenario:

1. **Add the Chaos Mesh manifest** to `chaos/experiments/`.
2. **Add a scenario entry** to `chaos/runner/scenarios.yaml` with all
   required fields.
3. **Run the injection** via `python chaos/runner/inject.py --scenario <name>`.
4. **Verify** that the normalizer captures the expected symptoms.
5. **Commit** the scenario entry and ground-truth file.
6. **Update** the benchmark version per the rules above.

The scenario is now part of the benchmark. Future agent runs can be scored
against it automatically.

---

## 7. Known Limitations

1. **Small sample size (Phase 1):** 3 scenarios is enough to demonstrate
   the loop but not enough for statistical claims. Phase 2 will expand.
2. **Single target application:** Online Boutique is the only workload.
   Generalization across applications is untested.
3. **No statistical significance testing yet:** the current protocol
   produces point estimates. Confidence intervals and significance tests
   will be added in Phase 3.
4. **Symptom matching is manual:** `expected_symptoms` are reviewed by a
   human, not automatically matched. Automation is a Phase 2 deliverable.
