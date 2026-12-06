# AegisOps Architecture

> **Status:** Phase 1 complete (Deliverables 1–4). This document describes
> the current implementation and the forward-looking design for Phases 2–5.

---

## 1. Purpose

This document specifies the architecture of the AegisOps testbed: a
reproducible environment for studying how Large Language Models (LLMs) and
classical ML can make DevOps pipelines and cloud infrastructure
self-observing, self-diagnosing, and self-healing safely.

The architecture is deliberately **modular**: each layer can be replaced or
extended without invalidating the layers above it. This modularity is what
makes AegisOps a research platform rather than a single-purpose tool.

---

## 2. Layered View
┌─────────────────────────────────────────────────────────────────────┐
│ L5 Research Layer │
│ Evaluation harness · Benchmark dataset · Reproducibility │
├─────────────────────────────────────────────────────────────────────┤
│ L4 Agent Layer │
│ Aegis-CI · Aegis-Observe · Aegis-Heal │
├─────────────────────────────────────────────────────────────────────┤
│ L3 Reasoning Layer │
│ LLMProvider abstraction · Structured output · Prompt templates │
├─────────────────────────────────────────────────────────────────────┤
│ L2 Normalization Layer │
│ TelemetryEvent · Incident · MetricSample · Alert │
├─────────────────────────────────────────────────────────────────────┤
│ L1 Observability Layer │
│ Prometheus · Loki · Tempo · OpenTelemetry Collector │
├─────────────────────────────────────────────────────────────────────┤
│ L0 Infrastructure Layer │
│ Kind cluster · Online Boutique · Chaos Mesh │
└─────────────────────────────────────────────────────────────────────┘

Each layer depends only on the layers below it. A change at L1 (e.g.,
swapping Tempo for Jaeger) does not require changes at L3 or L4.

---

## 3. Layer-by-Layer Description

### L0 — Infrastructure Layer

**Components:**

| Component | Role | Namespace |
|---|---|---|
| Kind cluster (`aegisops`) | 1 control-plane + 2 workers | — |
| Online Boutique | Polyglot microservice target (Go, C#, Node.js, Python, Java) | `online-boutique` |
| Chaos Mesh | Failure injection via CRDs | `chaos-mesh` |
| Load generator | Continuous traffic to produce telemetry | `online-boutique` |

**Design decisions:**

- **Multi-node Kind** (not single-node) is required so that failure
  injection scenarios (pod eviction, node pressure) behave realistically.
- **Online Boutique** was chosen for its heterogeneous language composition —
  a key variable in the PhD's generalization studies.
- **Chaos Mesh** was installed via Helm with explicit containerd socket
  configuration (`/run/containerd/containerd.sock`), because Kind uses
  containerd, not Docker, as its container runtime.

### L1 — Observability Layer

**Components:**

| Component | Role | Internal port | NodePort |
|---|---|---|---|
| Prometheus | Metrics storage + PromQL | 9090 | 30090 |
| Loki | Log aggregation + LogQL | 3100 (gateway 80) | 30310 |
| Tempo | Distributed traces | 3200 (HTTP), 4317 (gRPC) | 30320 |
| Grafana | Visualization + Explore | 3000 | 30300 |
| OTel Collector | Telemetry hub (daemonset) | 4317/4318 | — |

**Critical distinction:** In-cluster consumers (Grafana, agents) use the
**Service port** and `*.svc.cluster.local` DNS. Only the host machine uses
the NodePorts. Confusing the two is a common source of connection failures
— the datasource URL for Tempo is `http://tempo.observability.svc.cluster.local:3200`,
not `:30320`.

**Data flow:**
Application pods ──OTLP──▶ OTel Collector ──┬──▶ Tempo (traces)
├──▶ Prometheus (metrics)
└──▶ Loki (logs)

### L2 — Normalization Layer

**Purpose:** Convert raw backend responses (PromQL JSON, LogQL JSON, OTLP)
into a unified, typed representation that agents can reason over without
knowing the backend's query language.

**Core schemas** (`src/aegisops/telemetry/models.py`):

| Schema | Role |
|---|---|
| `TelemetryEvent` | One observable event from any backend |
| `MetricSample` | One Prometheus metric data point |
| `Alert` | One Alertmanager alert |
| `Incident` | Synthesized output of an RCA agent |

**Key property: deterministic `event_id`.** The event ID is a SHA-256 of
`(source, timestamp, service, message)`. Two runs over the same time
window produce identical IDs, enabling reproducible benchmarking and
deduplication.

**Backend clients** (`src/aegisops/telemetry/backends/`):

| Client | Extracts |
|---|---|
| `PrometheusClient` | Alerts and metric samples |
| `LokiClient` | Recent log lines within a time window |

Each client inherits from `BackendClient`, which provides a shared HTTP
client and a `health()` method. Adding a new backend (Tempo, Kubernetes
events, cloud provider) requires only one subclass the schema contract
above remains unchanged.

### L3 — Reasoning Layer

**Purpose:** Wrap LLM inference behind a provider-agnostic interface that
**enforces structured output**.

**Key interface:** `LLMProvider.generate_structured(prompt, response_model, system_prompt)`.

The `response_model` is a Pydantic class. The provider must return an object
that validates against it, or raise `LLMResponseError`. This constraint is
what makes cross-model comparisons (7B local vs. 14B local vs. frontier API)
scientifically meaningful: all models are held to the same output contract.

**Provider implementations:**

| Provider | Use case |
|---|---|
| `OllamaProvider` | Local, free, reproducible (`temperature=0.0`) |
| `OpenAIProvider` (planned) | Frontier-model baseline |

### L4 — Agent Layer

**Current implementation:** `RCAAgent` (baseline root-cause analysis).

**Agent contract:** `analyze(events: list[TelemetryEvent]) -> Incident`.

The agent's job is to name the failure class, identify the target service,
explain the causal chain, and recommend actions. Critically, the agent does
**not** have final authority over `severity`: this is derived deterministically
from the failure class via `_SEVERITY_BY_CLASS`. The LLM reasons; the agent
enforces domain invariants.

**Planned agents (Phases 2–4):**

| Agent | Purpose | Phase |
|---|---|---|
| Aegis-CI | Gatekeeper + LLM remediation for CI/CD failures | Phase 2 |
| Aegis-Observe | Agentic RCA with tool-calling | Phase 3 |
| Aegis-Heal | Safety-gated Kubernetes remediation | Phase 4 |

### L5 — Research Layer

**Purpose:** Make every experiment reproducible and every result citable.

**Components:**

| Component | Purpose |
|---|---|
| Evaluation harness | Automated scoring across scenarios and models |
| Benchmark dataset | Labeled failure scenarios with ground truth |
| `make up` / `make doctor` | Reproducible environment bootstrap |

**Reproducibility commitments:**

1. Every experiment is defined by a YAML scenario file, version-controlled.
2. Every injection produces a ground-truth JSON record with a deterministic
   structure.
3. Every agent run is logged with its input events, model name, and output.
4. LLM inference uses `temperature=0.0` so runs are deterministic.

---

## 4. Cross-Cutting Concerns

### 4.1 Reproducibility

Every choice that could vary across runs is pinned:

- Chaos Mesh Helm chart pinned to `2.7.4`
- LLM `temperature=0.0`
- Deterministic `event_id` hashing
- `--version` pinned in all Helm installs
- `pyproject.toml` declares all Python dependencies

### 4.2 Zero-Cost Operation

The entire testbed runs without paid services:

| Component | Cost |
|---|---|
| Kind, Prometheus, Loki, Tempo, Grafana | Free / OSS |
| Chaos Mesh | Free / OSS |
| Ollama + open-weight models | Free |
| GitHub Actions (for CI) | Free tier |

Frontier-model APIs are used only as **baselines**, and only when the
research design requires them.

### 4.3 Safety

The architecture treats "the LLM said so" as insufficient grounds for
action. This is codified at every layer:

- **L3:** structured output prevents free-form hallucinations from reaching
  downstream code.
- **L4:** severity is derived from a deterministic map, not from the LLM.
- **L5 (planned):** a safety gate validates any proposed remediation action
  against SLO invariants before execution.

This is the "aegis" in AegisOps: autonomous **and** safe.

---

## 5. Known Limitations (Phase 1)

Honest limitations are part of scientific documentation:

1. **Logs are not yet wired into the OTel Collector pipeline.** Online
   Boutique writes to stdout; Loki captures via the OTel HTTP exporter
   only if the application emits OTLP. Grafana Alloy integration is planned.
2. **Tempo is not yet consumed by the normalizer.** Trace data is available
   in Tempo but not surfaced as `TelemetryEvent`s. This is deferred to
   Phase 3, when the agentic RCA design needs it.
3. **Single-model baseline.** Only `qwen2.5:7b` has been evaluated so far.
   Model comparison studies begin in Phase 2.
4. **No safety-gated remediation yet.** The agent produces recommendations
   but does not execute them. Execution is the core of Phase 4.

---

## 6. Extension Points

The architecture is designed to be extended along three axes:

| Axis | Example extension | What it touches |
|---|---|---|
| **New backend** | Kubernetes events, cloud provider APIs | Add one `BackendClient` subclass |
| **New agent** | Aegis-CI, Aegis-Heal | Reuse `LLMProvider` + `TelemetryEvent` schemas |
| **New model** | GPT-4, Claude, Gemini | Add one `LLMProvider` subclass |

None of these requires changes to the other layers. This is the central
design property that makes AegisOps a research platform rather than a
single-application tool.