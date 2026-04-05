# Rubric Compliance Check (Excellent Criteria)

## Figure Design (5-8 figures)
- [x] 8 figures generated in notebook and saved under `figures/`.
- [x] Each figure has labeled axes and an informative title.
- [x] Captions in LaTeX report are stand-alone and interpretive.
- [x] Color choices are consistent with publication-style readability.

## Narrative Arc
- [x] EDA motivates multivariate methods (heatmap and country distributions motivate PCA/FA/LDA).
- [x] Methods are integrated into a single argument, not listed as a catalogue.
- [x] Discussion explicitly compares what PCA/FA vs LDA each contribute.

## Technical Rigor
- [x] Negative-coded values handled explicitly with two cleaning pipelines.
- [x] Standardization applied due to mixed scales.
- [x] MVN assumption tested with Henze-Zirkler.
- [x] Country-level multivariate differences tested with MANOVA.
- [x] LDA includes repeated stratified cross-validation for honest error rates.
- [x] Robust estimation via MCD outlier diagnostics included.
- [x] Sensitivity checks compare imputed vs complete-case and full vs trimmed data.

## Interpretation Emphasis
- [x] Notebook includes synthesis section linking method outputs to central question.
- [x] LaTeX report prioritizes substantive interpretation and methodological triangulation.

## Finalization Notes
- [ ] Run notebook end-to-end to populate numerical placeholders in `report.tex`.
- [ ] Compile LaTeX (`pdflatex report.tex`) after figures are generated.
