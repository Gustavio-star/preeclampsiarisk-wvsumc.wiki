# Scoring System

PreeclampsiaRisk uses a 12-parameter additive scoring engine transformed into a probability via sigmoid logit.

---

## Sigmoid Transform Formula
```
pct = clamp(1, 99, round( 100 / (1 + e^(-0.168 × (score - 20))) ))
```

| Variable | Value |
|----------|-------|
| Midpoint | 20 |
| Steepness (k) | 0.168 |
| Output range | 1–99% |

---

## Score → Probability Table

| Raw Score | Probability |
|-----------|-------------|
| 0 | ~3% |
| 5 | ~5% |
| 10 | ~9% |
| 15 | ~16% |
| 20 | ~50% |
| 25 | ~74% |
| 30 | ~88% |
| 35 | ~94% |
| 40 | ~97% |

---

## Parameter Scoring Tables

### Maternal Age
| Range | Points |
|-------|--------|
| 20–35 years | 0 |
| < 20 or 36–40 years | 1 |
| > 40 years | 3 |

### Pre-pregnancy BMI
| Range | Points |
|-------|--------|
| 18.5–24.9 | 0 |
| 25–29.9 | 1 |
| 30–34.9 | 2 |
| ≥ 35 | 4 |
| < 18.5 | 1 |

### Mean Arterial Pressure
| Range | Points |
|-------|--------|
| < 90 mmHg | 0 |
| 90–94 mmHg | 2 |
| 95–104 mmHg | 4 |
| ≥ 105 mmHg | 8 |

### Serum Creatinine
| Range | Points |
|-------|--------|
| 0.5–0.9 mg/dL | 0 |
| 0.9–1.09 mg/dL | 2 |
| ≥ 1.1 mg/dL | 5 |

### Platelet Count
| Range | Points |
|-------|--------|
| 150–400 ×10³/µL | 0 |
| 100–149 ×10³/µL | 3 |
| < 100 ×10³/µL | 7 |

### AST / ALT (Liver Enzymes)
| Range | Points |
|-------|--------|
| < 40 U/L | 0 |
| 40–69 U/L | 2 |
| ≥ 70 U/L | 5 |

### UPCR
| Range | Points |
|-------|--------|
| < 0.15 | 0 |
| 0.15–0.29 | 3 |
| ≥ 0.30 | 7 |

### Uric Acid
| Range | Points |
|-------|--------|
| < 5.5 mg/dL | 0 |
| 5.5–5.9 mg/dL | 2 |
| ≥ 6.0 mg/dL | 4 |

### Gestational Age
| Range | Points |
|-------|--------|
| ≥ 37 weeks | 0 |
| 34–36 weeks | 2 |
| < 34 weeks | 5 |

### Parity
| Status | Points |
|--------|--------|
| Multiparous | 0 |
| Nulliparous | 2 |

### Clinical History (each)
| Factor | Points |
|--------|--------|
| Prior PE | 4 |
| Chronic HTN | 3 |
| Pre-gestational DM | 2 |
| APS | 3 |

### Multiple Pregnancy
| Status | Points |
|--------|--------|
| Singleton | 0 |
| Twins / Higher | 3 |

---

> ⚠️ These weights are literature-derived proxy thresholds. Final β-coefficients from the WVSUMC retrospective cohort will replace these upon study completion.