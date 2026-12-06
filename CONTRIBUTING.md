
# Contributing to AegisOps

> **AegisOps is a research-first repository.** Contributions are judged by
> whether they improve *reproducibility*, *evaluation rigor*, or *the safety
> layer*. A new failure scenario is worth more than a cosmetic refactor.

Thank you for considering a contribution. This document explains how to
contribute in a way that is useful to the project's research goals and easy
to review.

---

## 1. Code of Conduct

This project follows the [Contributor Covenant v2.1](https://www.contributor-covenant.org/version/2/1/code_of_conduct/).
By participating, you agree to uphold its standards. Report unacceptable
behavior to the maintainer privately (see §7).

---

## 2. What to Contribute (in order of value)

| Rank | Contribution | Why it matters |
|---|---|---|
| **1** | **A new labeled failure scenario** | The benchmark is the research instrument. Every new scenario increases statistical power. |
| **2** | **A new LLM provider** (OpenAI, Anthropic, Gemini) | Enables cross-model comparison studies. |
| **3** | **A new telemetry backend** (Kubernetes events, cloud APIs) | Extends what agents can reason over. |
| **4** | **Testbed robustness fixes** | Directly improves reproducibility. |
| **5** | **Documentation improvements** | Makes the artifact usable by others. |
| **6** | **Bug fixes** | Valuable, but lower priority than the above. |

**Out of scope:** UI polish, features unrelated to the three research thrusts,
and any change that makes the testbed *less* reproducible (e.g., removing
version pins).

---

## 3. Development Setup

### 3.1 Prerequisites

- Python ≥ 3.10
- Docker, `kind`, `kubectl`, `helm` (see `scripts/preflight.sh`)
- [Ollama](https://ollama.com/) (for local LLM inference)

### 3.2 First-time setup

```bash
git clone https://github.com/JawherKl/aegisops.git
cd aegisops

python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -e ".[dev]"

# Install the git hooks (required — see §5)
pre-commit install
pre-commit install --hook-type commit-msg

# Verify everything is in place
make doctor
```

`make doctor` checks Python modules, package files, CLI entry points, and
service health. **Do not open a PR until `make doctor` passes.**

---

## 4. The Most Valuable Contribution: A New Failure Scenario

A scenario is a Chaos Mesh experiment plus a ground-truth record. Adding one
takes about 30 minutes and has a large research impact.

### Step 1 — Choose a failure class from the taxonomy

Read [`docs/benchmark-spec.md`](../docs/benchmark-spec.md) §2. The class must
be one of:

- `T1.resource.stress-cpu` / `T1.resource.stress-memory`
- `T2.availability.pod-kill` / `T2.availability.pod-failure`
- `T3.communication.network-delay` / `-loss` / `-partition`

If you believe a **new tier** is needed, open a GitHub Discussion first. Do
not add a scenario outside the taxonomy without agreement.

### Step 2 — Write the Chaos Mesh manifest

Place it in `chaos/experiments/<scenario-name>.yaml`. Model it on an existing
file (e.g., `pod-kill-frontend.yaml`). Every manifest must:

- target exactly one service (`mode: one` or a precise selector),
- pin `duration`,
- use a deterministic `name`.

### Step 3 — Register the scenario

Add an entry to `chaos/runner/scenarios.yaml` with all required fields:

```yaml
<scenario-name>:
  manifest: chaos/experiments/<scenario-name>.yaml
  failure_class: T2.availability.pod-kill   # must match the taxonomy exactly
  target_service: frontend
  chaos_resource: PodChaos/<scenario-name>
  duration_seconds: 300
  parameters: {mode: one, duration: "5m"}
  expected_symptoms:
    - "frontend pod restarts"
    - "5xx rate spike on frontend"
```

`expected_symptoms` is **mandatory**. It defines what "correct diagnosis"
means for this scenario and is what the evaluation harness later compares
against.

### Step 4 — Run it and verify

```bash
python chaos/runner/inject.py --scenario <scenario-name> --clean
aegisops-collect --namespace online-boutique --lookback-minutes 10 --limit 30
```

You must see a **temporal cluster of events** around the injection window. If
you do not, the scenario is not observable and will not be usable in the
benchmark — adjust the metric queries or the log selector.

### Step 5 — Commit both files

```bash
git add chaos/experiments/<scenario-name>.yaml \
        chaos/runner/scenarios.yaml \
        benchmarks/chaos-ground-truth/inj-*.json
```

A PR that adds a scenario **without** a committed ground-truth record will be
asked to re-run the injection and commit the result. This is the rule that
keeps the benchmark reproducible.

---

## 5. Pre-Commit Hooks (Required)

This repository uses [`pre-commit`](https://pre-commit.com/) to enforce
formatting and catch common errors before they reach CI.

```bash
pre-commit install
pre-commit install --hook-type commit-msg
```

Hooks run automatically on `git commit`. To run them manually against all
files:

```bash
pre-commit run --all-files
```

See [`.pre-commit-config.yaml`](../.pre-commit-config.yaml) for the exact hook
set. **Do not bypass hooks with `git commit --no-verify`.** If a hook fails,
fix the underlying issue — that is the point.

---

## 6. Pull Request Process

### 6.1 Branch naming

```
feat/<short-description>       # new capability
fix/<short-description>        # bug fix
docs/<short-description>       # documentation only
chaos/<scenario-name>          # new failure scenario
```

### 6.2 Commit messages — Conventional Commits

This repository uses [Conventional Commits](https://www.conventionalcommits.org/).
Format:

```
<type>(<scope>): <short summary>

<optional body>

<optional footer>
```

Examples from this project's history:

```
feat(testbed): one-command Kind + Prometheus + Loki + Tempo stack
feat(telemetry): unified schema and normalizer for Prometheus + Loki
feat(rca): baseline LLM-driven RCA agent with Ollama provider
chaos: add network-loss scenario for cartservice
docs: complete Phase 1 documentation
fix(preflight): handle missing helm gracefully
```

The `commit-msg` pre-commit hook validates this format. PRs with non-conforming
messages will be squashed on merge.

### 6.3 What a good PR contains

1. **A focused change.** One scenario, one provider, one fix — not five.
2. **A test or a verification artifact.** For Python code, a unit test. For
   a scenario, a committed ground-truth JSON. For a testbed change, the output
   of `make doctor` before and after.
3. **A reproducibility note.** If the PR changes a dependency, a chart version,
   or an LLM setting, state why and what was pinned.
4. **Updated docs** if behaviour or the benchmark schema changed.

### 6.4 Review criteria

Reviewers will check, in order:

| Criterion | Question |
|---|---|
| **Reproducibility** | Can a fresh clone run this and get the same result? |
| **Observability** | Does the change produce telemetry that agents can consume? |
| **Safety** | Does the change affect remediation execution? If so, is the gate preserved? |
| **Documentation** | Is the change reflected in the relevant `docs/` file? |
| **Tests** | Is there evidence the change works? |

---

## 7. Reporting Security Issues

**Do not open a public issue for a security vulnerability.** Email the
maintainer directly (address in the repository profile) with:

- a description of the issue,
- steps to reproduce,
- the affected component,
- your suggested severity.

You will receive an acknowledgement within 72 hours. Coordinated disclosure
is expected: please do not publish the issue until a fix is released.

---

## 8. Research Collaboration and Data Sharing

AegisOps is a PhD artifact, and collaboration is welcome — but the project has
**reproducibility commitments** that collaborators must respect:

1. **Ground-truth records are append-only.** Never delete or rewrite an
   `inj-*.json` file. If a record is invalid, add a `notes` field explaining
   why; do not remove the file.
2. **Benchmark versioning is explicit.** Results must state which benchmark
   version they used (e.g., "AegisOps Benchmark v0.1"). See
   [`docs/benchmark-spec.md`](../docs/benchmark-spec.md) §5.
3. **Model settings must be recorded.** Any experiment using an LLM must
   report the model name, version, and `temperature` (default: `0.0`).
4. **Novelty is tracked publicly.** Before proposing a "new" contribution,
   read [`docs/related-work-log.md`](../docs/related-work-log.md) — the
   competitor map there is the source of truth for what already exists.

For research collaboration inquiries, open a GitHub **Discussion** (not an
issue) describing your interest and the artifact you would like to use or
extend.

---

## 9. License of Contributions

By submitting a pull request, you agree that your contribution is licensed
under the **MIT License**, the same license as the project. See
[`LICENSE`](../LICENSE).

If your contribution includes code from another project, state its license
in the PR description. Incompatible licenses (e.g., GPL) cannot be accepted.

---

## 10. Questions?

- **Usage questions:** GitHub Discussions
- **Bug reports:** GitHub Issues (use the template)
- **Security:** private email (see §7)
- **Research collaboration:** GitHub Discussions, tag `research`

Thank you for helping make autonomous DevOps safer.
