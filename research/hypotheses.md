# Hypotheses (final, frozen with preregistration v1)

Status: G0 admitted 2026-12-29 (`INV-2026-0080`); G1 PASS conditional; G2 packet 2026-12-29; **H1 approved 2026-12-29 18:15 +07** (IP PUBLICATION ONLY; entitlement confirmed; bioRxiv; venue delegated, final plan in `publication/venue_assessment.md`); G3 dev partition and pilot complete; **preregistration v1 frozen 2026-12-29 19:08 +07** (`research/preregistration.md`, frozen copy in `research/timestamps/`, provenance in `research/provenance.json`). H2 threshold decision: owner-approved thresholds and estimands retained unchanged after dev evidence and consultation with ChatGPT/Kongming/brainstormer (owner delegated: "Trao đổi với các agent và chatgpt để quyết định đi"); record in `research/decision_log.md`.

Arm (framework 1.1): **outside the programme**, by owner exception recorded in `decision_log.md` (bounded computational chemistry / CADD collaboration with the family labs; open-data computational stage allowed, lab data only under written agreement).

Contribution type: **measurement study**. The paper measures how large the recorded assay-condition shift in antimicrobial peptide (AMP) MIC is and whether recorded condition metadata improves condition-specific MIC prediction over an otherwise identical condition-blind model on held-out peptide–strain groups. No new predictor architecture and no wet-lab validation are claimed.

## Problem

DBAASP v4 records the same peptide–strain pair many times under different assay conditions (medium, inoculum, salt/serum, pH, ionic strength). A frozen kill test on the full DBAASP v4 snapshot found that among 6,831 exact-point same-peptide same-strain contrast pairs from 2,411 groups, 76.4% differ by at least twofold and 40.7% by at least fourfold (95% CI 39.0–42.3%), with 324 pairs moving between the active (<25 µg/ml) and inactive (>100 µg/ml) bands. Existing sequence-based MIC predictors are typically trained and reported as a single value per peptide–strain pair and their papers do not state how they handle condition-resolved labels. Whether they track condition shifts, average them out, or fail only under condition metadata changes is not measured.

## Research question

Does antimicrobial peptide MIC prediction transfer across assay conditions: how large is the recorded condition shift, and does giving a model the recorded condition metadata improve prediction of condition-specific MICs over a condition-blind model?

## Confirmatory hypotheses

| ID | Statement | Test / decision rule | Role |
|---|---|---|---|
| H1 | The recorded assay-condition shift is large: most exact-point contrast pairs differ by ≥2-fold, with active/inactive band moves. | Descriptive on the frozen snapshot (6,831 pairs: 76.4% ≥2-fold, 40.7% ≥4-fold, CI 39.0–42.3%, median \|log2\| 1.0, 324 band moves) and recomputed on the confirmatory pool with the same rules and 2,000-draw cluster bootstrap over peptide–strain groups (seed 20261229). No pass threshold. | Measurement headline |
| H2a | Supplying recorded condition metadata lowers pooled out-of-fold error over a condition-blind model. | Primary split = 5-fold GroupKFold on peptide–strain key (seed 20261229), confirmatory pool. ΔMAE = MAE(M1_ridge) − MAE(M2_ridge) in log2 µM. **Pass iff** ΔMAE ≥ 0.10 log2 µM AND 95% cluster-bootstrap CI lower bound > 0 AND one-sided bootstrap p < 0.05 after Holm. | Primary test |
| H2b | Condition metadata orders within-group condition-contrast pairs correctly. | M2_ridge pairwise sign concordance on evaluable out-of-fold contrast pairs (same group and same held-out fold); observed ties excluded; predicted ties \|Δpred\| ≤ 1e-9 log2 µM count 0.5 (half credit; M1_ridge = 0.50 by construction). **Pass iff** concordance ≥ 0.60 AND 95% CI lower bound > 0.50 AND one-sided bootstrap p < 0.05 after Holm. | Primary test |
| H3 | Condition shift and model contrast are heterogeneous across species and condition fields. | Per-stratum descriptive with counts; no pass/fail claim; strata with <200 contrast pairs pooled or shown as counts only. | Exploratory |

H2 is confirmed only if both H2a and H2b pass after Holm–Bonferroni correction across the two primary tests (FWER α = 0.05). Otherwise H2 is reported as not supported (null/partial) and the paper leads with H1 and the prespecified secondary measurements.

## Primary models and metrics

- **M0:** training-fold mean.
- **M1 (condition-blind):** 7 peptide descriptors (length, MW, net charge at pH 7, GRAVY, aromatic fraction, hydrophobic fraction, pI) + species one-hot (top 50 + other) + train-only smoothed strain target encoding nested in species/global mean (k = 10). No condition field, no study/reference identifier.
- **M2 (condition-aware):** M1 + recorded condition fields: medium category (vocabulary + other + missing), cfu (log10 + missing indicator), salt/serum category (+ other + missing), ionic strength (+ missing indicator), pH (+ missing indicator).
- Both are Ridge regressions on log2 µM with training-fold median imputation, standardisation and alpha chosen by inner 5-fold grouped CV on training folds only (grid 0.1–10,000). HistGradientBoosting is a secondary replication. Secondary split = 5-fold GroupKFold on peptide key.
- **Cluster bootstrap:** 2,000 draws over peptide–strain groups, seed 20261229; two-sided 95% percentile CIs; one-sided p = (1 + #{draws ≤ null})/(draws + 1) with null 0 for ΔMAE and 0.5 for concordance; Holm step-down across H2a and H2b.

## Prespecified secondary analyses (not decision-changing)

Contrast-bearing-row ΔMAE (rows in groups with ≥2 exact-point rows; dev 0.0362 vs pooled 0.0092); tie-excluded concordance sensitivity; within-group R²; additive within-group condition reference model (ACR; dev ΔMAE 0.0032 pooled, 0.0185 multi-row, concordance 0.6604); study-ID boundary benchmark (train-only smoothed study-ID target encoding added to M1; dev ΔMAE 0.1625, concordance 0.528); naive-vs-nested target-encoding diagnostic (dev bias −0.126); HistGBM replication; 200-draw condition-permutation null (seed 20261231); secondary peptide-key split; H1 descriptive recomputation on the confirmatory pool. Details in `research/preregistration.md`.

## Scope and constraints

- Data for the computational stage: public DBAASP v4 snapshot (REST API v4.0.1, 2026-12-28: 25,542 records, 0 failures, raw responses hashed in `../invention-engine/pilots/inv-0080-amp-mic-condition-transfer/`), attribution to DBAASP and Pirtskhalava et al. (NAR 2021; v4 DOI 10.1093/nar/gkag1050).
- Scope limited to monomeric peptides and MIC rows convertible to micromolar; non-monomer records, MBC/IC50/cytotoxicity rows excluded as in the kill test.
- No wet-lab work, no lab data, no lab-funded APC until a written agreement exists (data ownership, authorship, IP, disclosure, institutional permission, APC sponsor); no lab validation claimed.
- CPU-only analysis; no GPU budget requested; no APC paid by the owner (framework rule 5).
- Priority protection: does not reduce ICMR 2027, SO-101 question A or the 2027 PhD application effort (owner statement 2026-12-29).

## Practitioner's alternative

A practitioner today would either report one MIC value per peptide–strain pair and ignore assay conditions, or run every assay in a single standard medium (for example CLSI MHB) so that conditions never vary. The second is expensive for every new peptide and impossible for literature data; the first silently treats condition-dependent labels as noise. The result matters if condition metadata recover a measurable part of the shift: then predictors and benchmark papers should report and condition models on assay metadata rather than publish a single-number leaderboard. If condition metadata do not recover that shift, the paper gives the bound, the achievable reference and the rule for what benchmark papers must disclose.

## Minimum publishable evidence

1. A frozen, dated, hashed DBAASP v4 snapshot and reproducible measurement of the condition shift, including coverage and missingness limits.
2. A leakage-safe comparison of condition-blind versus condition-metadata models on held-out peptide–strain groups, with cluster-aware uncertainty and sensitivity to split, units and condition grouping.
3. Honest reporting of what condition metadata cannot fix (sparse salt/ionic/pH coverage, database curation limits, provenance confounding, no wet-lab validation unless a written lab agreement exists).

## Target research community and venue plan

Community: antimicrobial peptide discovery, cheminformatics and clinical microbiology readers who use MIC predictors and DBAASP.

Venue plan (final decision 2026-12-29, facts with URLs and access dates in `publication/venue_assessment.md`): primary **JCIM** (ACS, Article, subscription route, fit 86); fallback 1 **Molecular Informatics** (Wiley, fit 79, subscription route); fallback 2 **JMGM** (Elsevier, fit 78, subscription route); fallback 3 **JAC** (OUP, fit 74, subscription route); conditional fallback 4 **AAC** (ASM, fit 70, S2O with mandatory page charges requiring a waiver). Briefings in Bioinformatics and Bioinformatics are excluded as fully open access with APCs. Preprint platform: bioRxiv approved.
