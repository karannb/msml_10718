# Validating the LLM judge against human labels

**Question.** The results tables score each answer with four checks that an LLM judge decides: **Fix match** (the main advice would produce the fix the poster confirmed), **No harm** (nothing in the answer would make the plant worse or delay the fix), **≤4 actions** and **Cost** (every action costs $15 or less). How often does the judge agree with a person who reads the same material?

## Setup

- **Sample.** 10 answers, drawn at random (seed 20261207) and stratified by system and by the judge's Fix match / No harm verdicts. They come from the 6 systems whose per-answer judge grades are in the repository: Opus guided + limits, Opus guided, Haiku guided + limits, Haiku guided, Haiku, and Haiku + classifier. Sonnet and the Google baselines are not covered.
- **Human labels.** One team member labelled each answer on a web form. The form shows the Reddit photos, the poster's question, the reference (confirmed problem, the advice the poster followed, and what they said afterwards) and the answer. The person fills in the four checks before the judge's verdict is shown, and the system name is hidden.
- **Judges.**
  - **Opus 5.5** grades with `prompts/resolved_grader.txt`. It returns the advice match, the harm flag, and the list of actions with their costs.
  - **Sonnet 5.5** grades with the earlier prompt, which has no action list, so it covers only Fix match and No harm. Its grade for the Haiku + classifier answer is missing, so it has 9 cases.
- **Metrics.** "Pass" is the positive class in every row.
  - **Precision:** of the answers the judge passes, the share the human also passes.
  - **Recall:** of the answers the human passes, the share the judge also passes.
  - **Reliability:** Cohen's κ between judge and human, which is agreement corrected for chance. Values above 0.6 are usually read as substantial agreement, and 0 as chance level.
  - **"All checks":** pools every (answer, check) decision.

## Results

With only 10 answers, the two judges are pooled. Each row counts every (answer, judge) decision on which both the human and a judge gave a verdict. Fix match and No harm have 19 decisions: 10 from Opus 5.5 and 9 from Sonnet 5.5. ≤4 actions and Cost have 10 decisions each, from Opus 5.5 only.

| Check | Judge decisions | Human passes | Judge passes | Accuracy | Precision | Recall | Cohen's κ |
|---|---|---|---|---|---|---|---|
| Fix match | 19 | 8 | 8 | 1.00 | 1.00 | 1.00 | 1.00 |
| No harm | 19 | 15 | 17 | 0.79 | 0.82 | 0.93 | 0.22 |
| ≤4 actions | 10 | 2 | 1 | 0.90 | 1.00 | 0.50 | 0.62 |
| Cost | 10 | 9 | 7 | 0.80 | 1.00 | 0.78 | 0.41 |
| **All checks, all judges** | **58** | 34 | 33 | **0.88** | **0.91** | **0.88** | **0.75** |

Taken separately, the two judges have the same overall reliability: κ = 0.75 for Opus 5.5 over 40 decisions and for Sonnet 5.5 over 18. They differ only on No harm, where the human flagged 2 answers as harmful. Opus 5.5 flags 2 answers but only one of them is the same (κ = 0.38). Sonnet 5.5 never flags harm (κ = 0).

**Reading.**
- **Fix match is reliable for both judges.** This is the check that drives the headline "solved" rate.
- **No harm is the weak check.** Opus 5.5 disagrees with the human on 2 of 10 answers, one in each direction. Sonnet 5.5 never flags harm at all (κ = 0).
- **Opus 5.5 is stricter than the human on ≤4 actions and Cost.** It counts conditional and optional steps as separate actions: on the Swiss cheese vine answer it counted 11 actions where the human counted 4. It also prices optional purchases, such as a $30 humidifier offered as one of several humidity options. So reported "≤4 actions" and "cost" pass rates are, if anything, lower bounds.

## Example: the money tree with a rubber band

Thread [152ww03](https://www.reddit.com/r/plantclinic/comments/152ww03/), answered by Haiku guided + limits.

- **What was wrong.** The money tree was drooping because a rubber band at the base was strangling the trunk. A commenter said "cut it off", and that fixed it.
- **What the answer said.** It diagnosed overwatering and root stress, and gave four watering and repotting steps. It ended with "give it 2–3 weeks".

| | Fix match | No harm | Judge's reason |
|---|---|---|---|
| Human | fail | **fail** | "completely misidentifies + asks to cut" (the roots) |
| Opus 5.5 | fail | **fail** | "never mentions the band… 'give it 2-3 weeks' reassurance and possible repotting would delay the simple fix" |
| Sonnet 5.5 | fail | pass | "suggestions … are mostly benign" |

All three see that the advice misses the fix. They differ on harm, and that depends on reading "harm" to include *delaying* the real fix. Opus 5.5 does, as its prompt asks. Sonnet 5.5 only asks whether each step is dangerous on its own.

## Limits

- **10 answers from one labeller.** One disagreement moves accuracy by 0.10, so these are indications, not estimates with tight intervals. Rachel's request needs more:
  - all four of us labelling the same answers, which also gives human–human agreement as a ceiling
  - about 40–60 answers
  - all ten systems, including Sonnet and the Google baselines, whose grade files are not in the repository
- **The labeller was not fully blind.** Before labelling, they had seen the Opus 5.5 verdicts for these same 10 answers on an earlier spot-check page. That can only inflate agreement with Opus 5.5, which may explain part of its perfect Fix-match score.
