# About the Calculator

**PreeclampsiaRisk** is a single-file, zero-dependency web application built as the digital companion to a retrospective cohort study at West Visayas State University Medical Center (WVSUMC).

---

## What It Does

- Accepts 12 clinical and laboratory parameters as input
- Computes a composite weighted risk score in real time
- Transforms the score into a probability percentage via sigmoid logit
- Classifies risk as Low / Moderate / High with color-coded output
- Generates a printable A4 clinical report
- Saves patient records to a local session log

---

## What It Does NOT Do

- It is **not** a diagnostic tool
- It does **not** replace physician judgment
- It does **not** transmit any data — all computation is local
- It does **not** require internet access after loading
- Current weights are **literature-derived proxies**, not final study coefficients

---

## Technical Summary

| Property | Detail |
|----------|--------|
| **Architecture** | Single-file HTML/CSS/JS |
| **Dependencies** | Zero — no framework, no CDN |
| **Storage** | localStorage (in-memory fallback) |
| **Compatibility** | Chrome, Safari, Firefox, iOS WKWebView |
| **Print** | @media print · A4 layout |
| **Scoring** | 12-parameter additive → sigmoid transform |
| **Risk levels** | Low < 20% · Moderate 20–44% · High ≥ 45% |

---

## Risk Level Colors

| Level | Threshold | Color |
|-------|-----------|-------|
| 🟢 Low | < 20% | #30d158 |
| 🟡 Moderate | 20–44% | #ff9f0a |
| 🔴 High | ≥ 45% | #ff453a |

---

> **Disclaimer:** This application is a clinical decision-support prototype. Adherence to ACOG 2020 and ISSHP 2022 guidelines is recommended for all clinical decisions.