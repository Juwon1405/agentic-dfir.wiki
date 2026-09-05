# dfir-agent · Senior-analyst loop

The wrapper loop that orchestrates the agent's reasoning. `dfir-agent` is the only Python package in the project that contains *control flow* for the agent. The other four (`dfir_mcp`, `dfir_corr`, `dfir_audit`, `dfir_playbook`) are typed surfaces, helpers, or data.

---

## What it owns

- The senior-analyst loop (`DeterministicAnalyst.run()` in `dfir_agent/src/dfir_agent/__init__.py`)
- Two execution modes: `deterministic` and `live`
- Hypothesis state machine (`v1` → `v2` → ... with confidence scoring)
- The finding serializer, which attaches to each finding the `audit_id`s of the MCP calls that produced it

## What it does *not* own

- The forensic functions themselves — those live in [dfir-mcp](dfir-mcp)
- Cross-artifact joins — those live in `dfir-corr`
- The audit chain — that lives in `dfir-audit`
- Any sequencing rule — those live in `dfir-playbook` YAML

The agent is deliberately small. The whole loop is under 800 lines.

---

## The loop, in pseudocode

```
hypothesis = initial_hypothesis(case_metadata)
audit_chain = AuditLogger(case=case_id)

for iteration in range(max_iterations):
    next_call = decide_next_call(hypothesis, playbook)
    if next_call is None:
        break

    inputs = next_call.args
    output = call_tool(next_call.name, inputs)        # via dfir-mcp
    audit_id = audit_chain.log(next_call.name, inputs, output, ...)

    contradictions = correlate(output, prior_state)    # via dfir-corr
    if contradictions:
        hypothesis = revise(hypothesis, contradictions)

    if hypothesis.confidence >= 0.9:
        break

emit_findings(hypothesis, audit_chain)
```

Five things to notice:

1. The agent never bypasses `dfir-mcp`. It cannot call anything that isn't on the [MCP function catalog](MCP-function-catalog).
2. Every tool call is logged before the result is consumed. The audit chain is not best-effort — it is load-bearing.
3. Correlation runs *before* hypothesis revision. The agent does not get to decide whether to look for contradictions; `dfir-corr` always runs.
4. Revision is mandatory if `dfir-corr` flags `UNRESOLVED`. The agent cannot "ignore" a contradiction.
5. Every finding carries the `audit_id`s of the MCP calls that produced it. `python3 -m dfir_audit trace` walks them back to the artifact reads.

---

## Modes

### Deterministic

```bash
export DFIR_EVIDENCE_ROOT=/mnt/case-evidence
python3 -m dfir_agent --case CASE-ID --out ./out/CASE-ID --mode deterministic
```

Uses a scripted decision policy (in `dfir_agent/src/dfir_agent/__init__.py`) that mimics what a senior analyst would call next given the current state. No external service. Suitable for CI, reproducibility checks, and air-gapped runs.

### Live

```bash
export ANTHROPIC_API_KEY=sk-ant-...
export DFIR_EVIDENCE_ROOT=/mnt/case-evidence
python3 -m dfir_agent --case CASE-ID --out ./out/CASE-ID --mode live
```

Connects an actual Claude model (default: `claude-haiku-4-5`) over JSON-RPC stdio MCP. The model picks the next call based on its judgment, but the surface is the same 48-native-function set, and the read-only / audit-chain guarantees still hold.

See [Live-mode](Live-mode) for the wire-level details.

---

## Files

```
dfir_agent/src/dfir_agent/
├── __init__.py        # public entry point + DeterministicAnalyst class
│                      # (loop, hypothesis state machine, finding serializer
│                      #  all live here — the agent is small enough to keep
│                      #  its control flow in a single file)
├── __main__.py        # CLI (argparse)
└── live.py            # live-mode (MCP stdio + Claude API)
```

The `DeterministicAnalyst` class in `__init__.py` is the senior-analyst loop. Its `run()` method walks four phases (`_phase_timeline` → `_phase_hypothesis` → `_phase_validate_usb` → `_phase_finalize`) and emits a `report()` dict at the end. The `live.py` module is a thin alternative entry point that wires `DeterministicAnalyst` over MCP stdio + Claude API instead of direct Python imports.

---

## See also

- [Architecture deep dive](Architecture-deep-dive) — design rationale
- [Operator guide](Operator-guide) — running it on real evidence
- [Live-mode](Live-mode) — wire-level details for live mode
