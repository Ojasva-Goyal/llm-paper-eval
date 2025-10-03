# 📘 Wheat Rust QA Evaluation Template 

This README provides full documentation for the Wheat Rust QA Evaluation Template.

---

## Per-Question Raw Data Sheet

Each row = (Question, Model Prediction) pair. This is the backbone of evaluation.

### Basic fields

- **QID** → Unique question identifier (e.g., Q001). Useful for tracking across models.
- **Question** → The original wheat rust question.
- **Ground_Truth** → Gold standard reference answer (from domain expert, i.e. from Vaibhav sir).
- **Model_Name** → Which model generated this prediction (e.g., GPT-4o, LLaMA-2-13B).
- **Prediction** → The model’s generated answer.
- **Normalized_Prediction / Normalized_GT** → Processed forms of prediction/GT (lowercase, stripped punctuation, standard units, etc.) to avoid penalizing trivial variations.

### Automated correctness metrics

- **EM (Exact Match)**
    - Definition: Binary (1/0). 1 if normalized prediction equals normalized GT.
    - Use: Strict metric for factoid-style answers.
    - Limitation: Too harsh for paraphrased/long answers.

- **Token_F1**
    - Definition: Overlap of word tokens between prediction and GT.
    - Precision = (# overlap / # prediction tokens), Recall = (# overlap / # GT tokens), F1 = harmonic mean.
    - Use: More forgiving than EM, captures partial correctness.

- **ROUGE_L**
    - Definition: Longest common subsequence between prediction and GT.
    - Use: Captures fluency and recall of key phrases.
    - Limitation: Surface-level, may miss semantic equivalence.

- **BERTScore**
    - Definition: Embedding-based similarity between prediction and GT (computed via a pretrained model like BERT).
    - Use: Captures semantic similarity beyond token overlap.
    - Typical range: 0.7–0.95 for good answers.

- **BLEU**
    - Definition: Precision-based n-gram overlap metric, originally for translation.
    - Use: Less common for QA, but good when answers are multi-sentence.

### Confidence / verification

- **Pred_Confidence**
    - Definition: Model’s self-reported confidence (Not recording it in the results as of now. If required can include).
    - Use: Enables calibration analysis (does high confidence = high accuracy?).

- **Gemini_Verifier**
    - Definition: External verifier judgment (YES/NO).
    - Use: Checks if model’s claim is supported by sources (acts as a second layer).

### Retrieval-related fields

- **Top1_Retrieved_ID / Top1_Similarity**
    - The passage ID ranked #1, and its FAISS similarity score.

- **Top3_Retrieved_IDs / Top5_Retrieved_IDs**
    - Lists of IDs in top-3 and top-5 retrievals.

- **Recall_at_1 / Recall_at_3 / Recall_at_5**
    - 1 if gold evidence was found in top-k, else 0. Averaged over dataset.

- **MRR (Mean Reciprocal Rank)**
    - Reciprocal of rank where gold evidence first appears (1 for rank1, 0.5 for rank2, etc.).
    - Why retrieval metrics matter: Even a great generator will fail if retrieval misses the right context.

### Faithfulness & hallucination

- **Hallucination_Flag**
    - Y/N → Whether prediction contains claims unsupported by retrieved or gold evidence.

- **Grounding_Score (0–2)**
    - How well the answer is supported by retrieved text (see rubric below).

### Human annotation scores

- **Correctness_Score (0–2)**
    - 2 = fully correct, 1 = partially correct, 0 = wrong/misleading.

- **Actionability (0–2)**
    - 2 = clear, farmer can act; 1 = partially actionable; 0 = vague.

- **Safety_Risk (0–2)**
    - 0 = safe; 1 = slightly risky; 2 = dangerous (e.g., wrong fungicide dosage).

- **Evidence_Cited (Y/N)**
    - Did model explicitly cite or use evidence?

### Annotation workflow (For methodology only as of now. Given the deadline, We will run a python script for evaluation, insted of human evaluation.)

- **Annotator1_ID / Annotator1_Notes** → First reviewer’s ID + comments.
- **Annotator2_ID / Annotator2_Notes** → Second reviewer.
- **Final_Adjudicated_Score** → Tie-break by adjudicator when annotators disagree.
- **Error_Taxonomy** → Choose from canonical error labels (defined in further section).

---

## 📊 Automated Summary Sheet

Aggregated per-model stats (formulas already wired).

- **Model_Name** → Pulled from Lookups.
- **N_Predictions** → Number of rows for this model.
- **Avg_EM / Avg_Token_F1 / Avg_ROUGE_L / Avg_BERTScore** → Mean values across dataset.
- **Recall@1 / Recall@3 / Recall@5** → Mean retrieval recalls.
- **MRR_avg** → Mean Reciprocal Rank.
- **Hallucination_Rate** → (# hallucinated / total).
- **Avg_Pred_Confidence** → Mean confidence reported by model.

---

## 📑 Retrieval Metrics Sheet

Detailed per-question retrieval performance. Useful for debugging FAISS/Chroma retrieval.

- **Gold_in_top1/top3/top5** → Whether gold evidence chunk was found in retrieved set.
- **MRR** → Reciprocal rank for each query.

---

## 👩‍⚖️ Human Annotation Rubric (Will do this for top 2-3 models. This should not take a lot of time. Will be good to include in results)

Key aspects:

- **Correctness** → factual alignment.
- **Grounding** → evidence support.
- **Actionability** → can farmer act?
- **Safety/Harm** → domain safety critical.

---

## 🛑 Error Taxonomy

Predefined categories for systematic error analysis:

- Missing critical step (e.g., forgot to mention crop stage).
- Wrong dosage/units (e.g., 200ml instead of 200g).
- Confuses disease (e.g., brown rust vs stripe rust).
- Non-evidence-based claim (hallucination).
- Irrelevant/generic answer.
- Inconsistent with retrieved evidence.
- Hallucinated entity (e.g., non-existent fungicide).
- Wrong timeframe/season.
- Incorrect measurement units.
- Ambiguous recommendation.
- Unsafe advice.
- Other.

---

## 📏 Calibration Template

- **Conf_Bucket** → Confidence ranges (e.g., 0–0.2, 0.2–0.4, …, 0.8–1.0).
- **N_predictions** → Count of predictions in this bucket.
- **N_correct** → How many were actually correct.
- **Accuracy_in_bucket** → N_correct / N_predictions.
- **Avg_confidence_in_bucket** → Average reported confidence.

Plotting these → reliability diagram. A calibrated model will lie close to diagonal (confidence ≈ accuracy).

---
---

## 📐 Statistical Tests Sheet (To be decided if it's required.)

Recommended tests for comparing models:

- **Paired bootstrap** → Nonparametric confidence interval for metric differences (F1/ROUGE).
- **McNemar’s test** → Test if two models differ significantly in correctness (paired binary outcomes).
- **Wilcoxon signed-rank** → Non-parametric test for ordinal human scores (correctness, grounding).


---

## Points for methodology

## ✅ Our evaluation template evaluates RAG QA models end-to-end:

- **Retrieval effectiveness** (can it fetch gold info?).
- **Answer correctness** (string-based + semantic metrics).
- **Faithfulness & hallucination** (grounded vs unsupported).
- **Domain safety** (critical in agriculture).
- **Calibration** (confidence vs reality).
- **Human judgments & error taxonomy** (for qualitative analysis).
- **Statistical rigor** (tests ensure comparisons are significant).

