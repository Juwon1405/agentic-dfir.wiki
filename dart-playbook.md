# dart-playbook · Sequencing rules in YAML

The agent's playbook. A YAML file that encodes "what should a senior analyst look at next, given the current state of the case?" — without writing imperative Python.

---

## Why YAML, not Python

The whole point of `architecture-first, not prompt-first` is that *operator-tunable* rules don't live in the model's prompt. They live in YAML the operator can read and edit.

A Python playbook would couple the rules to the agent's release cycle. A YAML playbook is data: an analyst can fork the playbook, tune for their specific case class (web-app breach vs insider threat vs ransomware), and commit it to their own runbook repo.

---

## Bundled playbooks

| Playbook | Lines | Phases | Case classes | When to use |
|---|---:|---:|---:|---|
| `senior-analyst-v1.yaml` | 128 | 4 | 3 | Quick demos / simple insider-threat scenarios |
| **`senior-analyst-v2.yaml`** ⭐ | 845 | 10 | 10 | **Default. All real cases in 2026.** |

**v2 is the default for any new case.** v1 is kept for backward compatibility and tutorials.

---

## senior-analyst-v2 — methodology lineage

v2 synthesizes every authoritative source on modern DFIR practice into a single executable playbook. It is, in effect, an audit-chained encoding of how a senior analyst with 10+ years of frontline IR experience would approach a case.

### Primary frameworks

- **Mandiant M-Trends 2026** — 500K hours of 2025 IR engagements; informs the `posture` block (14-day dwell time, 22-second hand-off, 32%/11%/10% initial-access priors)
- **Mandiant Targeted Attack Lifecycle** — 8-phase model from Initial Recon to Complete Mission
- **SANS PICERL** — Preparation / Identification / Containment / Eradication / Recovery / Lessons learned
- **Lockheed Martin Cyber Kill Chain** — Hutchins, Cloppert & Amin 2011, *Intelligence-Driven Computer Network Defense*
- **David Bianco** — [Pyramid of Pain](https://www.sans.org/tools/the-pyramid-of-pain) (TTPs over IOCs) + [Hunting Maturity Model](https://www.sans.org/tools/hunting-maturity-model)
- **Diamond Model of Intrusion Analysis** — Caltagirone, Pendergast, Betz 2013 (adversary / capability / infrastructure / victim)
- **MITRE ATT&CK Enterprise v16** — 12 tactics, 200+ techniques, fully mapped
- **F3EAD** — Find, Fix, Finish, Exploit, Analyze, Disseminate (originally U.S. military targeting; standard in modern DFIR)
- **NIST SP 800-61 / 800-86 / 800-150**

### Case studies grounded in frontline reports (2024–2026)

- The DFIR Report — BlackSuit, Akira, Fog, Lynx, BlueSky, RansomHub, MEOWBACKCONN
- CISA #StopRansomware — Akira AA24-109A (Nov 2025)
- Verizon DBIR 2025/2026 — vulnerability exploitation +180%, third-party compromise 30% of breaches

### Field practitioners cited per technique

- **Sean Metcalf** — Active Directory attack detection, Kerberoasting/AS-REP roasting
- **Sarah Edwards** — macOS forensic analysis, KnowledgeC, unified log
- **Patrick Wardle** — *The Art of Mac Malware* persistence catalog
- **Hal Pomeranz** — Linux IR workflows, auditd methodology
- **Eric Zimmerman** — Windows artifact field semantics
- **Andrew Case** — memory forensics, Volatility
- **Florian Roth** — detection corpus, Sigma rules
- **JPCERT/CC** — *Detecting Lateral Movement through Tracking Event Logs*

---

## The 10 phases

```
P0  Volatility & scope               memory, sockets, credential signals
P1  Initial access vector triage     exploit (32%) / vishing (11%) / IAB (10%)
P2  Timeline reconstruction          MFT + AmCache + Prefetch + auditd + journal
P3  Anomaly surfacing                list anomalies WITHOUT explaining them
P4  Hypothesis formation             falsifiable, MITRE-named, data-source-named
P5  Kill-chain assembly              >=3 tactics, monotonic timestamps, audit_id
P6  Contradiction handling           UNRESOLVED -> revise (architecturally enforced)
P7  Attribution / Diamond Model      adversary / capability / infrastructure / victim
P8  Recovery-denial check            identity / virtualization / backup
P9  Finding emission                 audit_id citation enforced by serializer
```

Each phase has:

- **`rationale`** — why this order. Cited to source.
- **`pyramid_layer`** — where it sits in Bianco's Pyramid (foundation / middle / top / orientation / deliverable)
- **`mcp_calls`** — which `dart-mcp` functions to invoke
- **`anti_patterns`** — what naive analysts do wrong
- **`senior_analyst_heuristic`** — what experienced analysts actually do
- **`exit_criteria`** — when the phase is closed

---

## Anatomy of `senior-analyst-v2.yaml`

```yaml
version: 2
name: senior-analyst-v2
methodology_lineage: [mandiant_targeted_attack_lifecycle, lockheed_kill_chain, ...]

target_case_classes:
  - insider_threat_unauthorized_access
  - remote_hands_ip_kvm
  - living_off_the_land_execution
  - ransomware_response_recovery_denial      # M-Trends 2026 trend
  - identity_centric_intrusion               # Kerberoasting / AS-REP / token theft
  - vishing_initial_access                   # M-Trends 2026 #2 vector (11%)
  - exploit_initial_access                   # M-Trends 2026 #1 vector (32%)
  - third_party_compromise                   # DBIR 2025 - 30% of breaches
  - cloud_hybrid_lateral_movement            # on-prem <-> Entra ID pivot
  - division_of_labour_handoff               # M-Trends 2026 - 22-sec hand-off

posture:
  dwell_time_assumption_days: 14
  initial_access_priors:
    - vector: exploit_public_facing_app
      probability: 0.32
      mitre: T1190
    - vector: vishing_or_voice_phishing
      probability: 0.11
      mitre: T1566.004
    - vector: stolen_credentials_via_iab
      probability: 0.10
      mitre: T1078

  attacker_speed_assumption:
    initial_access_to_handoff_seconds: 22
    handoff_to_lateral_movement_minutes: 10
    lateral_to_domain_admin_hours: 6
    domain_admin_to_ransomware_hours: 32

sequence:
  - phase: P0_scope_and_volatility
    pyramid_layer: orientation
    rationale: |
      Memory and network state evaporate on reboot. Process tree,
      open sockets, and loaded drivers must be captured before
      anything else, even before reading disk artifacts.
      Senior-analyst principle (Eric Zimmerman): "Order of volatility
      is not a suggestion; it's a one-way door."
    mcp_calls: [get_process_tree, detect_credential_access]
    anti_patterns:
      - "Pulling the disk image before snapshotting memory"
      - "Rebooting 'to be safe' - destroys all volatile evidence"
      - "Running antivirus scan as first action - may quarantine evidence"
    exit_criteria:
      process_tree_captured: true
      credential_access_signals_logged: true
  # ... (P1-P9, see file for full)

next_call_decisions:
  - when_state: "no MFT timeline yet"
    call: extract_mft_timeline
    confidence_gain: 0.20
    rationale: "MFT is foundational - Eric Zimmerman: 'MFT is god'"
  # ... 25 rules total

contradiction_triggers:
  - id: timestomp_predates_alert
    rule: "If $SI < $FN AND mismatch_ts < alert_ts, persistence pre-existed"
    severity: critical
    mitre: T1070.006
  # ... 7 triggers total

stop_conditions:
  - condition: confidence >= 0.92
    action: emit_findings
  - condition: hypothesis_revision_count >= 5
    action: declare_complex_case_request_human
    note: |
      A case that has revised the hypothesis 5+ times is beyond what
      automated reasoning should commit to. Hand off to a human
      analyst with the audit chain attached.
```

---

## How the playbook gets executed

The agent reads the playbook at startup. Each iteration, it:

1. Determines the current phase based on what's been done
2. Reads `next_call_decisions` to pick the next MCP call
3. Invokes the call through `dart-mcp` (which is bounded by the architectural-first surface)
4. Logs result to the audit chain (`dart-audit`)
5. Runs `dart-corr` to surface contradictions
6. If a contradiction matches a `contradiction_trigger`, the hypothesis is mandatorily revised
7. Checks `stop_conditions` to decide whether to emit findings

In **deterministic mode** the agent follows this YAML literally. In **live mode** Claude can deviate, but every call still goes through the typed `dart-mcp` surface, and the contradiction triggers + stop conditions still apply.

---

## Writing your own playbook

1. Copy `senior-analyst-v2.yaml` to `<your-name>-v1.yaml`
2. Update `target_case_classes` for your scope
3. Tune `next_call_decisions` for your environment's priorities
4. Add environment-specific `contradiction_triggers`
5. Run with `--playbook <your-name>-v1.yaml`

The agent will follow your sequencing while the architectural guarantees (read-only, audit-chained, contradiction-aware) are unchanged. **A playbook cannot loosen architectural guarantees.** It can only choose *what* to call from the surface, never *expand* the surface.

---

## Files

```
dart_playbook/
├── README.md
├── senior-analyst-v1.yaml      # 128 lines, 4 phases (legacy)
└── senior-analyst-v2.yaml      # 845 lines, 10 phases (default)
```

---

## Six principles every senior analyst remembers

(From `senior-analyst-v2.yaml::operator_notes`)

1. **Phase order is strict.** Memory disappears. Volatility before disk, always.
2. **Hypotheses are falsifiable.** "Something bad happened" is not a hypothesis. "T1003.001 LSASS dump via comsvcs.dll executed at 14:23:09 UTC" is.
3. **Contradictions are gold.** When two artifacts disagree, that's the most valuable signal in the case. Smoothing it over is malpractice.
4. **Recovery-denial check is mandatory** for any modern ransomware case (M-Trends 2026 #1 trend). Endpoint encryption is the diversion, not the impact.
5. **Attribution is multi-vector.** Diamond Model with 4 corners or no attribution claim. Single-IOC attribution is what gets analysts fired.
6. **Findings cite audit_ids.** Always. The serializer refuses anything else — that's not a guideline, that's architecture.

---

## See also

- [dart-agent](dart-agent) — how the playbook gets executed
- [Architecture deep dive](Architecture-deep-dive)
- [Case-PtH-Timestomp](Case-PtH-Timestomp) — worked example showing the v2 phases in action
- [`dart_playbook/senior-analyst-v2.yaml`](https://github.com/Juwon1405/agentic-dart/blob/main/dart_playbook/senior-analyst-v2.yaml) — the actual file
