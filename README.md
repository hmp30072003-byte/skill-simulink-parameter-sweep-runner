# Simulink Batch Parameter Sweep & Sensitivity Runner

An Open Agent Skills (`agentskills.io`) compliant engineering automation skill for
**MATLAB SIMULINK** workflows, compatible with **Google Antigravity**, **Claude Code**,
and **OpenAI Codex**.

## Problem Statement
Running multi-dimensional Simulink SimulationInput sweeps by hand leads to inconsistent workspace state and unlogged solver convergence failures.

## Engineering Context
Automates parsim/Simulink.SimulationInput grid and Latin-hypercube sweeps, captures solver warnings, and exports sensitivity rankings.

Key integrated APIs and concepts:
- `matlab.engine`
- `Simulink.SimulationInput`
- `parsim`

## Architecture

```mermaid
flowchart LR
    U[Engineer / Coding Agent] -->|Prompt triggers SKILL.md| S[".agents/skills/simulink-parameter-sweep-runner/SKILL.md"]
    S -->|CLI + JSON/Args| P["scripts/run_simulink_sweep.py"]
    P -->|--dry-run| M["Deterministic Python Physics / Mock Kernel"]
    P -->|live mode| E["Vendor API (matlab.engine, Simulink.SimulationInput)"]
    M --> O["Structured Artifacts (sweep_summary.json, sensitivity_matrix.csv)"]
    E --> O
    O --> T["pytest CI Verification"]
```

## Quick Install

### Google Antigravity
Copy `.agents/skills/simulink-parameter-sweep-runner` into your project `.agents/skills/` or global
`~/.gemini/antigravity/skills/` directory:
```bash
cp -r .agents/skills/simulink-parameter-sweep-runner ~/.gemini/antigravity/skills/simulink-parameter-sweep-runner
```

### Claude Code
Copy the skill folder into your repository's `.claude/skills/` or user
`~/.claude/skills/` directory:
```bash
mkdir -p .claude/skills && cp -r .agents/skills/simulink-parameter-sweep-runner .claude/skills/simulink-parameter-sweep-runner
```

### OpenAI Codex
Codex natively discovers `.agents/skills/<skill-name>/SKILL.md` at the repository
root or under `$CODEX_HOME/skills/`:
```bash
mkdir -p ~/.codex/skills && cp -r .agents/skills/simulink-parameter-sweep-runner ~/.codex/skills/simulink-parameter-sweep-runner
```

## Usage Example

```bash
python .agents/skills/simulink-parameter-sweep-runner/scripts/run_simulink_sweep.py --input .agents/skills/simulink-parameter-sweep-runner/examples/sample-input.json --dry-run --output ./out
```

Run the license-free CI test suite:
```bash
pytest -v
```

## Repository Structure
- `.agents/skills/simulink-parameter-sweep-runner/SKILL.md` — Open Agent Skills specification and safety boundaries
- `.agents/skills/simulink-parameter-sweep-runner/scripts/run_simulink_sweep.py` — Parameterized Python CLI with `--dry-run`
- `.agents/skills/simulink-parameter-sweep-runner/references/api-cheatsheet.md` — API & parameter reference table
- `.agents/skills/simulink-parameter-sweep-runner/examples/` — Sample inputs, outputs, and prompt walkthrough
- `tests/` — `pytest` unit test suite running without proprietary licenses
- `.github/workflows/ci.yml` — Automated linting, `SKILL.md` schema check, and `pytest` CI

## License
MIT License — see [LICENSE](LICENSE).
