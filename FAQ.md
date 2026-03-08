# Frequently Asked Questions

---

## Clinical Questions

**Q: What is late-onset preeclampsia?**
Late-onset preeclampsia is defined as new-onset hypertension (SBP ≥ 140 or DBP ≥ 90 mmHg) at ≥ 34 weeks gestation, per ISSHP 2022 classification.

**Q: Who is this tool designed for?**
Filipino pregnant women admitted to WVSUMC at ≥ 34 weeks gestation. It was built specifically for the obstetric ward environment at WVSUMC.

**Q: Can I use this tool to diagnose preeclampsia?**
No. This is a risk stratification tool, not a diagnostic instrument. A diagnosis of preeclampsia requires clinical examination, confirmed blood pressure readings, and laboratory results interpreted by a qualified clinician.

**Q: What does the percentage output mean?**
It represents the estimated probability of late-onset preeclampsia based on the entered parameters. It is not a definitive prediction — it is a decision-support signal to guide clinical attention.

**Q: What should I do for a High risk result (≥ 45%)?**
Escalate to urgent clinical review and specialist referral. The tool flags this as requiring immediate attention, but clinical judgment must guide actual management.

**Q: Are the scoring weights validated?**
Current weights are literature-derived proxy thresholds. Final β-coefficients from the WVSUMC retrospective cohort study will replace these upon completion of statistical analysis.

**Q: What guidelines does this tool follow?**
ACOG Practice Bulletin No. 222 (2020) and ISSHP Classification 2022.

---

## Technical Questions

**Q: Does the app send any data to a server?**
No. All computation is performed locally in the browser. No patient data leaves the device.

**Q: Does it work without internet?**
Yes, once loaded. The app is a single HTML file with zero external dependencies.

**Q: Why isn't the patient log saving?**
Some browsers restrict localStorage when opening HTML files directly (file:// protocol). Use a local server instead — run `python -m http.server 8080` and open `http://localhost:8080`.

**Q: Does it work on iPhone?**
Yes. The app is fully WKWebView-safe. For best experience, add it to your Home Screen via Safari → Share → Add to Home Screen.

**Q: How do I print the report on iOS?**
Tap the Print Report button → Safari's print dialog will open → Use pinch-to-zoom gesture to save as PDF, or select AirPrint to print directly.

**Q: Can multiple users use the app simultaneously?**
Yes, if deployed on a LAN server (Option 5 in the Deployment page). Each session is independent — patient logs are stored per device.

**Q: What browsers are supported?**
Chrome, Edge, Safari (macOS and iOS), and Firefox. All modern browsers are supported.

**Q: Can I modify the scoring weights?**
The weights are hardcoded in `index.html`. A developer can update the scoring functions once final β-coefficients are available from the study.

---

## Research Questions

**Q: When will the final study coefficients be available?**
Upon completion of statistical analysis of the WVSUMC retrospective cohort (January 2016 – December 2025).

**Q: Can I use this tool at another institution?**
This tool is proprietary and was built specifically for WVSUMC. Contact gdddevelopers.dev@gmail.com for licensing inquiries.

**Q: How do I cite this tool?**
Contact gdddevelopers.dev@gmail.com for the appropriate citation format pending study publication.