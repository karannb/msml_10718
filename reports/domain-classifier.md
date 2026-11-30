# Can a train-vs-Reddit classifier tell us which predictions to trust?

**No.** We trained a classifier to separate the condition classifier's training photos from the Reddit photos we apply it to. It separates them almost perfectly, but it flags the condition classifier's errors less well than that classifier's own confidence.

## Setup

- **Condition classifier** (the model whose errors we want to flag): the existing linear head on frozen DINOv2 embeddings, 5 labels, 224 px, trained on all four datasets ([details](dinov2-head.md)). Its confidence is its highest class probability, $\max_k p_k(x)$.
- **Domain classifier** (new): class-balanced logistic regression on the same embeddings. Its score is $s(x) = \mathrm{logit}\, P(\mathrm{Reddit} \mid x)$. It sees photos only, not the post text.
- **Training photos:** 12,129 training photos of the condition classifier vs 4,829 scraped Reddit photos. Reddit photos are split by thread. The evaluation threads, and photos nearly identical to theirs (DINOv2 CLS cosine ≥ 0.96), are removed.
- **Regularization:** $C = 0.01$, chosen among 7 values by class-balanced log-loss on validation photos (2,140 dataset, 779 Reddit).
- **Evaluation sets**, not used to train either classifier:
  - the 200 labeled dataset photos of `data/testset.csv`;
  - the 96 resolved Reddit threads (214 question photos). A thread's $s$ is the mean over its photos; the condition classifier's probabilities are averaged the same way.

## Results

**1. The domain classifier fits correctly.**

| Photos | AUROC, dataset vs Reddit |
|---|---:|
| Validation (2,140 dataset, 779 Reddit) | 0.995 |
| Evaluation (200 dataset, 214 Reddit) | 0.987 |

**2. It flags errors less well than the condition classifier's confidence.** AUROC = probability that a wrong prediction gets a higher warning score than a correct one (higher is better, 0.5 = chance). The warning score is $s$ or $-\max_k p_k$.

| Evaluation set | Wrong predictions | Domain classifier | Own confidence | Difference (confidence − domain) |
|---|---:|---:|---:|---:|
| Dataset test photos | 24 / 200 | 0.40 [0.28, 0.52] | **0.88** [0.81, 0.94] | +0.48 [+0.33, +0.63] |
| Reddit threads | 65 / 96 | 0.60 [0.47, 0.71] | **0.76** [0.64, 0.87] | +0.16 [+0.03, +0.30] |

Brackets: 95% bootstrap intervals over photos or threads (10,000 resamples); the difference is paired. Neither domain-classifier interval excludes chance.

## Limits

- **The Reddit labels are approximate.** Claude Haiku mapped each thread's confirmed problem (text) to one of the 5 labels; 12 of the 96 were spot-checked.
- **The Reddit comparison depends heavily on one label.** 29 of the 31 threads the condition classifier gets right are `watering`. Its confidence may partly be detecting that label rather than errors in general.
- One training run, one embedding model, 24 and 65 errors. This does not rule out other shift scores.
