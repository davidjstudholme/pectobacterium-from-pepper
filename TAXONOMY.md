# Genome-based taxonomy and species boundaries

[Repository overview](README.md) · [Article guide](PUBLICATION_GUIDE.md)

The article describes a taxonomically divergent lineage within the broader diversity historically assigned to *Pectobacterium brasiliense*. Taxonomic assignments depend on reference databases and species concepts.

| Evidence | Interpretation reported in the article |
| --- | --- |
| MLSA | *P. brasiliense* clade |
| ANI | Near the boundary of *P. brasiliense*, with closer similarity to proposed 'P. nicotianae' |
| TYGS (13 November 2026) | 'P. nicotianae' |
| GTDB-Tk 2.8.0 / R232 | *P. brasiliense* |

The proof reports ANI of 96.08–96.10% to the *P. brasiliense* type strain and 97.34–97.37% to the proposed 'P. nicotianae' type strain. It reports dDDH of 67.7% (confidence interval 64.7–70.6%) to the *P. brasiliense* type strain. The interval spans the conventional 70% boundary. These are reported historical results, not newly computed estimates.

## TYGS evidence

The [13 November 2026 TYGS job](https://tygs.dsmz.de/user_results/show?guid=eb7900a7-86af-419d-9f5e-d84f5eb742cc) classified all 14 submitted query labels as Pectobacterium nicotianae. The three study genomes had reported mutual dDDH values of 100%; rounded estimates do not establish nucleotide identity. The report provides d0, d4 and d6 estimates with confidence intervals; the article emphasizes d4. TYGS database labels do not independently establish nomenclatural standing.

According to the article's dated LPSN assessment (13 November 2026), 'P. nicotianae' was proposed but not validly published. This is a historical statement, not a current nomenclatural verification.

## GTDB release R232

Independent counting of the [retained classification summary](13_GTDB-Tk/gtdbtk_results_retry/gtdbtk.bac120.summary.tsv) reproduces the article totals:

| Species cluster | Genomes |
| --- | ---: |
| *P. brasiliense* | 196 |
| P. brasiliense_A | 23 |
| *P. jejuense* | 1 |
| Total | 220 |

![GTDB R232 classification counts](docs/figures/gtdb-r232-counts.svg)

**Figure 1.** Species-level assignments in the retained GTDB-Tk summary. The suffix _A is a GTDB provisional cluster label, not a formal species name. The outgroup accounts for the single *P. jejuense* record. The article notes that this release does not include the newly proposed 'P. nicotianae' as a separate entry.

## Interpretation of GTDB assignments

Supplementary Table S6 identifies skani v0.4.0 as the method for ANI and alignment fraction against GTDB representatives. All 220 assignments were obtained by ANI screening without phylogenetic placement. These estimates are distinct from the FastANI comparisons against nomenclatural type strains reported elsewhere in the article.

The classifications, ANI matrix and phylogenomic tree represent different forms of evidence; none alone resolves nomenclature or establishes phenotype.
