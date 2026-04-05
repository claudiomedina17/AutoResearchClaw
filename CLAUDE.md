# CLAUDE.md — AutoResearchClaw

## Project Overview

AutoResearchClaw is a **fully autonomous 23-stage academic research pipeline**. Given a research topic, it produces a complete conference-ready paper: literature review, hypothesis generation, experiment design, code generation & sandboxed execution, statistical analysis, multi-agent peer review, and LaTeX export. No human intervention required (with `--auto-approve`).

**Version**: 0.3.1 (v0.3.2 tag exists)
**License**: MIT
**Python**: 3.11+
**Build system**: Hatchling

## Quick Reference

```bash
# Install (editable)
pip install -e .

# Install with dev dependencies
pip install -e ".[dev]"

# Run pipeline
researchclaw run --topic "Your topic" --auto-approve

# Run tests
pytest tests/

# Validate config
researchclaw validate --config config.yaml

# Health check
researchclaw doctor
```

## Repository Structure

```
AutoResearchClaw/
├── researchclaw/                # Main package
│   ├── __init__.py              # Version string (0.3.1)
│   ├── cli.py                   # CLI entry point (`researchclaw` command)
│   ├── config.py                # RCConfig dataclass, YAML loading, validation
│   ├── adapters.py              # AdapterBundle (notifications, OpenClaw bridge)
│   ├── prompts.py               # LLM prompt templates
│   ├── quality.py               # Quality scoring
│   ├── hardware.py              # Hardware detection (GPU/MPS/CPU)
│   ├── health.py                # Health check / doctor command
│   ├── evolution.py             # Self-learning lessons from runs
│   ├── report.py                # Report generation
│   ├── pipeline/
│   │   ├── stages.py            # 23-stage IntEnum, transitions, gate logic, rollback
│   │   ├── contracts.py         # StageContract (required_keys, produced_keys, gate flag)
│   │   ├── executor.py          # Stage executor dispatch table (_STAGE_EXECUTORS)
│   │   ├── runner.py            # execute_pipeline(), execute_iterative_pipeline()
│   │   ├── stage_impls/         # Individual stage implementations
│   │   ├── verified_registry.py # Anti-fabrication system
│   │   ├── code_agent.py        # CLI-agent code generation backend
│   │   ├── opencode_bridge.py   # OpenCode Beast Mode integration
│   │   ├── experiment_diagnosis.py
│   │   └── experiment_repair.py
│   ├── llm/
│   │   ├── client.py            # LLMClient (OpenAI-compatible), from_rc_config()
│   │   ├── anthropic_adapter.py # Anthropic API adapter
│   │   └── acp_client.py        # ACP (Agent Communication Protocol) client
│   ├── experiment/
│   │   ├── sandbox.py           # ExperimentSandbox (local subprocess execution)
│   │   ├── runner.py            # ExperimentRunner
│   │   ├── git_manager.py       # ExperimentGitManager
│   │   ├── validator.py         # AST check, security scan, import check, auto-repair
│   │   └── visualize.py         # matplotlib charts
│   ├── knowledge/
│   │   └── base.py              # KnowledgeBase (markdown, 23-stage category map)
│   ├── literature/              # Literature search & collection
│   ├── web/                     # Web crawling, search, PDF extraction
│   ├── metaclaw_bridge/         # MetaClaw cross-run learning integration
│   ├── docker/                  # Domain-specific Dockerfiles
│   ├── skills/                  # Built-in skill library (domain, experiment, tooling)
│   ├── templates/               # Paper templates and styles
│   ├── agents/                  # Multi-agent subsystems
│   ├── feedback/                # Feedback analysis
│   ├── domains/                 # Domain-specific adapters
│   ├── servers/                 # Server implementations
│   ├── mcp/                     # MCP integration
│   └── utils/                   # Shared utilities
├── tests/                       # 77 test files, ~2400+ tests
│   ├── conftest.py              # Shared fixtures
│   ├── test_rc_*.py             # Core pipeline unit tests
│   ├── test_*.py                # Feature-specific tests
│   ├── e2e_real_llm.py          # End-to-end test (requires LLM API key)
│   └── e2e_docker_sandbox.py    # Docker sandbox E2E test
├── docs/                        # Documentation, changelogs, guides
├── .claude/skills/              # Claude Code skill definitions
├── pyproject.toml               # Build config, dependencies, entry points
├── config.researchclaw.example.yaml  # Config template (tracked)
├── CONTRIBUTING.md              # Contribution guidelines
├── RESEARCHCLAW_CLAUDE.md       # Pipeline reference for AI agents
└── RESEARCHCLAW_AGENTS.md       # Agent configuration reference
```

## Configuration

- **`config.researchclaw.example.yaml`** — Tracked template (never add secrets here)
- **`config.arc.yaml`** — Local config created by `researchclaw init` (gitignored)
- **`config.yaml`** — Also gitignored, supported as fallback

Key config sections:
- `project.name` / `project.mode` — Project identity
- `research.topic` — The research question
- `llm.base_url` / `llm.api_key` / `llm.primary_model` — LLM provider settings
- `experiment.mode` — `simulated`, `sandbox`, `docker`, `ssh_remote`, or `colab_drive`
- `experiment.sandbox.python_path` — Python interpreter for sandbox mode
- `security.hitl_required_stages` — Gate stage numbers (default: [5, 9, 20])

## 23-Stage Pipeline

| Phase | Stages | Key |
|-------|--------|-----|
| A: Research Scoping | 1-2 | Define topic, decompose sub-problems |
| B: Literature Discovery | 3-6 | Search, collect, screen **[GATE@5]**, extract |
| C: Knowledge Synthesis | 7-8 | Cluster, generate hypotheses |
| D: Experiment Design | 9-11 | Design **[GATE@9]**, codegen, resource plan |
| E: Experiment Execution | 12-13 | Run experiments, iterative refinement |
| F: Analysis & Decision | 14-15 | Statistical analysis, proceed/pivot/iterate |
| G: Paper Writing | 16-19 | Outline, draft, peer review, revision |
| H: Finalization | 20-23 | Quality **[GATE@20]**, archive, export, citation verify |

Gate stages (5, 9, 20) require approval or `--auto-approve`.

## Development Workflow

### Setup

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"
researchclaw init  # creates config.arc.yaml
```

### Running Tests

```bash
# All tests
pytest tests/

# Core pipeline tests only
pytest tests/test_rc_*.py -q --tb=short

# Specific module
pytest tests/test_rc_runner.py -v

# E2E with real LLM (requires API key)
python tests/e2e_real_llm.py
```

### Dependencies

**Core**: `pyyaml`, `rich`, `arxiv`, `numpy`
**Optional extras**:
- `[dev]` — pytest, httpx
- `[anthropic]` — httpx (for Anthropic adapter)
- `[web]` — scholarly, crawl4ai, tavily-python
- `[pdf]` — PyMuPDF
- `[all]` — everything above + matplotlib, scipy, huggingface-hub

### CLI Entry Points

The `researchclaw` command is defined in `pyproject.toml` → `researchclaw.cli:main`.

Key subcommands:
- `researchclaw run` — Execute the pipeline
- `researchclaw validate` — Validate config
- `researchclaw doctor` — Health check
- `researchclaw init` / `researchclaw setup` — Initialize config

## Experiment Modes

| Mode | Description | Config |
|------|-------------|--------|
| `simulated` | LLM generates synthetic results (no code execution) | `experiment.mode: simulated` |
| `sandbox` | Execute generated code locally via subprocess | `experiment.mode: sandbox` |
| `docker` | Execute in domain-specific Docker containers (CUDA 12.4) | `experiment.mode: docker` |
| `ssh_remote` | Execute on remote GPU server via SSH | `experiment.mode: ssh_remote` |
| `colab_drive` | Google Colab integration | `experiment.mode: colab_drive` |
| `agentic` | Route to OpenCode Beast Mode for complex experiments | `experiment.mode: agentic` |

Domain-specific Dockerfiles live in `researchclaw/docker/` (biology, chemistry, physics, math, economics, generic).

## Multi-Agent Subsystems

- **CodeAgent** (`pipeline/code_agent.py`) — Multi-phase code generation with architecture planning, sequential generation, and AST validation
- **BenchmarkAgent** (`agents/benchmark_agent/`) — Dataset and baseline selection (Surveyor, Selector, Acquirer, Validator sub-agents)
- **FigureAgent** (`agents/figure_agent/`) — Figure generation (Planner, CodeGen, Renderer, Critic, Integrator sub-agents)
- **VerifiedRegistry** (`pipeline/verified_registry.py`) — Anti-fabrication system ensuring experiment metrics in papers match actual results
- **ExperimentRepair** (`pipeline/experiment_repair.py`) — Auto-diagnose and repair failed experiments (up to 10 rounds)

## Pipeline Execution Flow

1. Load config, detect hardware (GPU/MPS/CPU via `hardware.py`), validate paths
2. For each of 23 stages: build LLM prompt → execute → validate outputs against `StageContract` → write checkpoint
3. Gate stages (5, 9, 20) pause for approval (or auto-approve)
4. Stage 15 (RESEARCH_DECISION) can PIVOT (→ stage 8) or REFINE (→ stage 13)
5. Failed experiments trigger self-healing via `experiment_diagnosis.py` + `experiment_repair.py`
6. Finalization exports LaTeX, BibTeX, charts, and a 4-layer citation verification report

Checkpoints are written to `run_dir/checkpoint.json`; resume with `--from-stage`.

## Code Conventions

- **No CI/CD workflows** in this repo currently — rely on local `pytest tests/` before pushing.
- **Test naming**: `test_rc_*.py` for core pipeline tests, `test_<feature>.py` for feature tests.
- **Imports**: Use absolute imports from `researchclaw.*` (e.g., `from researchclaw.pipeline.runner import execute_pipeline`).
- **Config loading**: Always use `RCConfig.load()` factory; never parse YAML manually.
- **LLM calls**: Go through `LLMClient` (`researchclaw/llm/client.py`), never call APIs directly.
- **Stage execution**: New stages must be registered in `_STAGE_EXECUTORS` dispatch table in `executor.py` and have a matching `StageContract` in `contracts.py`.
- **Stage implementations**: Individual stage logic lives in `pipeline/stage_impls/` (e.g., `_topic.py`, `_literature.py`, `_paper_writing.py`).
- **Code validation**: All generated experiment code passes through `validator.py` (AST + security scan) before execution.
- **Encoding**: Always use UTF-8 for file I/O — several bug fixes address encoding issues on Windows.
- **Cross-platform**: Code must work on Linux, macOS, and Windows. Guard `os.getuid()`/`os.getgid()` calls and handle Windows-specific path issues.
- **Type hints**: Uses `from __future__ import annotations` throughout; dataclasses and enums are preferred.
- **Null byte sanitization**: LLM responses are sanitized for null bytes before processing (see recent fix).
- **Retry/backoff**: Bounded exponential backoff with caps — never unbounded retries.

## Key APIs

```python
# Pipeline
from researchclaw.pipeline.runner import execute_pipeline, execute_iterative_pipeline
from researchclaw.pipeline.executor import execute_stage

# Config
from researchclaw.config import RCConfig, load_config

# LLM
from researchclaw.llm.client import LLMClient

# Experiment
from researchclaw.experiment.validator import validate_code, security_scan, check_imports
from researchclaw.experiment.sandbox import ExperimentSandbox
from researchclaw.experiment.visualize import generate_all_charts

# Adapters
from researchclaw.adapters import AdapterBundle
```

## PR Guidelines

- Branch from `main`
- One concern per PR
- Ensure `pytest tests/` passes
- Include tests for new functionality

## Literature & Citation System

- **Search sources**: OpenAlex, Semantic Scholar, arXiv (clients in `researchclaw/literature/`)
- **4-layer citation verification** (`literature/verify.py`): arXiv ID check → CrossRef/DataCite DOI → Semantic Scholar title match → LLM relevance scoring
- **Novelty scoring** (`literature/novelty.py`): Evaluates research novelty against existing work
- **Caching**: Results cached in `.researchclaw_cache/` (gitignored)

## Output Artifacts

A completed run produces in `artifacts/<run-id>/`:

```
stage-1/ through stage-23/     # Per-stage outputs
stage-10/experiment.py          # Generated experiment code
stage-12/runs/run-1.json        # Execution results
stage-14/experiment_summary.json # Aggregated metrics
stage-14/results_table.tex       # LaTeX results table
stage-17/paper_draft.md          # Full paper draft
stage-22/charts/                 # Generated visualizations
pipeline_summary.json            # Overall status
```

## Sensitive Files (never commit)

- `config.yaml`, `config.arc.yaml`, `config_*.yaml`
- `.env`, `*.secret`, `user_token_cache.json`
- `artifacts/`, `output/`, experiment run directories
