# Preregistration — Assay-condition transfer in antimicrobial peptide MIC prediction (DBAASP v4)

Public preregistration deposit for a measurement study: whether antimicrobial peptide MIC prediction transfers across recorded assay conditions, and whether recorded condition metadata improves condition-specific MIC prediction over a condition-blind model.

- Author: Duc Nguyen Tien (ORCID 0009-0008-7075-4496; independent researcher)
- Frozen: 2026-12-29 19:08 +07 (UTC+7)
- Frozen file: `research/preregistration-v1-frozen.md`
- SHA-256 of the frozen file: `4ad71e7ab677ab843c91d4ac9a40bf31182def5bec9ec499ce796b6d4e439d57`
- Supporting files: `research/hypotheses.md` (final hypotheses), `configs/feature_vocab.json` (frozen categorical vocabulary, SHA-256 `880d833360a8a9a12b459e0f3d7e8473f5e7316a711f43d30331c6127c6e535f`)

## What the preregistration fixes

- Data: frozen DBAASP v4 snapshot fetched 2026-12-28 (25,542 records; API v4.0.1), exact-point MIC rows in µM; 20% development partition (seed 20261230) excluded; confirmatory pool = 77,278 rows, 68,884 peptide–strain groups.
- Primary tests: 5-fold GroupKFold on the peptide–strain key; H2a = pooled out-of-fold ΔMAE = MAE(M1_ridge) − MAE(M2_ridge) ≥ 0.10 log2 µM; H2b = within-group pairwise sign concordance of M2_ridge ≥ 0.60 (observed ties excluded; predicted ties within 1e-9 log2 µM count 0.5); cluster bootstrap over peptide–strain groups (2,000 draws, seed 20261229); Holm across H2a and H2b at α = 0.05.
- H1 (condition-shift measurement) is descriptive; H3 (heterogeneity) is exploratory; prespecified secondary analyses (contrast-bearing-row ΔMAE, tie sensitivity, within-group R², additive within-group condition reference, study-ID boundary benchmark, naive-vs-nested target-encoding diagnostic, HistGBM replication, 200-permutation null, secondary peptide-key split) are reported but not decision-changing.

## Why the thresholds were not changed after the development pilot

The H1 approval (2026-12-29 18:15 +07) set the thresholds and the Holm testing plan before any development result was shown. After the development partition (19,326 rows, disjoint from the confirmatory pool) was analysed, the owner asked for consultation with ChatGPT and subagents before deciding. The preregistration records the decision to keep the approved thresholds and estimands unchanged and to report the contrast-bearing-row and reference analyses as prespecified secondaries. No confirmatory-pool labels were inspected before this freeze.

## Verification

This file and the files in this repository were deposited as a public commit on 2026-12-29 before any confirmatory run. Verify with `shasum -a 256 research/preregistration-v1-frozen.md` (expected hash above); `MANIFEST.sha256` lists every deposited file. The private project repository has the same frozen copy in `research/timestamps/preregistration-v1-frozen.md`.
