# dart-playbook · Senior-analyst sequencing rules in YAML

The agent's playbook. YAML files that encode "what should a senior analyst look at next, given the current state of the case?" — without writing imperative Python.

---

## Why YAML, not Python

The whole point of `architecture-first, not prompt-first` is that *operator-tunable* rules don't live in the model's prompt. They live in YAML the operator can read and edit.

A Python playbook would couple the rules to the agent's release cycle. A YAML playbook is data: an analyst can fork the playbook, tune for their specific case class (web-app breach vs insider threat vs ransomware-recovery-denial), and commit it to their own runbook repo.

---

## Bundled playbooks

### `senior-analyst-v1.yaml` — initial playbook

Compact (128 lines), 4 phases, targets insider-threat and DPRK IT-worker patterns. Retained as a reference shape for new contributors.

### `senior-analyst-v2.yaml` ⭐ — comprehensive senior-analyst methodology

**845 lines, 10 phases, 7 contradiction triggers, 25 grounded references.** Recommended for any new case in 2026.

#### Methodology lineage

| Source | Cited for |
|---|---|
| **Mandiant M-Trends 2026** (500K hrs IR, 2025 data) | dwell time priors, attacker speed (22-sec handoff), recovery denial, vishing rise |
| **Mandiant Targeted Attack Lifecycle** (8-phase model) | phase sequence, posture assumptions |
| **Lockheed Cyber Kill Chain** (7 phases) | P5 kill-chain assembly |
| **MITRE ATT&CK Enterprise v16** | technique IDs across all phases |
| **David Bianco — Pyramid of Pain** (2013, SANS) | TTP-over-IOC priority targeting |
| **David Bianco — Hunting Maturity Model** | hypothesis template, hunt methodology |
| **Diamond Model** (Caltagirone, Pendergast, Betz 2013) | P7 attribution |
| **F3EAD** (US military targeting cycle) | P9 finding emission |
| **SANS PICERL** | preparedness phases |

#### Field practice (named senior analysts)

- **Sean Metcalf** ([adsecurity.org](https://adsecurity.org)) — Kerberoasting, AS-REP roasting, AD attack chain
- **Sarah Edwards** ([mac4n6.com](https://www.mac4n6.com)) — KnowledgeC, macOS timeline methodology
- **Patrick Wardle** — *The Art of Mac Malware* persistence catalog
- **Hal Pomeranz** — Linux auditd workflows, Linux IR talks
- **Eric Zimmerman** ([ericzimmerman.github.io](https://ericzimmerman.github.io/)) — MFT field semantics, AmCache, Prefetch
- **Andrew Case** (Volatility Foundation) — memory forensics
- **Florian Roth** ([signature-base](https://github.com/Neo23x0/signature-base)) — Sigma rule corpus, webshell signatures
- **JPCERT/CC** — *Detecting Lateral Movement through Tracking Event Logs*

#### Case-study grounding (2024–2026)

- **The DFIR Report** — BlackSuit, Akira, Fog, Lynx, BlueSky case-by-case TTPs
- **CISA #StopRansomware AA24-109A** (Akira, Nov 2025)
- **Verizon DBIR 2025 + 2026** — vulnerability-exploitation tripled, third-party 30%

---

## v2 — the 10-phase sequence

Each phase has rationale (WHY this order), MCP calls (HOW), anti-patterns (what naive analysts do wrong), and exit criteria.

| # | Phase | Pyramid layer | Senior-analyst principle |
|---|---|---|---|
| **P0** | Scope and volatility | orientation | *"Order of volatility is not a suggestion; it's a one-way door."* (Zimmerman) |
| **P1** | Initial access vector triage | bottom→middle | M-Trends priors: 32% exploit, 11% vishing, 10% IAB credentials, 5% phishing |
| **P2** | Timeline reconstruction | foundation | *"MFT is god. Everything else is a witness."* (Zimmerman) |
| **P3** | Anomaly surfacing | middle | *"An anomaly is a question, not an answer."* (Bianco) — surface, do not yet explain |
| **P4** | Hypothesis formation | top | Bianco hunting hypothesis = behavior + data source + confirming indicator |
| **P5** | Kill chain assembly | top | At least 3 MITRE tactics with audit_id citations and monotonic timestamps |
| **P6** | Contradiction handling | top | *"Disagreement is data."* — refuse to smooth over, hunt the third explanation |
| **P7** | Attribution and Diamond Model | top | All 4 corners filled, or no attribution claim — Bianco multi-vector requirement |
| **P8** | Recovery denial check | top | M-Trends 2026 #1 ransomware trend — identity / virtualization / backup |
| **P9** | Finding emission | deliverable | F3EAD: dual-audience output (SOC + executive), all findings cite audit_ids |

---

## v2 — 10 case classes

| Case class | Why included |
|---|---|
| `insider_threat_unauthorized_access` | DART's foundational case class |
| `remote_hands_ip_kvm` | Out-of-band physical access path |
| `living_off_the_land_execution` | LotL is now the default, not the exception |
| `ransomware_response_recovery_denial` | M-Trends 2026 #1 trend |
| `identity_centric_intrusion` | Kerberoasting / AS-REP / token theft |
| `vishing_initial_access` | M-Trends 2026 #2 vector (11%) |
| `exploit_initial_access` | M-Trends 2026 #1 vector (32%) |
| `third_party_compromise` | DBIR 2025 — 30% of breaches |
| `cloud_hybrid_lateral_movement` | On-prem ↔ Entra ID pivot |
| `division_of_labour_handoff` | M-Trends 2026 — 22-sec hand-off |

---

## v2 — 7 named contradiction triggers

When two artifacts disagree, dart-corr flags `UNRESOLVED` and the agent must revise. v2 names the patterns:

| Trigger ID | Pattern | MITRE pivot |
|---|---|---|
| `timestomp_predates_alert` | $SI < $FN by >1s, AND mismatch_ts < alert_ts | T1070.006 — persistence pre-existed |
| `vpn_kvm_session_overlap_violation` | VPN logoff < IP-KVM session_end | T1078 — credentials used after legitimate user left |
| `process_in_memory_no_evtx_creation` | Memory PID exists but no 4688 within ±60s | T1055 / T1070.001 — injection or log clear |
| `admin_privilege_no_escalation_path` | 4672 admin token without preceding T1003/T1558/T1068 | T1558.001 — Golden Ticket |
| `ssh_auth_success_no_keys_no_password_log` | SSH accept but no key-add and no password change in 7d | T1098.004 — authorized_keys modify |
| `launchd_user_writable_runatload` | RunAtLoad=true in user-writable LaunchAgent path | T1543.004 |
| `ransomware_without_recovery_denial_evidence` | Encryption seen but no shadow-copy delete or backup access | T1490 — pre-encryption recovery targeting hunt |

---

## Anatomy of a v2 phase definition

```yaml
- phase: P2_timeline_reconstruction
  pyramid_layer: foundation
  rationale: |
    A timeline is the analyst's map. No hypothesis before the map
    is dense enough to test. Senior analysts (Rob Lee SANS FOR508,
    Hal Pomeranz) build timelines from $MFT + Prefetch + AmCache +
    EVTX *before* committing to a kill-chain narrative.
  mcp_calls:
    - extract_mft_timeline
    - get_amcache
    - parse_prefetch
    - parse_shimcache
    - list_scheduled_tasks
    - parse_unified_log
    - parse_systemd_journal
    - parse_auditd_log
    - parse_bash_history
  senior_analyst_heuristic: |
    Build the timeline backwards from the alert in 60-second windows.
    Then 5-min. Then 1-hour. Don't expand to days until the immediate
    vicinity is exhausted (Sarah Edwards pattern).
  anti_patterns:
    - "Building a 30-day timeline first — drowns in noise"
    - "Trusting timestamps without $SI vs $FN comparison (timestomp blind spot)"
  exit_criteria:
    - mft_timeline_complete: true
    - timestomp_check_done: true
    - prefetch_parent_chain_documented: true
```

---

## Writing your own playbook

1. Copy `senior-analyst-v2.yaml` to `<your-name>-v1.yaml`
2. Edit `target_case_classes`, `next_call_decisions`, `contradiction_triggers`
3. Add environment-specific anti-patterns
4. Run with `--playbook <your-name>-v1.yaml`

A playbook cannot loosen architectural guarantees. It can only choose *what* to call from the surface, never *expand* the surface. The 4-layer harness applies to every playbook.

---

## Files

```
dart_playbook/
├── README.md              # this overview
├── senior-analyst-v1.yaml # initial playbook (128 lines, 4 phases)
└── senior-analyst-v2.yaml # comprehensive (845 lines, 10 phases) ⭐
```

---

## See also

- [dart-agent](dart-agent) — how the playbook gets executed
- [Architecture deep dive](Architecture-deep-dive)
- [Glossary](Glossary) — DFIR terms used in the playbook
- [`dart_playbook/senior-analyst-v2.yaml`](https://github.com/Juwon1405/agentic-dart/blob/main/dart_playbook/senior-analyst-v2.yaml) — the actual file
