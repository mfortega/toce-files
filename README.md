# Supplementary materials — Parsons Problems with and without distractors

**Prepared for anonymous peer review — ACM Transactions on Computing Education (TOCE).**

This package is designed to let reviewers inspect the experimental treatment and main numerical results without navigating the research team's internal processing workflow.

## What to open first

1. **`EXERCISES_SD_CD.html`** — open directly in a web browser. A searchable, side-by-side presentation of **64 paired exercises / 128 versions**, across C, Go, Java and Python. Each pair shows the problem statements, exported Parsons block text (`startCode`) and optional hints. The exercise files are derived from the actual exercises made available at the online judge (autograder); they are not a reconstruction of the complete drag-and-drop interface.
2. **`KEY_RESULTS.csv`** — a single concise table covering the eight RQ1 primary outcomes, the RQ2 multiplicity result (none of 40 confirmatory interactions remained significant after Holm adjustment), and the RQ3 longitudinal self-efficacy estimate. Outcomes, model families, effect scales, confidence intervals and p-values are included. See the manuscript for study design, covariates, variable definitions and interpretations.
3. **`ORIGINAL_EXERCISES_OPTIONAL.zip`** — optional complete export of the 128 exercise versions, with their original statements, blocks, support/reference code and I/O test cases. This is for detailed inspection; it is not required for reading the HTML overview.

## Conditions and study boundaries

- **SD** = Parsons problems *without* distractor blocks; **CD** = problems *with* distractor blocks. The paired activities are intended to isolate distractor presence. Some versions contain secondary textual adaptations assessed by the research team as pedagogically equivalent (such as different numeric values); this is an informed pedagogical judgment, not a psychometric calibration.
- RQ1/RQ2 use the relevant observed student activity cycles; RQ3 uses observed transitions across consecutive lists. Students with incomplete participation contribute to eligible analyses for which their observations exist; missing longitudinal responses were not imputed.
- **OR** = odds ratio, **RR** = rate ratio, **DIF** = adjusted difference, and **CI95** = 95% confidence interval. For RQ1, the effect contrasts the CD condition with SD. RQ3 reports a longitudinal regression coefficient.

## Data availability and reproducibility

The study's participant-level event logs, questionnaires, and linkage information are not in the public supplementary files for ethical/privacy reasons. Consequently, **the inferential models cannot be independently re-estimated from this compact package alone**. The original internal Python analysis pipeline and audit logs were intentionally left out of this reviewer-facing package to avoid obscuring the core materials; removing them does not establish end-to-end computational reproducibility.

The researchers have authorized the dissemination of the exercises, embedded images and public aggregate results for anonymous peer review. This is not an unrestricted third-party reuse license. No author or institutional identifiers are provided here.

