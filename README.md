# Beyond Translationese: Nepali NLI Contrast Sets for Negation and Quantifiers

## What this project is

Most Nepali NLI benchmarks (e.g. MNLI-Nepali / NLUE) are built by machine-translating
English datasets. Models can score well on these while still failing to handle
negation and quantifiers correctly, two phenomena where small wording changes
flip the correct label (entailment / contradiction / neutral), often because
models rely on surface shortcuts rather than real semantic understanding.

This project builds linguistically controlled Nepali contrast sets for both
phenomena, evaluates existing pretrained models on them, and tests whether
targeted fine-tuning actually closes the gap or only partially does so.

## Data generation

Each contrast set starts from one base premise-hypothesis pair and varies it
along two controlled axes, producing 6 pairs per set. An LLM generates the
fluent Nepali surface text from a fixed template; the logical structure and
correct label are fixed *before* generation, not decided by the LLM. Every
pair is then reviewed by two native Nepali-speaking annotators.

### Negation sets (axes: count × clause position)

| Negation count | Position | Example hypothesis (base premise: "राम विद्यालय जान्छ र गृहकार्य गर्छ।") | Label |
|---|---|---|---|
| 0 | main | राम विद्यालय जान्छ। | Entailment |
| 1 | main | राम विद्यालय जाँदैन। | Contradiction |
| 1 | embedded | राम विद्यालय जान्छ भन्ने कुरा सत्य होइन। | Contradiction |
| 2 | main (cancel) | राम विद्यालय नजाने कुरा गलत होइन। | Entailment |

Two-negation variants are built so the negations cancel and the label returns
to its 0-negation value, so a model can't solve the task by just counting
negation words.

### Quantifier sets (axes: relation type × NP position)

| Relation | Position | Example hypothesis (base premise: "कक्षाका धेरै विद्यार्थीले परीक्षा पास गरे।") | Label |
|---|---|---|---|
| Same | subject | कक्षाका धेरै विद्यार्थीले परीक्षा पास गरे। | Entailment |
| Strengthen | subject | कक्षाका सबै विद्यार्थीले परीक्षा पास गरे। | Contradiction / Neutral (context-dependent) |
| Weaken | subject | कक्षाका केही विद्यार्थीले परीक्षा पास गरे। | Entailment |
| Strengthen | object | विद्यार्थीहरूले सबै प्रश्न हल गरे। | Contradiction / Neutral (context-dependent) |

Unlike negation, strengthen/weaken does not map to one fixed label. The
correct label depends on the monotonicity (upward- or downward-entailing
context) of the specific base sentence, so a model can't learn "strengthen
always flips the label" as a shortcut.

## Scale and targets

- ~1,000 pairs for negation (≈167 base sets × 6)
- ~1,000 pairs for quantifiers (≈167 base sets × 6)
- Annotated by 2 native Nepali speakers, agreement measured via Cohen's kappa,
  disagreements adjudicated jointly

## Evaluation

Five pretrained models (XLM-R Base, mDeBERTa-v3 Base, NepBERTa, DeBERTa-Nepali,
RoBERTa-Nepali) are evaluated on MNLI-Nepali and on both contrast sets, then
fine-tuned jointly on the combined contrast-set training split and
re-evaluated, to measure whether targeted exposure changes behavior.

### Baseline results on MNLI-Nepali

| Model | Accuracy | Macro-F1 |
|---|---|---|
| mDeBERTa-v3 Base | 0.7923 | 0.7918 |
| XLM-R Base | 0.7584 | 0.7582 |
| DeBERTa-Nepali | 0.7402 | 0.7403 |
| NepBERTa | 0.7138 | 0.7144 |
| RoBERTa-Nepali | 0.6971 | 0.6979 |

## Status

Baseline models trained and evaluated on MNLI-Nepali. Contrast-set generation,
annotation, fine-tuning, and final evaluation are in progress.
