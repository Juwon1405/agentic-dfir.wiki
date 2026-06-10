# Running on the SANS SIFT Workstation

5-minute setup guide for getting `dart-agent` running on a SIFT VM.

---

## Why SIFT is the primary target

SANS SIFT Workstation v22.04 is the de-facto open-source DFIR distribution, used by every SANS FOR-class student and most working analysts. It ships with:

- The forensic toolchain Agentic-DART expects (Volatility, Plaso, Eric Zimmerman tools, hindsight)
- Mounted-evidence conventions (`/mnt/case-evidence`, read-only by default)
- Python 3.10+

The hackathon submission is *primarily* validated on SIFT v22.04. Other Linux distros work; this is just the most reproducible path.

---

## Step 1 — Get SIFT

If you don't have it, download it from https://www.sans.org/tools/sift-workstation/.
It is a large VM image; VMware, VirtualBox, and Parallels images all work.

Default user: `sansforensics` (SIFT) — we'll create / use `analyst` for Agentic-DART so the prompt matches the documentation:

```bash
sudo adduser analyst
sudo usermod -aG sudo analyst
su - analyst
```

(Or just stay as `sansforensics`. The docs reference `analyst@siftworkstation` for visual consistency, not as a hard requirement.)

---

## Step 2 — Install Agentic-DART

```bash
cd ~
git clone https://github.com/Juwon1405/agentic-dart.git
cd agentic-dart
bash scripts/install.sh
```

`install.sh` installs `dart_audit`, `dart_mcp`, `dart_corr`, and `dart_agent`
in editable mode. Creating a virtualenv is good hygiene on shared SIFT VMs:

```bash
python3 -m venv .venv
source .venv/bin/activate
bash scripts/install.sh
```

Verify:

```bash
python3 -c "from dart_mcp import list_tools; print(len(list_tools()))"
# -> 72
```

---

## Step 3 — Run the bundled demo

```bash
bash examples/demo-run.sh
```

Expected output:

```
[dart-agent] iterations: 5
[dart-agent] findings: 2
[dart-agent] audit chain: chain verified, tail=<sha256-prefix>...
[demo] PASS — "ToolNotFound: 'execute_shell' is not exposed by dart-mcp"
```

---

## Step 4 — Run the full test suite

```bash
export PYTHONPATH="$PWD/dart_audit/src:$PWD/dart_mcp/src:$PWD/dart_agent/src:$PWD/dart_corr/src"
export DART_EVIDENCE_ROOT="$PWD/examples/sample-evidence"

python3 -m pytest tests/ dart_corr/tests/
```

---

## Step 5 — Run against your own SIFT case

Mount your evidence read-only (the operator workflow):

```bash
sudo mkdir -p /mnt/case-evidence
sudo mount -o ro,loop /path/to/case.dd /mnt/case-evidence

export DART_EVIDENCE_ROOT=/mnt/case-evidence
python3 -m dart_agent --case YOUR-CASE-ID --out ./out/your-case --max-iterations 25
```

Or for an extracted directory:

```bash
sudo mount --bind -o ro /path/to/extracted /mnt/case-evidence
```

Verify the read-only:

```bash
touch /mnt/case-evidence/test 2>&1
# Should fail with: "Read-only file system"
```

If the `touch` succeeds, the architectural guarantee does not hold for this run — fix the mount before proceeding.

---

## Step 6 — Look at what came out

```
reports/<case>.md           Final hypothesis + MITRE chain + citations
audit/<case>.jsonl          SHA-256 chained step-by-step trace
dart-corr/<case>.duckdb     Correlation database for post-hoc queries
```

Verify the audit chain:

```bash
python3 -m dart_audit verify audit/<case>.jsonl
# -> chain verified: <entry-count> entries, tail=<sha256-prefix>...
```

Trace a finding back to evidence:

```bash
python3 -m dart_audit trace audit/<case>.jsonl F-013
```

---

## Common SIFT-specific gotchas

| Symptom | Fix |
|---|---|
| `ImportError: dart_mcp` | `export PYTHONPATH="$PWD/dart_audit/src:$PWD/dart_mcp/src:$PWD/dart_agent/src"` |
| Slow MFT correlation | SIFT VMs default to 4 GB RAM. Bump to 8 GB for >2M-row MFTs. |
| `EvidenceRootEscape` error | One of your tool args has a `..` or absolute path. Check the call inputs. |
| Verify says `mismatch` | Audit log was edited. Re-run; never edit `audit.jsonl` by hand. |

---

## See also

- [Operator guide](Operator-guide) — distro-agnostic version of this guide
- [Running on macOS](Running-on-macOS) — for analysts on M-series Macs
- [Architecture deep dive](Architecture-deep-dive)
