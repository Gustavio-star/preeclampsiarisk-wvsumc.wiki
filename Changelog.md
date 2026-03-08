# Changelog

All notable changes to PreeclampsiaRisk are documented here.

---

## Version History

| Version | Date | Summary |
|---------|------|---------|
| v1.3.0 | 2026-03 | GitHub repository professional setup · Wiki · CI/CD workflows |
| v1.2.0 | 2026-02 | Print report system · A4 layout · Document ID generation |
| v1.1.0 | 2026-01 | Patient log · localStorage · in-memory fallback |
| v1.0.0 | 2025-12 | Initial release · Scoring engine · Risk gauge · iOS compatibility |

---

## v1.3.0 — March 2026

### Added
- Professional GitHub repository structure
- `.github/workflows/` — 4 CI/CD workflows (validate, docs-lint, release, security-audit)
- `.github/ISSUE_TEMPLATE/` — bug report and feature request templates
- `docs/` — scoring methodology, clinical parameters, deployment guide, FAQ, research background
- GitHub Wiki — 10 pages of full documentation
- GitHub Projects board — 4 columns, 15 cards

### Changed
- Repository description and topics updated
- README clone URL corrected to actual repository path

---

## v1.2.0 — February 2026

### Added
- Full A4 print report system
- 10-section clinical report: header, meta strip, risk banner, parameter grid, history checklist, reference table, flags panel, scoring summary, disclaimer, document footer
- Auto-generated document ID (format: `WVSUMC-PE-YYYYMMDD-HHMM`)
- iOS Share → Print workaround documented

### Fixed
- Print layout on Firefox
- Color rendering for risk banner in PDF export

---

## v1.1.0 — January 2026

### Added
- Patient session log with save / load / delete
- localStorage persistence with in-memory fallback
- Log panel UI with patient record cards

### Fixed
- localStorage restriction on file:// protocol — fallback to in-memory array

---

## v1.0.0 — December 2025

### Added
- 12-parameter composite scoring engine
- Sigmoid logit transform (midpoint=20, k=0.168)
- Animated SVG arc risk gauge (live update, no submit)
- iOS 26-style liquid glass toggle components
- WKWebView-safe modal system
- Canvas API iris wipe reveal animation
- Apple-style splash loader
- Responsive layout (desktop / tablet / mobile)
- Clinical flag system with severity classification
- Zero-dependency single-file architecture

---

> For the full detailed changelog, see [CHANGELOG.md](https://github.com/Gustavio-star/preeclampsiarisk-wvsumc/blob/main/CHANGELOG.md) in the repository root.