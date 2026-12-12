# Article and supplementary material guide

[Repository overview](README.md) · [Taxonomic interpretation](TAXONOMY.md)

Popović Milovanović T, Iličić R, Trkulja N, Trkulja V, Jelušić A, Đorđević N and Studholme DJ (2026). Genome sequences of soft-rot bacteria isolated from pepper in Serbia belonging to a divergent lineage of *Pectobacterium brasiliense*. *Microbial Genomics*. https://doi.org/10.1099/mgen.0.001954.

Accepted 30 November 2026, as recorded in the supplied article proof. The online publication date is not independently verified here. The archived research resource is identified in the proof as https://doi.org/10.5281/zenodo.25091597. The live repository may evolve independently of that archive.

## Study scope

Five isolates (PP1–PP5) were characterized; three (PP1, PP2, PP5) were genome sequenced. The study documents a divergent lineage near the species boundary and discusses accessory-genome variation. See the article for the scientific results. Sampling was restricted to one field and a limited period; only three isolates were genome sequenced. The observations do not establish national prevalence, host specificity or temporal population structure. Draft assembly limitations and lack of functional validation constrain interpretation of accessory-genome observations.

## Data and supplementary material

The [main README](README.md#data-availability) lists the study sequence deposits. The proof confirms BioProject PRJNA1423221 and the three assembly/SRA pairs. Supplementary materials provide:

| Item | Content / related repository resource |
| --- | --- |
| S1 | MLSA laboratory methods, available with the article |
| S2 | Comparative MLSA sequence metadata |
| S3 | Biochemical characterization results |
| S4 | MLSA sequence similarity results |
| S5 | 220 genome assembly records; [accession list](01_genomes/assm_accs.txt), [label mapping](01_genomes/genomes.txt) |
| S6 | Genome taxonomy; [GTDB-Tk summary](13_GTDB-Tk/gtdbtk_results_retry/gtdbtk.bac120.summary.tsv) |
| Fig. S1 | Biochemical characterization |
| Fig. S2 | MLSA tree |
| Fig. S3 | ANI heatmap; [retained PDF](12_fastani/pectobacterium_ANI_heatmap.pdf) |
| Fig. S4 | Expanded phylogenomic and taxonomic placement; [taxonomic interpretation](TAXONOMY.md) |

Accession-level reconciliation on 12 December 2026 confirmed exact equality of the four sets of 220 versioned GenBank assembly identifiers in Supplementary Tables S5 and S6, the retained accession list and the GTDB-Tk classification summary. This verifies membership, not every metadata field or numerical result. Links identify relevant retained records, not a claim of byte identity with the final typeset figures or supplementary tables. The article proof, supplementary PDF and TYGS report are not duplicated here.

## Phylogenomic dataset

The proof describes the dataset downloaded 10 November 2026: three study genomes, 216 additional assemblies selected according to contemporary NCBI metadata, and one outgroup. See the [retained species-focused tree](03_workdir/results/trees/pectobacterium_brasiliense_fastree_all.fasttree). This is distinct from the [genus-wide tree](11_all_Pectobacterium/pectobacterium_project_fastree_all.fasttree).

The article notes that recombination was not explicitly masked, and the ANI dendrogram is similarity-based clustering rather than a phylogeny. These distinctions should be preserved when interpreting the figures.
