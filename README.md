# NPX Loop Crew

CrewAI-based iterative loop that drives `npx` commands with a single agent and a sandboxed tool. The CLI accepts an objective, builds commands, executes them with timeouts, and stops on success or after a max iteration count. Logs are persisted to JSONL for traceability.

## Installation
```bash
python -m venv .venv
source .venv/bin/activate
pip install -e .[dev]
```

## Usage
```bash
python -m npx_loop_crew.main --objective "say hello" --npx_base "npx echo" --expected_regex "hello" --dry_run --verbose
```

Key flags:
- `--objective` (required): high-level goal for the agent.
- `--expected_regex`: marks success when matched in stdout.
- `--npx_base`: base NPX command, defaults to `NPX_BASE` env or `npx`.
- `--max_iters`: default 8.
- `--timeout_sec`: subprocess timeout (seconds), default 60.
- `--dry_run`: skip execution and just echo the command.
- `--verbose`: print iteration summaries.
- Success is detected via `--expected_regex` when provided, otherwise a zero return code without timeout acts as the simple predicate.

## Environment
- `NPX_BASE`: fallback for `--npx_base`.
- Logs are written to `./runs/<timestamp>.jsonl`.

## Safety
- Commands must start with `npx`; the tool rejects other bases.
- Timeouts guard each subprocess; outputs include `timed_out` and `duration_ms`.
- Use `--dry_run` to validate flows without running NPX.

## Logs
Each iteration is appended as JSONL with the agent decision and tool output. Example (pretty-printed):
```json
{
  "iteration": 1,
  "decision": {"next_args": "say hello", "rationale": "First attempt uses the user objective directly.", "is_done": false},
  "tool_result": {"cmd": "npx echo say hello", "returncode": 0, "stdout": "[dry run] npx echo say hello", "stderr": "", "timed_out": false, "duration_ms": 0.0},
  "success": true,
  "matched_regex": "hello"
}
```

## Tests
```bash
pytest
```

## Dry-run example
```bash
python -m npx_loop_crew.main --objective "print version" --npx_base "npx echo" --expected_regex "version" --dry_run --verbose
```
# o3c-test-clu-boucle-npx
# o3c-test-clu-boucle-npx2
# o3c-test-clu-boucle-npx2
