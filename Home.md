<p align="center">
  <img src="https://raw.githubusercontent.com/Juwon1405/agentic-dart/main/agentic-dart-hero.png" alt="Agentic-DART" width="100%">
</p>

# Welcome to the Agentic-DART Wiki

> *An autonomous DFIR agent that thinks like a senior analyst.*
> *Architecture-first, not prompt-first.*

This wiki is the long-form companion to the [project README](https://github.com/Juwon1405/agentic-dart). The README is for landing — get a feel for the project in 30 seconds. The wiki is for engineers who want to understand the **why**, the **how**, and the parts that don't fit on a single page.

<p align="center">
  <a href="https://www.youtube.com/watch?v=20zY7QoTAyU">
    <img src="https://img.youtube.com/vi/20zY7QoTAyU/maxresdefault.jpg" alt="Agentic-DART demo — click to watch on YouTube" width="70%">
  </a>
  <br>
  ▶ <strong><a href="https://www.youtube.com/watch?v=20zY7QoTAyU">Watch the 4-minute narrated demo</a></strong>
</p>

---

## 📖 Table of contents

### Concepts
- **[The Memex bet](The-Memex-Bet)** ⭐ &mdash; *the bet underneath this whole project — why DFIR reasoning belongs in architecture, not in prompts*
- **[About the name](About-the-name)** &mdash; what DART means and the four-phase scope expansion
- **[Architecture-first vs prompt-first](Architecture-first-vs-prompt-first)** &mdash; the central design claim
- **[Threat model](Threat-model)** &mdash; what Agentic-DART defends against, and what it does NOT

### Core components
- **[dart-mcp — the typed surface](dart-mcp)** &mdash; the typed forensic function surface, schema, bypass tests
- **[SIFT adapter layer](SIFT-adapter-layer)** ⭐ NEW &mdash; *25 typed wrappers around Volatility 3, MFTECmd, EvtxECmd, PECmd, RECmd, AmcacheParser, YARA, Plaso — Custom MCP Server pattern alignment for FIND EVIL!*
- **[dart-agent — the senior-analyst loop](dart-agent)** &mdash; iteration / hypothesis / confidence
- **[dart-corr — cross-artifact correlation](dart-corr)** &mdash; DuckDB joins and `UNRESOLVED` flagging
- **[dart-audit — SHA-256 chained log](dart-audit)** &mdash; tamper-evident audit trail
- **[dart-playbook — sequencing rules](dart-playbook)** &mdash; YAML-driven analyst heuristics

### Operations
- **[Running on the SANS SIFT Workstation](Running-on-SIFT)** &mdash; install, mount, run
- **[Running on macOS](Running-on-macOS)** &mdash; lightweight dev mode
- **[Live mode (real Claude API + MCP stdio)](Live-mode)** &mdash; from Claude Code
- **[Reproducible accuracy measurement](Accuracy)** &mdash; re-run every dataset

### Case studies
The repository ships **11 cases / 99 ground-truth findings** across two layers
(8 Layer-1 synthetic cases, 3 Layer-2 external case-study slots). See the
[`examples/case-studies/`](https://github.com/Juwon1405/agentic-dart/tree/main/examples/case-studies)
directory for the full library; recommended judge walkthroughs:

- **[PtH with timestomp pre-existence](Case-PtH-Timestomp)** &mdash; headline self-correction walkthrough
- **[IP-KVM remote-hands insider](Case-IP-KVM)** &mdash; the bundled detection example
- **[supply-chain → ADCS ESC8 → DCSync → Golden Ticket](https://github.com/Juwon1405/agentic-dart/blob/main/examples/case-studies/self-evaluation/case-08/README.md)** ⭐ NEW (v0.7.0) &mdash; 12 findings reproduced deterministically by 7 MCP functions on bundled evidence; byte-stable expected output locked in the case README
- **[How to write a new case study](Writing-case-studies)**

### Roadmap
- **[Phase 1 — Agentic DFIR](Phase-1)** ⭐ &mdash; **current focus, ~95% complete.** SANS FIND EVIL! 2026 submission — architecturally complete, empirically validated. Closes 2026-06-15.
- **[Phase 2 — Detection engineering](Roadmap#phase-2--agentic-detection-engineering-q3-2026)** &mdash; ~Q3 2026. Sigma synthesis, coverage-gap reasoning, auto-execute YAML playbooks
- **[Phase 3 — Agentic SOC](Roadmap#phase-3--agentic-soc-q1-2027)** &mdash; ~Q1 2027. Supervised triage, enrichment, response orchestration with human-in-the-loop
- **[Phase 4 — Broader agentic security](Roadmap#phase-4--broader-agentic-security-2027-and-beyond)** &mdash; 2027+. Vuln management, compliance, adversary emulation

### Reference
- **[Glossary](Glossary)** &mdash; DFIR + ATT&CK + project-specific terminology
- **[FAQ](FAQ)** &mdash; common questions from judges, contributors, and skeptics
- **[Comparison with adjacent tools](Comparison)** &mdash; Velociraptor, KAPE, Plaso, Hayabusa

---

## ⚡ Quick links

| What you need | Where to look |
|---|---|
| Try it in 30 seconds | [README → Quick start](https://github.com/Juwon1405/agentic-dart#quick-start--prove-it-works-in-30-seconds) |
| Architecture diagram | [`docs/dart-architecture.png`](https://github.com/Juwon1405/agentic-dart/blob/main/docs/dart-architecture.png) |
| Sample run screenshots | [`docs/screenshots/`](https://github.com/Juwon1405/agentic-dart/tree/main/docs/screenshots) |
| Hackathon submission | [SANS FIND EVIL! 2026 — Devpost](https://findevil.devpost.com/) |
| Full case-study walkthrough | [`docs/case-pth-timestomp.md`](https://github.com/Juwon1405/agentic-dart/blob/main/docs/case-pth-timestomp.md) |
| Source code | [github.com/Juwon1405/agentic-dart](https://github.com/Juwon1405/agentic-dart) |

---

## 🎯 Why this wiki exists

The README has to be readable in two minutes. That means it can't go deep on:
- the **threat model** (what attacks are in scope, what aren't)
- the **decision log** (why the MCP surface is the fixed shape it is, and how it expands additively without weakening the boundary)
- the **comparison** with other DFIR tools
- the **per-component design notes** that engineers actually need to extend the project

This wiki is where that long-form writing lives.

---

<sub>*Wiki maintained alongside the main repo. Same MIT license.*</sub>
