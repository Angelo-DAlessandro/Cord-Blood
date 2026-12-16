# Cord Blood RBC Multi-Omics Atlas

[Open the interactive atlas](https://angelo-dalessandro.github.io/Cord-Blood/) · [Download the standalone HTML](https://raw.githubusercontent.com/Angelo-DAlessandro/Cord-Blood/main/index.html)

**Supplementary File 3 · Version 1.0.0**  
Pellegrino C, Dussiot M, et al. *Integrated multi-omics and cellular phenotyping reveal a rapid and distinct storage lesion in cord blood-derived red blood cells.*

## Explore the study

Eight cord blood red cell units were sampled on days 2, 7, 14 and 21 of refrigerated storage. The 32 observations are repeated measurements from eight units. This atlas covers red cell pellets and matched functional measurements. Supernatants and adult comparator data are outside its scope.

1. Open **Feature studio** and search for hypoxanthine. Follow each unit across all four days.
2. In **Differential atlas**, compare day 21 with day 2. Select a point to view its trajectory.
3. In **Correlation lab**, select hypoxanthine as the anchor and Functional as the target. Compare the pooled association with hemolysis against the association between within-unit changes. Select day 21 as the late day for the latter comparison.
4. Use **QC & methods** to interpret missing values, transformations and multiple testing. The camera icon exports SVG. CSV buttons export data and statistics.

## Coverage

| Layer | Features |
| --- | ---: |
| Metabolomics | 142 |
| Lipidomics | 311 |
| Oxylipins | 15 |
| Proteomics | 1,141 |
| Exploratory peptidomics | 13,165 |
| Functional measurements | 16 |
| Total | 14,790 |

Small molecules combines the first three layers. All omics adds proteins. Peptides and functional measurements are separately selectable. Counts include related measurements at different molecular levels.

## Interpretation and provenance

Unit codes are local to this atlas. The public edition removes laboratory identifiers, batch labels and two sample-tracking columns from the peptide layer. Peptide PCA and PLS-DA scores were recomputed after this correction. Paired statistics use positive pairs and adjust for multiple testing within the selected layer. Adjusted ranks do not fully account for serial dependence. Correlations are exploratory, and PLS-DA separation does not establish predictive performance.

The HTML contains the measurements and analysis code. Download index.html and open it in a current desktop browser for offline use. No application server or installation is needed.

## Citation and contact

Cite the accompanying study and report the atlas version, layer, contrast, filters and association model used. For questions contact [Angelo D’Alessandro](mailto:angelo.dalessandro@cuanschutz.edu) or [Pascal Amireault](mailto:pascal.amireault@inserm.fr).

Plotly.js 3.3.1 is bundled under the MIT license. See [third-party notice](NOTICE.txt).
