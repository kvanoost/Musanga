# SAM manuscript — reuse-first development plan

## Manuscript-first scope (30 November 2026)

This project **upgrades Nadine's existing manuscript**, rather than replacing it with an unrelated method-development article. Use a simple two-part paper:

1. **Main ecological analysis (78 exhaustive plots):** frozen, prompt-free SAM1 ViT-H applied across Baego, MOS, Yangambi and Yoko; validate visible-crown matching and errors in plot-level crown density, size distributions and canopy union cover, relating them to stand age, stem density and all-species basal area. These are the main Results and principal figures.
2. **Focused Baego reference-quality case study:** retain Nadine's original multiple-expert annotations, QField field-linked crowns and disagreement/boundary uncertainty. Examine whether the QField sample is preferentially easy/large crowns, but do not assume intentional selection. Explain how reference choice changes reported SAM accuracy.

Retain Nadine's study context, text and figures wherever supported. Prefer **four main figures**: study design, crown-level detection, ecological gradient, Baego expert/QField comparison. Previous scale analysis, crown merging/splitting diagnostics and alternative implementations are supplementary/diagnostic only where necessary. Avoid unnecessary SAM variants, hyperparameter searches, new training, or splitting the paper into multiple projects.

Proceed by reusing existing code as documented below. Apply source-appropriate denominators: 78 plots for the main study; Nadine's expert/QField polygons only for the Baego sub-study. Clearly distinguish visual crown inventories from field inventories of stems.


Repository: `kvanoost/Musanga`, branch `SAM`. This branch was forked from `V5`. **Do not edit historic `Crown/` notebooks in place.** New implementation belongs in `SAM/` and outputs in a dedicated, versioned Google Drive SAM folder. No existing results or raw files may be overwritten or deleted.

## Scientific target

Evaluate the **ecological reliability of frozen, prompt-free SAM1 crown delineation across tropical forest age and structural gradients**. This is not a SAM1–SAM3 competition or a new training pipeline. The primary units are 78 exhaustive field-plot footprints at Baego (7), MOS (20), Yangambi (41), Yoko (10), with the latest Nadine age-enhanced plot layer and original tree-crown layer.

## Input authority and compatibility

- **Authoritative plot footprints + ages:** `SAM_Plot_Data_BA_nobuffer_ROI_age.gpkg` (user-supplied final version). Original production plot file: `Final/Data/Field/Plot_Data_BA_nobuffer_ROI 4.gpkg`; keep unchanged. Existing plot attributes and geometries were reported identical; crosswalk Baego `BAR53` (legacy) -> `BAR50` (age-enhanced file). Re-verify join, uniqueness, footprint and age semantics in NB00.
- **Authoritative crown geometries:** `Final/Data/Field/Tree_Annotation_georef_nadine_new 1.gpkg` (3,324 original polygons, most outside the plot footprints, so spatially assign and clip instead of trusting empty crown metadata).
- **Class dictionary supplied by Nadine:** 1 Musanga; 2 Other; 3 Palmier; 4 Bambou; 5 Troué; 6 Gilbert; 7 Speciel (palm-like); 8 Sol. Only seven class IDs occur in original crown file. Tree/non-tree categorization requires documented inclusion policy; do not call all classes species.
- Plot fields include `N_total`, `BA_total_ha`, `pct_BA_musanga`, other stem and BA statistics, `surface_ha`, `annotated`; latest file adds `Years`. These are independent field indicators, **not** image crown counts.
- Known QA: historically 523/3,324 invalid crown geometries; repair in memory, log count and area differences, quarantine large changes; do not modify raw GPKG. For Yoko `12Y1`, stem/BA inventory covers 0.12 ha of a 0.16 ha mapped plot; treat BA comparisons separately.
- Source Drive folder observed: `https://drive.google.com/drive/folders/1usSwO0Th_4jQy_ZaEtTPwdZ_vg4EP_B7`. The user-supplied final age GPKG must be stored at a stable agreed location before Colab can run independently.

## Prior SAM work to maximize (existing, read-only)

| Legacy artifact | Proven contribution | Reuse in new work |
|---|---|---|
| `Crown/01_Frozen_SAM1_All_ROIs.ipynb` (branch SAM inherited from V5) | Official SAM1 ViT-H automatic mask generator, frozen settings, 40 m processing cores, 60 m context, 40 m exterior halo, centroid-in-core retention, resumable tiles, two postprocessing variants | Port inference engine and configuration **without modifying thresholds**. Generalize imagery, ROI IDs and output naming for 78 plots; first test reproduction on old Baego ROIs. |
| `Crown/00_Crown_Ecological_Metrics.ipynb` | Counts/density from centroid-selected crowns; *separate* clipped summed CPA and union canopy cover; crown-area distributions | Reuse ecological metric definitions. No SAM versus sparse Nadine stand comparisons. |
| `Crown/02_SAM1_Spatial_Error_Diagnostics.ipynb` | Area-based canopy intersection/omission/commission; union IoU; one-to-one crown IoU 0.50 Hungarian matching; tentative merges and splits | Port geometry error decomposition; maintain distinction between object and area performance. |
| `Crown/03_Musanga_SAM1_Error_Association.ipynb` | Historical species/context error experiments | Review/port only after full code verification; do not interpret probabilities as species truth. |
| `Crown/04_Spatial_Scale_and_Forest_Structure.ipynb` | Same-footprint paired 10, 20, 40 m aggregation, canopy error cancellation, reference size heterogeneity and crown crowding | Port paired-scale analysis and warning against treating nested windows as independent observations. |
| `main:KVO_06_SAM3_Baego_Crown_Discovery.ipynb` | Original Block 53 SAM1 replication and historical benchmarks; later frozen ecological experiments Blocks 64–65 | Preserve as provenance and cross-check settings; avoid re-running historical experiments unnecessarily. Not automatically equivalent to the modern fixed SAM1 configuration. |
| `main:KVO_07_Nadine_Manuscript_Ecological_Validation.ipynb` | Read-only synthesis of historical Block 64–65 CSVs | Reuse reporting/figures if outputs exist; do not treat as 78-plot validation. |

Historic outputs are in `MyDrive/Colab Notebooks/Musanga/V2/Crown/` and `KVO_work/KVO_06_UNet_guided_SAM3/`. Verify actual presence/checksums before reuse.

## Frozen-model and evaluation rules

1. **No training, no folds required** for a truly frozen algorithm; freeze model, preprocessing, mask generator, filtering, NMS and minimum-area rules before looking at 78-plot accuracy.
2. Run inference with all imagery context needed around plot boundaries. Preserve halo crowns so clipped cover measurements do not lose boundary-overlapping canopies.
3. Counts use one globally consistent crown-ownership rule (centroid within plot, with boundary sensitivity). Cover uses all intersecting crowns clipped to plot geometry. Summed CPA and union cover are distinct.
4. Distinguish all-species field stems from UAV-*visible* crowns; the denominators are not interchangeable. Field richness cannot be inferred from categorical crown IDs.
5. For object evaluation, report a fixed primary IoU threshold with sensitivity tests, one-to-one matching and explicit omission/commission/merging/splitting diagnostics. Never call loose matches definitive true positives.
6. For structural/successional comparisons use plot-level outcomes, site/stand grouping and cluster-aware uncertainty. Nested windows and same-age sites are not independent replications. Verify ages for old-growth versus dated stands.
7. Parameter tuning or empirical calibration using plot references would *then* require held-out validation; otherwise avoid it.

## New notebooks — only new analyses / portable refactoring

- `SAM/00_Reference_Data_Audit.ipynb`: portable source resolver; plot-name crosswalk, class dictionary, geometry-repair QA and all 78 spatial associations; per-field completeness and age provenance.
- `SAM/01_Frozen_SAM1_Inference.ipynb`: **port of tested Crown/01 engine**, not a new inference design; same frozen baseline, plot-aware imagery paths, versioned outputs, resume/reproduction QC.
- `SAM/02_Crown_Detection_Validation.ipynb`: reuse Crown/02 matching, omission/commission, merge/split.
- `SAM/03_Ecological_Metrics.ipynb`: reuse Crown/00 definitions and reference-only structure predictors.
- `SAM/04_Successional_Gradient.ipynb`: reuse Crown/04 scale, crowding and aggregation logic; field BA/density, age classes and site effects.
- `SAM/05_Manuscript_Figures.ipynb`: consistent plots, provenance ledger, missingness and sensitivity reports.

## Critical checks before GPU inference

- Confirm every of the 78 plot footprints is covered by an appropriate RGB mosaic at valid resolution; inspect overlaps and mosaic/site identities.
- Validate seven crown class meanings with Nadine; category 5 (Troué, a hole) and 8 (Sol, ground) must not be evaluated as crowns; decide whether palms/bamboo etc represent individually delineated objects.
- Confirm *exhaustive* annotation within each plot, not just `annotated=True`, and assess why many polygons lie outside plotted footprints.
- Audit repair topology and explain large polygon-overlap differences; inspect one pilot from Baego and one from another forest, comparing against historical outputs where appropriate.
- Preserve exact code SHA, SAM1 checkpoint SHA, RNG/settings, acquisition imagery, CRS and postprocessing configuration.

**Principle:** first replicate, then extend. The aim is new ecological evidence from 78 plots, not more model variants.
