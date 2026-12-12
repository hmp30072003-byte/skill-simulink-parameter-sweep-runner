# Prompt Walkthrough: Simulink Batch Parameter Sweep & Sensitivity Runner

## Example User Prompt
> "Use `simulink-parameter-sweep-runner` to validate baseline parameters in dry-run mode, inspect
> the margins, and summarize whether the design gate passes."

## Agent Execution Flow
1. Agent triggers `simulink-parameter-sweep-runner` based on `SKILL.md` description match.
2. Agent executes:
   ```bash
   python .agents/skills/simulink-parameter-sweep-runner/scripts/run_simulink_sweep.py --input .agents/skills/simulink-parameter-sweep-runner/examples/sample-input.json --dry-run --output ./out
   ```
3. Agent parses the JSON output (`examples/sample-output.json` schema) and
   presents key engineering metrics, safety margins, and any flagged violations.
