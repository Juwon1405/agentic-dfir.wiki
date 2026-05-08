# Running on macOS

5-minute setup guide for analysts on M-series Macs (or Intel Macs running macOS 12+).

---

## Why this guide exists

SIFT is the primary target, but a lot of working analysts on the road use macOS as their daily driver. Agentic-DART has zero native dependencies and runs cleanly on macOS — the only difference is mount conventions.

---

## Prerequisites

- macOS 12 (Monterey) or later, Intel or Apple Silicon
- Python 3.10+ (`python3 --version`)
- Homebrew is convenient but not required

---

## Step 1 — Install

```bash
cd ~
git clone https://github.com/Juwon1405/agentic-dart.git
cd agentic-dart
bash scripts/install.sh
```

If `install.sh` complains about `pip --break-system-packages`, your Python is managed by Homebrew with PEP 668. Use a venv:

```bash
python3 -m venv .venv
source .venv/bin/activate
bash scripts/install.sh
```

Verify:

```bash
python3 -c "from dart_mcp import list_tools; print(len(list_tools()))"
# → 35
```

---

## Step 2 — Run the bundled demo

```bash
bash examples/demo-run.sh
```

If this prints `chain verified` and `PASS — ToolNotFound`, you're good.

---

## Step 3 — Run all 31 tests

```bash
export PYTHONPATH="$PWD/dart_audit/src:$PWD/dart_mcp/src:$PWD/dart_agent/src"
export DART_EVIDENCE_ROOT="$PWD/examples/sample-evidence"

for t in tests/test_audit_chain.py tests/test_mcp_surface.py tests/test_mcp_bypass.py tests/test_agent_self_correction.py tests/test_live_mcp.py; do
    python3 "$t"
done
```

---

## Step 4 — Mount evidence read-only on macOS

macOS doesn't have Linux's `mount -o ro,loop`. Use one of:

### Option A: hdiutil (DMG / disk image)

```bash
sudo hdiutil attach -readonly -nomount /path/to/case.dmg
# returns: /dev/disk5
sudo mkdir -p /Volumes/case-evidence
sudo mount -t hfs -r /dev/disk5s2 /Volumes/case-evidence
export DART_EVIDENCE_ROOT=/Volumes/case-evidence
```

### Option B: Bind-mount via FUSE (extracted directory)

```bash
brew install --cask macfuse
brew install gromgit/fuse/bindfs

mkdir -p /tmp/case-evidence
bindfs -r -o ro /path/to/extracted /tmp/case-evidence
export DART_EVIDENCE_ROOT=/tmp/case-evidence
```

### Option C: Just promise yourself you won't write (last resort)

```bash
export DART_EVIDENCE_ROOT=/path/to/extracted
```

This skips the OS-level read-only enforcement. The Layer 1 (MCP surface) and Layer 2 (path safety) guarantees still hold — no function on the surface can write — but the OS no longer rejects writes from the rest of your Python environment. See [Threat model](Threat-model) for the layer breakdown.

---

## Step 5 — Run against your case

```bash
python3 -m dart_agent --case YOUR-CASE-ID --out ./out/your-case
```

(Evidence root is read from `$DART_EVIDENCE_ROOT` set in Step 4 — it is an env var, not a CLI flag.)

Outputs land in `reports/`, `audit/`, `dart-corr/` under the current dir.

---

## macOS-specific function support

`dart-mcp` includes 4 macOS-specific functions:

| Function | Artifact source |
|---|---|
| `parse_unified_log` | `log show --style ndjson --start ... --end ... > unifiedlog.ndjson` |
| `parse_knowledgec` | `~/Library/Application Support/Knowledge/knowledgeC.db` |
| `parse_fsevents` | `/.fseventsd/` (root-only) — extract first via `fsevents-parser` or similar |
| `parse_launchd_plist` | Any `.plist` in the 5 standard launchd paths |

See the [MCP function catalog](MCP-function-catalog) for full references and example invocations.

---

## Apple Silicon notes

- All 31 tests pass on M1/M2/M3 (Python 3.11+).
- DuckDB has native ARM64 wheels — no Rosetta needed.
- If `pip install duckdb` falls back to building from source, upgrade pip: `pip install --upgrade pip`.

---

## Live mode on macOS

Live mode (real Claude API) works identically to Linux:

```bash
export ANTHROPIC_API_KEY=sk-ant-...
python3 -m dart_agent --mode live --case YOUR-CASE
```

See [Live-mode](Live-mode) for the wire-level details.

---

## See also

- [Operator guide](Operator-guide)
- [Running on SIFT](Running-on-SIFT)
- [`docs/running-on-macos.md`](https://github.com/Juwon1405/agentic-dart/blob/main/docs/running-on-macos.md)
