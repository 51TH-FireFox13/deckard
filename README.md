# Deckard

![Status](https://img.shields.io/badge/status-production-green) ![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20Android-lightgrey) ![Security](https://img.shields.io/badge/domain-network%20security-red)

**Deckard** is an on-site network security audit tool designed for field engineers. It combines automated scanning, AI-assisted analysis, and structured reporting compliant with ANSSI and CIS frameworks.

## Overview

Deckard is built for security professionals who work directly on client premises. Rather than relying on remote tooling, it runs locally — on a Windows laptop or an Android mobile device — and performs comprehensive network audits in five structured phases. Results are consolidated into actionable reports with AI-generated root-cause analysis.

The tool is designed to handle hostile or airgapped environments: it needs no cloud connectivity during the audit itself.

## Audit Phases

| Phase | Description |
|---|---|
| **1 — Discovery** | Network scan, host enumeration, OS fingerprinting |
| **2 — Analysis** | Vulnerability identification, open port audit, service versioning |
| **3 — Reporting** | Structured findings with severity scoring (CVSS) |
| **4 — Forensic** | Evidence collection, timeline reconstruction, IoC identification |
| **5 — Export** | Compliance-ready output: ANSSI, CIS, PDF field report |

## Key Features

- **Field-first design** — runs fully offline; syncs findings when connectivity is available
- **Dual interface** — Windows desktop agent and Android mobile app (tested on Pixel 8 Pro)
- **AI-assisted analysis** — integrates with [Léon](https://github.com/51TH-FireFox13/leon) for automated finding classification and remediation suggestions
- **Telegram notifications** — real-time alerts during active audits
- **Compliance exports** — ANSSI-aligned and CIS-aligned report templates; PDF generation for field delivery
- **Evidence chain** — cryptographic integrity for collected forensic artefacts

## Architecture (High Level)

```
Android app ──┐
Windows agent ─┤──► Deckard core (local)
               │         ├──► Scan engine (network, services)
               │         ├──► Finding store (SQLite, local)
               │         └──► Report generator (ANSSI / CIS / PDF)
               └──► Léon API (AI analysis, when connected)
```

## Status

Deckard is **in production** and used for real security engagements. It is not open-source; this repository documents its architecture and capabilities.

---
Built by [HexaRelay](https://hexarelay.fr) — Intelligent systems engineering, France.
