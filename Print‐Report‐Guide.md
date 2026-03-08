# Print Report Guide

The print system generates a structured A4 clinical risk report directly from the browser — no external software required.

---

## How to Print

1. Fill in all parameters in the calculator
2. Click the **Print Report** button
3. Your browser's print dialog will open
4. Select **Save as PDF** or choose a printer
5. Click **Print / Save**

> **iOS Safari users:** Tap the Share icon → **Print** → Use pinch-to-zoom to save as PDF via AirPrint

---

## Report Sections

### 1. Institution Header
- WVSUMC · Department of Obstetrics & Gynecology
- College of Medicine · MG4 Research Prototype · 2026

### 2. Meta Strip
- Patient ID (entered by clinician)
- Date and time of assessment
- Requesting clinician name

### 3. Risk Banner
- Large percentage display (e.g. **67%**)
- Risk level label: LOW / MODERATE / HIGH
- Color-coded background matching risk level
- Stratification scale with pip indicator

### 4. 12-Parameter Grid
- All entered values displayed in a structured grid
- Each parameter shows: value · unit · reference range · status pill
- Status pills: 🟢 Normal · 🟡 Borderline · 🔴 Concerning

### 5. Clinical History Checklist
- 7 binary risk factors listed
- Visual indicator for each: ✅ Present · ⬜ Absent

### 6. Pregnancy-Adjusted Reference Table
- Full reference ranges for all parameters
- Printed alongside patient values for easy comparison

### 7. Clinical Flags Panel
- Auto-generated interpretation flags
- Severity icons for each flagged parameter
- Only parameters outside normal range are flagged

### 8. Scoring Summary
- Raw composite score displayed
- Sigmoid transform output shown
- Parameter weight breakdown

### 9. Formal Disclaimer
- Prototype limitations statement
- ACOG 2020 / ISSHP 2022 compliance notice
- "Not for sole clinical use" warning

### 10. Document Footer
- Auto-generated document ID
- Format: `WVSUMC-PE-YYYYMMDD-HHMM`
- Page number

---

## Print Tips

- Use **A4 paper size** for best layout
- Set margins to **default** or **minimum**
- Enable **background graphics** in print settings for color risk banner
- **Chrome** produces the most consistent PDF output
- For **iOS**, the Share → Print method preserves all colors and layout

---

> The report is generated entirely client-side. No data is transmitted. The document ID is for local record-keeping only.