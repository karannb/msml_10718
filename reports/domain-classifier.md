# Can a photo-source classifier tell us which plant diagnoses to trust?

**No.** We trained a *source classifier* to separate the photos our *condition classifier* was trained on from the Reddit photos we apply it to. It separates them almost perfectly, but it detects the condition classifier's mistakes less well than the condition classifier's own confidence does.

## The two classifiers

Both are linear heads (logistic regression) on the same frozen DINOv2 embeddings of a 224 px photo. Neither sees the post text.

| | Condition classifier (existing) | Source classifier (new) |
|---|---|---|
| Question it answers | What is wrong with the plant? | Where does the photo come from? |
| Classes | healthy, watering, fungal/bacterial, pest, other | public training datasets, Reddit |
| Training photos | 12,129 photos from 4 public datasets ([details](dinov2-head.md)) | the same 12,129 photos vs 4,829 scraped Reddit photos |
| Role here | **its** mistakes are what we want to detect | candidate mistake detector |
| Doubt score we test (high = "do not trust the diagnosis") | **low own confidence:** $-\max_k p_k(x)$, with $p_k(x)$ its probability for condition $k$ | **looks like Reddit:** $s(x) = \mathrm{logit}\, P(\mathrm{Reddit} \mid x)$ |

Source classifier training: classes weighted equally; $C = 0.01$ chosen among 7 values by class-balanced log-loss on validation photos. Reddit photos are split by thread. The 96 evaluation threads, and photos nearly identical to theirs (DINOv2 CLS cosine ≥ 0.96), are removed.

## Evaluation photos (neither classifier was trained on them)

- **Public-dataset test photos:** the 200 labeled photos of `data/testset.csv`.
- **Reddit threads:** 96 resolved threads, 214 question photos. One diagnosis per thread: the condition classifier's probabilities and the source classifier's $s$ are averaged over the thread's photos.

**AUROC** = probability that a random member of group A scores higher than a random member of group B. 1 = perfect, 0.5 = chance.

## Result 1: the source classifier does its own job almost perfectly

Score: the source classifier's $s(x)$. Group A: Reddit photos. Group B: public-dataset photos.

| Photos | Reddit photos (A) | Public-dataset photos (B) | AUROC of the source classifier at recognizing Reddit photos |
|---|---:|---:|---:|
| Validation photos | 779 | 2,140 | 0.995 |
| Evaluation photos | 214 | 200 | 0.987 |

## Result 2: it is worse at detecting the condition classifier's mistakes

Group A: diagnoses the **condition classifier** got wrong. Group B: diagnoses the **condition classifier** got right. The two AUROC columns rank these same diagnoses with the two doubt scores.

| Diagnoses made by the condition classifier on | Wrong (A) | Right (B) | AUROC using the **source classifier** (looks like Reddit) | AUROC using the **condition classifier's own confidence** (low confidence) | AUROC gain of own confidence over the source classifier |
|---|---:|---:|---:|---:|---:|
| Public-dataset test photos (1 diagnosis per photo) | 24 | 176 | 0.40 [0.28, 0.52] | **0.88** [0.81, 0.94] | +0.48 [+0.33, +0.63] |
| Reddit threads (1 diagnosis per thread) | 65 | 31 | 0.60 [0.47, 0.71] | **0.76** [0.64, 0.87] | +0.16 [+0.03, +0.30] |

Brackets: 95% bootstrap intervals over photos or threads (10,000 resamples); the gain is paired. Both source-classifier intervals contain 0.5: it is not distinguishable from chance at detecting mistakes.

## Limits

- **The Reddit condition labels are approximate.** Claude Haiku mapped each thread's confirmed problem (text) to one of the 5 conditions; 12 of the 96 were spot-checked.
- **The Reddit row depends heavily on one condition.** 29 of the 31 threads the condition classifier gets right are `watering`. Its confidence may partly be detecting that condition rather than mistakes in general.
- One training run, one embedding model, 24 and 65 mistakes. This does not rule out other photo-source scores.
