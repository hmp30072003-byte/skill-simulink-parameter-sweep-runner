---
name: simulink-parameter-sweep-runner
description: "Simulink Batch Parameter Sweep & Sensitivity Runner. Use when the user asks to automate simulink batch parameter sweep & sensitivity runner, run matlab simulink workflows (matlab.engine, Simulink.SimulationInput, parsim), or generate validated engineering outputs (sweep_summary.json, sensitivity_matrix.csv)."
license: MIT
compatibility: "Antigravity, Claude Code, OpenAI Codex (Python 3.10+)"
metadata:
  track: matlab_simulink
  author: hmp30072003-byte
  version: "1.0.0"
---

# Simulink Batch Parameter Sweep & Sensitivity Runner

## Purpose
Running multi-dimensional Simulink SimulationInput sweeps by hand leads to inconsistent workspace state and unlogged solver convergence failures.

## Engineering Context
Automates parsim/Simulink.SimulationInput grid and Latin-hypercube sweeps, captures solver warnings, and exports sensitivity rankings.

## Step-by-Step Usage Instructions
1. **Inspect inputs and references**: Read `references/api-cheatsheet.md` and
   `examples/sample-input.json` before invoking the script.
2. **Validate in dry-run / mock mode first**: Run `run_simulink_sweep.py` with `--dry-run`
   to verify parameter bounds, schema compliance, and expected output files without
   consuming floating CAE/MATLAB licenses.
3. **Execute live backend (when licensed tool is available)**: Omit `--dry-run` only
   after confirming an active host license and backing up target project files.
4. **Audit outputs**: Inspect generated JSON/CSV artifacts and report pass/fail margins.

## CLI Argument Specifications
Script path: `scripts/run_simulink_sweep.py`

| Flag | Description |
| --- | --- |
| `--model` | CLI parameter for `run_simulink_sweep.py` |
| `--grid-json` | CLI parameter for `run_simulink_sweep.py` |
| `--solver` | CLI parameter for `run_simulink_sweep.py` |
| `--dry-run` | CLI parameter for `run_simulink_sweep.py` |
| `--output` | CLI parameter for `run_simulink_sweep.py` |

Example invocation:
```bash
python .agents/skills/simulink-parameter-sweep-runner/scripts/run_simulink_sweep.py --input .agents/skills/simulink-parameter-sweep-runner/examples/sample-input.json --dry-run --output ./out
```

## Expected Outputs
- `sweep_summary.json`
- `sensitivity_matrix.csv`

## Safety Boundaries
- Always start with `--dry-run` when validating untrusted inputs or running in CI.
- Never overwrite source CAD/FEA/Simulink model files in place; write artifacts to a
  dedicated `--output` directory.
- Reject non-physical parameters (negative loads, zero denominators, inverted
  temperature bounds) before invoking external engine APIs.
- Never embed proprietary license keys, server hostnames, or credentials in outputs.
