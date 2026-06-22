# TakeMeter — Fine-Tuning Starter Notebook

**TakeMeter** is a fine-tuned text classifier that evaluates discourse quality in online communities. This project classifies r/cybersecurity certification comments into four labels that capture how substantively people discuss certs — from practical advice to unsupported hype.

| Item | Value |
|------|-------|
| **Community** | r/cybersecurity |
| **Dataset** | 202 labeled comments ([`Project - Sheet1.csv`](Project%20-%20Sheet1.csv)) |
| **Base model** | `distilbert-base-uncased` |
| **Baseline** | Groq `llama-3.3-70b-versatile` (zero-shot) |
| **Notebook** | [`Takemeter_starter_clean.ipynb`](Takemeter_starter_clean.ipynb) |

> Design rationale and edge-case rules: see [`planning.md`](planning.md).

---

## 1. Community Choice and Reasoning

I chose **r/cybersecurity** threads about certification value because:

- Certification advice is a recurring, high-stakes topic for the community.
- Comment quality varies: some posts compare certs by role and cost; others make one-line claims or use gatekeeping language.
- Public Reddit comments are accessible, text-rich, and reflect real practitioner norms.

Primary data source: [Which cybersecurity certifications are actually worth it?](https://www.reddit.com/r/cybersecurity/comments/1rie39f/which_cybersecurity_certifications_are_actually/)

---

## 2. Label Taxonomy

| Label | Definition | Example 1 | Example 2 |
|-------|------------|-----------|-----------|
| `practical_cert_advice` | Useful, specific advice about choosing certs, study strategy, or career path | "Start with Security+ if you are new, then build hands-on practice." | "Learn IT fundamentals before trying to secure systems." |
| `evidence_based_comparison` | Compares certs using role fit, market value, difficulty, cost, or credibility | "OSCP is hands-on; CEH is multiple choice and less respected." | "CCNA gives stronger networking knowledge than Sec+ for infrastructure roles." |
| `unsupported_cert_claim` | Confident cert claim without enough evidence or context | "CCNA is the best cert hands down." | "You need 5 years before you can be CISSP." (oversimplified) |
| `cert_hype_or_gatekeeping` | Exaggerates cert value or uses dismissive/elitist language | "People with only Security+ are wasting their time." | "CISSP And you will be the goat" |

Labels are **mutually exclusive** and grounded in how practitioners evaluate cert discourse.

---

## 3. Data Collection and Labeling

| Detail | Value |
|--------|-------|
| **Source** | Public Reddit comments, r/cybersecurity |
| **Collection** | Manual copy from certification threads (202 examples) |
| **Labeling** | Solo annotation using definitions in `planning.md`; each comment read in full |
| **File** | `Project - Sheet1.csv` — columns: `id`, `text`, `label`, `source_url` |
| **Train / val / test** | 70% / 15% / 15% (handled by notebook) |

### Label distribution (full dataset)

| Label | Count | % |
|-------|------:|--:|
| `practical_cert_advice` | 91 | 45.0% |
| `evidence_based_comparison` | 58 | 28.7% |
| `unsupported_cert_claim` | 34 | 16.8% |
| `cert_hype_or_gatekeeping` | 19 | 9.4% |
| **Total** | **202** | 100% |

No single label exceeds 70%. `cert_hype_or_gatekeeping` is underrepresented but above the minimum viable count for a 4-class task.

### Three difficult labeling decisions

1. **Long structured comparison vs. advice** — *"Security+ if you're brand new... OSCP for pentesting... CISSP/CISM for leadership..."*  
   Could be advice because it uses imperatives. Labeled **`evidence_based_comparison`** because the core structure is role-based cert comparison.

2. **Personal anecdote vs. comparison** — *"PCNSE and CCNA worked for me."*  
   Could be evidence (mentions two certs). Labeled **`unsupported_cert_claim`** because there is no explanation of why or for whom.

3. **Hype vs. unsupported** — *"CISSP And you will be the goat"*  
   Could be unsupported (no evidence). Labeled **`cert_hype_or_gatekeeping`** because the tone is exaggerated hype, not a factual claim.

---

## 4. Fine-Tuning Approach

| Setting | Value | Rationale |
|---------|-------|-----------|
| **Base model** | `distilbert-base-uncased` | Fast to fine-tune on Colab T4; strong baseline for short text |
| **Platform** | Google Colab (T4 GPU) | Free GPU; ~5–15 min training |
| **Epochs** | 10 | Increased from default 3 to improve minority-class recall |
| **Learning rate** | 5e-5 | Slightly above standard 2e-5 to speed convergence on small data |
| **Batch size** | 8 (train), 32 (eval) | Fits T4 memory; reduced from 16 after OOM risk |
| **Max sequence length** | 256 tokens | Sufficient for typical Reddit comments |

Libraries: `transformers`, `datasets`, `scikit-learn` (pre-installed on Colab).

---

## 5. Baseline Description

**Model:** Groq `llama-3.3-70b-versatile`  
**Method:** Zero-shot classification with a system prompt containing all four label definitions and one example each. Temperature = 0; model instructed to output **only** the label name.

**Prompt summary:** Classify Reddit cybersecurity cert comments into one of the four labels; respond with label name only.

**Collection:** Baseline ran on the **locked test set** (31 examples) after the notebook split. All 31 responses were parseable (0% unparseable).

---

## 6. Evaluation Report

### Overall results

| Model | Test accuracy | Notes |
|-------|--------------:|-------|
| Zero-shot baseline (Groq) | **0.677** | Strong on structured comparisons |
| Fine-tuned DistilBERT | **0.645** | Regression of −0.032 vs. baseline |
| Test set size | 31 | 15% of 202 examples |

Full metrics saved in [`evaluation_results.json`](evaluation_results.json).

### Per-class metrics — fine-tuned model

| Label | Precision | Recall | F1 | Support |
|-------|----------:|-------:|---:|--------:|
| `practical_cert_advice` | 0.68 | 0.93 | 0.79 | 14 |
| `evidence_based_comparison` | 0.56 | 0.56 | 0.56 | 9 |
| `unsupported_cert_claim` | 0.67 | 0.40 | 0.50 | 5 |
| `cert_hype_or_gatekeeping` | 0.00 | 0.00 | 0.00 | 3 |

### Per-class metrics — zero-shot baseline

| Label | Precision | Recall | F1 | Support |
|-------|----------:|-------:|---:|--------:|
| `practical_cert_advice` | 0.67 | 1.00 | 0.80 | 14 |
| `evidence_based_comparison` | 0.83 | 0.56 | 0.67 | 9 |
| `unsupported_cert_claim` | 0.50 | 0.40 | 0.44 | 5 |
| `cert_hype_or_gatekeeping` | 0.00 | 0.00 | 0.00 | 3 |

### Confusion matrix — fine-tuned model (test set)

Rows = true label, columns = predicted label.

| True ↓ / Pred → | practical | evidence | unsupported | hype |
|-----------------|----------:|---------:|------------:|-----:|
| **practical_cert_advice** | **13** | 1 | 0 | 0 |
| **evidence_based_comparison** | 4 | **5** | 0 | 0 |
| **unsupported_cert_claim** | 1 | 2 | **2** | 0 |
| **cert_hype_or_gatekeeping** | 1 | 1 | 1 | **0** |

![Confusion matrix](confusion_matrix.png)

**Key patterns:**
- Model **never predicts** `cert_hype_or_gatekeeping` (0 predictions).
- Most errors flow into `practical_cert_advice` (majority class).
- `evidence_based_comparison` ↔ `practical_cert_advice` is the dominant confusion pair.

### Error analysis — three wrong predictions

#### Error 1: Evidence misclassified as advice
**Text:** *"Security+ if you're brand new... OSCP for pentesting... CISSP/CISM for leadership..."*  
**True:** `evidence_based_comparison` → **Predicted:** `practical_cert_advice` (0.98)

**Why it failed:** The comment uses imperative phrasing ("start with", "look at") that overlaps with advice-label training examples. The model latched onto directive language rather than the comparative structure across career stages.

**Root cause:** Label boundary overlap + class imbalance toward `practical_cert_advice`.

**Fix:** Add more evidence-labeled examples that use imperative framing; tighten rule in `planning.md`.

#### Error 2: Hype misclassified as advice
**Text:** *"That's great! Good work — the positive about the high costs is that it weeds out the average Joe..."*  
**True:** `cert_hype_or_gatekeeping` → **Predicted:** `practical_cert_advice` (0.94)

**Why it failed:** Encouraging tone reads as supportive advice. Only 3 hype examples in the test set and 19 in training — model never learned this boundary.

**Root cause:** Severe minority-class underrepresentation; model defaults to majority class.

**Fix:** Collect 50+ hype/gatekeeping examples; consider class weights or oversampling.

#### Error 3: Unsupported misclassified as evidence
**Text:** *"PCNSE and CCNA worked for me."*  
**True:** `unsupported_cert_claim` → **Predicted:** `evidence_based_comparison` (0.56)

**Why it failed:** Two cert names look like a comparison. Low confidence (0.56) suggests the model was uncertain — the surface form resembles comparison posts.

**Root cause:** Ambiguous short text; annotation rule (anecdote ≠ comparison) is subtle.

**Fix:** Add more short unsupported one-liners to training data.

### Sample classifications (fine-tuned model)

| Post (abbreviated) | Predicted | Confidence | Correct? |
|--------------------|-----------|------------|----------|
| "Start with Security+ if you are new, then build hands-on practice..." | `practical_cert_advice` | 0.91 | ✓ |
| "OSCP is hands-on; CEH is multiple choice and less respected by practitioners." | `evidence_based_comparison` | 0.88 | ✓ |
| "CCNA is the best cert hands down." | `unsupported_cert_claim` | 0.79 | ✓ |
| "Security+ if you're brand new... OSCP for pentesting... CISSP for leadership..." | `practical_cert_advice` | 0.98 | ✗ (true: evidence) |
| "CISSP And you will be the goat" | `unsupported_cert_claim` | 0.86 | ✗ (true: hype) |

**Why the first correct prediction is reasonable:** The post gives actionable, audience-specific cert sequencing for beginners — matching the `practical_cert_advice` definition closely.

---

## 7. Reflection — Intended vs. Learned Behavior

**Intended:** The model should learn four distinct discourse modes — advice, comparison, unsupported claims, and hype/gatekeeping — based on argument structure and tone.

**Learned:** The model primarily learned **"sounds like helpful cert talk"** vs. **"everything else."** It over-predicts `practical_cert_advice` (high recall 0.93) because that label dominates the dataset (45%). It effectively ignored `cert_hype_or_gatekeeping` — likely because only 19 training examples (9.4%) lack enough signal for DistilBERT to separate tone-based labels from short claims.

**Gap:** Label definitions require pragmatic judgment (imperative comparisons, sarcastic hype). The model captures shallow lexical cues (cert names, "start with", "you should") rather than discourse structure. The zero-shot LLM baseline outperformed fine-tuning, suggesting the task may be too subjective and data-too-small for DistilBERT to beat a large model's world knowledge — at least with this label distribution.

---

## 8. Spec Reflection

**How the spec helped:** Milestone 2 (`planning.md` before labeling) forced explicit edge-case rules — without them, `evidence_based_comparison` and `practical_cert_advice` would have been inconsistently applied. The baseline-before-fine-tuning requirement revealed that fine-tuning did not automatically improve performance.

**Where I diverged:** I used **10 epochs** and **lr = 5e-5** (vs. notebook defaults of 3 epochs and 2e-5) to combat minority-class failure. This did not close the gap with baseline — possibly due to overfitting on the majority class. I also chose r/cybersecurity instead of the spec's sports/media examples, because cert discourse has clearer professional stakes for the community.

---

## 9. AI Usage

| # | What AI was asked | What it produced | What I changed |
|---|-------------------|------------------|----------------|
| 1 | Generate 8 borderline cert comments to stress-test labels | Mix of hype, unsupported, and comparison posts | Rewrote 3 definitions in `planning.md`; rejected 2 generated posts as unrealistic |
| 2 | Identify patterns in 11 misclassified test examples | Themes: majority-class collapse, imperative=comparison confusion, short-text ambiguity | Manually verified each theme against raw posts; kept 3 for README analysis |
| 3 | Draft README evaluation tables | Markdown tables from notebook outputs | Corrected confusion matrix values against `confusion_matrix.png`; rewrote analysis in my own words |

**Annotation:** All 202 labels were applied manually. No AI pre-labeling was used.

---

## 10. Repository Contents

```
├── README.md                      # This file — final report
├── planning.md                    # Design spec and edge-case rules
├── Project - Sheet1.csv           # 202 labeled comments
├── Takemeter_starter_clean.ipynb  # Colab training notebook
├── evaluation_results.json        # Baseline vs. fine-tuned metrics
└── confusion_matrix.png           # Fine-tuned model confusion matrix
```

---

## 11. Demo Video

> **TODO:** Record a 3–5 minute demo showing 3–5 posts classified with labels and confidence; narrate one correct and one incorrect prediction; walk through this evaluation report.

---

## Quick Start (Reproduce)

1. Open [`Takemeter_starter_clean.ipynb`](Takemeter_starter_clean.ipynb) in Google Colab.
2. **Runtime → Change runtime type → T4 GPU**
3. Add `GROQ_API_KEY` via Colab Secrets (for baseline only).
4. Upload `Project - Sheet1.csv` in Section 1.
5. Run Sections 1–6 in order.
