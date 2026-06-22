# TakeMeter — Planning Document

**Project:** TakeMeter — Fine-Tuning Starter Notebook  
**Community:** r/cybersecurity (certification advice threads)  
**Author:** Anush Prabhu

This document records design decisions made **before and during** annotation. It is the working spec behind the final README.

---

## 1. Community Choice

**Community:** [r/cybersecurity](https://www.reddit.com/r/cybersecurity/) — specifically threads where users ask which cybersecurity certifications are worth pursuing.

**Why this community:**
- Active, text-heavy subreddit with recurring certification debates.
- Discourse quality varies widely: some comments give structured, role-specific guidance; others make bold claims with little support; others use gatekeeping or hype language.
- The distinctions matter to practitioners deciding how to spend time and money on certs.

**Why discourse is varied enough:** A single thread can contain career-path advice, cert-by-cert comparisons, unsupported one-liners, and dismissive hot takes — all in the same conversation.

---

## 2. Label Taxonomy (4 Labels)

Each post receives **exactly one** label.

### `practical_cert_advice`
Useful, specific advice about choosing certifications, study strategy, exam preparation, or cybersecurity career path.

**Clear examples:**
1. *"Start with Security+ if you are new, then build networking skills and get hands-on practice before moving to advanced certs."*
2. *"If you do not have practical IT skills, learn IT fundamentals before trying to secure systems."*

**Uncertain case:** *"What should the focus be for someone who has been a .NET programmer for 10+ years and looking to get into devsecops?"* — reads like a question, but functions as a request for practical cert/path advice → labeled `practical_cert_advice`.

### `evidence_based_comparison`
Compares certifications using role fit, job market value, difficulty, cost, hands-on skill, credibility, or career stage.

**Clear examples:**
1. *"CCNA gives stronger networking knowledge than Network+, but Network+ may be easier and broader for beginners."*
2. *"OSCP is the real deal for pentesting. CEH is expensive multiple choice and practitioners quietly judge you for having it without anything else."*

**Uncertain case:** *"Honestly, sign up for hack the box academy. Their material is really good..."* — product recommendation with reasoning about hands-on value → `evidence_based_comparison` (structured comparison of learning paths, not just hype).

### `unsupported_cert_claim`
A confident certification claim without enough evidence, explanation, or context.

**Clear examples:**
1. *"CCNA is the best cert hands down."*
2. *"You need 5 years of work experience before you can be CISSP"* (oversimplified, no nuance about substitutions).

**Uncertain case:** *"PCNSE and CCNA worked for me."* — personal anecdote without explaining why → `unsupported_cert_claim` (not a comparison, not actionable advice for others).

### `cert_hype_or_gatekeeping`
Exaggerates certification value, dismisses certs or people harshly, or uses elitist/gatekeeping language.

**Clear examples:**
1. *"Cybersecurity is not entry level, and people with only Security+ are wasting their time."*
2. *"CISSP And you will be the goat"* (hype without substance).

**Uncertain case:** *"That's great! Good work — the positive about the high costs is that it weeds out the average Joe..."* — celebratory framing that implies expensive certs filter out "average" people → `cert_hype_or_gatekeeping`.

---

## 3. Hard Edge Cases and Decision Rules

### Edge case A: Stat-backed opinion vs. hot take
**Post:** *"As terrible as CISSP is, I think that's the certification that gets you the most money. GIAC certifications do help, 100%."*

**Tension:** Contains opinionated framing ("terrible") but also comparative salary/market claims.

**Rule:** If the comment compares certs on role fit, cost, or market value with at least one concrete dimension, label `evidence_based_comparison`. Reserve `cert_hype_or_gatekeeping` for dismissive or elitist tone without substantive comparison.

**Decision:** `evidence_based_comparison`

### Edge case B: Short personal claim vs. evidence
**Post:** *"PCNSE and CCNA worked for me."*

**Rule:** Personal outcome statements without explaining mechanism, tradeoffs, or audience fit → `unsupported_cert_claim`.

**Decision:** `unsupported_cert_claim`

### Edge case C: Career question vs. comparison
**Post:** *"What should the focus be for someone who has been a .NET programmer for 10+ years and looking to get into devsecops?"*

**Rule:** Questions seeking cert/career guidance → `practical_cert_advice` (the intent is advice-seeking, which is the dominant signal in cert threads).

**Decision:** `practical_cert_advice`

---

## 4. Data Collection Plan

| Item | Plan |
|------|------|
| **Source** | Public Reddit comments from r/cybersecurity certification threads |
| **Primary thread** | [Which cybersecurity certifications are actually worth it?](https://www.reddit.com/r/cybersecurity/comments/1rie39f/which_cybersecurity_certifications_are_actually/) |
| **Target size** | ≥ 200 labeled examples |
| **Target per label** | ≥ 20% each where possible; actively oversample minority classes |
| **Format** | Single CSV: `id`, `text`, `label`, `source_url` |
| **Split** | Notebook handles 70% / 15% / 15% train/val/test |

**Imbalance plan:** After initial collection, `cert_hype_or_gatekeeping` was underrepresented (19/202 = 9.4%). I collected additional gatekeeping/hype examples from the same thread and related cert discussions before finalizing the dataset.

**If a label stayed under 20%:** Continue targeted collection from threads with hiring complaints, cert elitism, or "worth it?" debates until at least ~30 examples per minority label or the thread was exhausted.

---

## 5. Evaluation Metrics

| Metric | Why it matters for this task |
|--------|------------------------------|
| **Overall accuracy** | Quick summary, but misleading with class imbalance |
| **Per-class precision, recall, F1** | Shows whether minority classes (hype/gatekeeping) are learnable |
| **Confusion matrix** | Reveals systematic confusions (e.g., evidence → practical) |
| **Baseline comparison** | Measures whether fine-tuning beats zero-shot Groq on the same test set |

**Definition of success:** Fine-tuned model achieves **≥ 0.70 weighted F1** on the test set **and** beats the zero-shot baseline by **≥ 0.05 accuracy**, with **F1 ≥ 0.50** on every class. A deployed moderation/quality tool would need at least this level before surfacing labels to users.

**Actual outcome:** Success threshold not met — fine-tuned model (64.5%) underperformed baseline (67.7%). See README for analysis.

---

## 6. AI Tool Plan

### Label stress-testing
Used Claude to generate 8 borderline posts (e.g., sarcastic cert praise, single-stat salary claims, "just get CISSP" comments). Refined definitions for `unsupported_cert_claim` vs. `cert_hype_or_gatekeeping` before bulk annotation.

### Annotation assistance
**Decision:** Manual labeling only. No LLM pre-labeling was used, to avoid noisy training signal on subjective boundaries. All 202 labels were applied by reading each comment against the definitions above.

### Failure analysis
After training, pasted 11 misclassified test examples into Claude and asked for pattern themes. Verified manually:
- Model collapses rare `cert_hype_or_gatekeeping` into `practical_cert_advice`
- Long, structured comparisons sometimes classified as advice because they contain imperative language ("start with Security+...")
- Short unsupported claims confused with comparisons when a cert name appears

---

## 7. Annotation Log — Difficult Cases

| Post (abbreviated) | Alternatives considered | Final label | Reason |
|--------------------|-------------------------|-------------|--------|
| "Security+ if you're brand new... OSCP for pentesting... CISSP/CISM for leadership..." | practical vs. evidence | evidence_based_comparison | Role-based cert comparison across career stages |
| "Thanks for the encouragement... applied to 150 jobs..." | unsupported vs. practical | unsupported_cert_claim | Personal vent; no structured advice or comparison |
| "CISSP And you will be the goat" | hype vs. unsupported | cert_hype_or_gatekeeping | Hype language, no reasoning |
| "Yea well GCFA is probably one of the flagships... GCFA + CISSP? You're real marketable." | evidence vs. hype | cert_hype_or_gatekeeping | Market hype without substantive tradeoff analysis |
| "Most valuable? For my career, it's been Security+." | unsupported vs. evidence | unsupported_cert_claim | Personal claim; barrier-to-entry mention is anecdotal |

---

## 8. Checkpoint Summary

- [x] 4 labels with one-sentence definitions and 2+ examples each
- [x] Hardest edge case documented with explicit decision rule
- [x] Data collection plan with imbalance strategy
- [x] Evaluation metrics beyond accuracy alone
- [x] Specific success threshold defined
- [x] AI tool plan for stress-testing, annotation (skipped), and failure analysis
