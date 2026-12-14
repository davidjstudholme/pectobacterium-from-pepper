# Comparative genomics of *Pectobacterium brasiliense* isolated from pepper in Serbia

This repository documents the bioinformatics methods, workflow and results associated with our research article:

**Genome sequences of soft-rot bacteria isolated from pepper in Serbia belonging to a divergent lineage of *Pectobacterium brasiliense***

Tatjana Popović Milovanović, Renata Iličić, Nenad Trkulja, Vojislav Trkulja, Aleksandra Jelušić, Nikola Đorđević and David J. Studholme.

Accepted for publication in *Microbial Genomics* on 30 November 2026 (article proof). DOI: [10.1099/mgen.0.001954](https://doi.org/10.1099/mgen.0.001954). Archived research resource: [10.5281/zenodo.25091597](https://doi.org/10.5281/zenodo.25091597).

## Background

In September 2023, bacterial soft rot was observed on pepper (*Capsicum annuum*) in Serbia. Five isolates (PP1–PP5) were characterised by pathogenicity tests, biochemical analyses and multilocus sequence analysis. Three representative isolates (PP1, PP2 and PP5) were selected for whole-genome sequencing.

Comparative genomics placed the isolates within a divergent lineage of *P. brasiliense*. The study also investigated variation in accessory gene content, including endoglucanase S and a putative integrative and conjugative element (ICE) with similarities to ICEKp7.

This repository provides a record of the computational analyses underlying the study, including commands, custom scripts, input lists, environment specifications and selected results.

## Scientific documentation

- [Article and supplementary material guide](PUBLICATION_GUIDE.md)
- [Genome-based taxonomy and TYGS interpretation](TAXONOMY.md)

## Overview of the analyses

```mermaid
flowchart TD
    A["Sequencing reads"] --> B["Read trimming and genome assembly"]
    B --> C["Study genomes"]
    D["Public genome assemblies and metadata"] --> E["Comparative genome dataset"]
    C --> E
    E --> F["Assembly quality assessment"]
    E --> G["Phylogenomics: PhaME / FastTree"]
    E --> H["Genome taxonomy: FastANI / GTDB-Tk"]
    E --> I["Comparative gene content"]
    I --> J["Endoglucanase S"]
    I --> K["ICE and yersiniabactin regions"]
```

## Repository organisation

The numbered directories reflect the development of the project rather than a strictly sequential pipeline.

### Genome acquisition, assembly and quality assessment

| Directory | Contents |
| --- | --- |
| [01_genomes](01_genomes) | Accession lists, NCBI Datasets download commands and a Perl script for creating informative genome filenames. |
| [02_ref](02_ref) | Acquisition of the reference genome used for PhaME. |
| [05_sequence_reads](05_sequence_reads) | Sequencing metadata. |
| [07_trimmed](07_trimmed) | Trim Galore commands and trimming reports; paired-end read trimming with a quality threshold of 30. |
| [08_unicycler](08_unicycler) | Unicycler assembly commands and retained assembly-related files. |
| [09_quast](09_quast) | QUAST commands and assembly quality results. |

### Phylogenomics and genome-based taxonomy

| Directory | Contents |
| --- | --- |
| [03_workdir](03_workdir) | PhaME input lists, working-directory commands and retained results. |
| [04_phame](04_phame) | PhaME configuration, execution commands and Conda package list. The configuration specifies reference assembly GCA_000754695.1, FastTree and a SNP filtering threshold of 0.6. |
| [11_all_Pectobacterium](11_all_Pectobacterium) | Broader genus-wide genome dataset, metadata and phylogenomic tree. |
| [12_fastani](12_fastani) | Pairwise ANI calculations, Conda environment specifications, ANI matrices, heatmaps, dendrogram and iTOL annotations. |
| [13_GTDB-Tk](13_GTDB-Tk) | GTDB-Tk v2.8.0 classification commands, results and iTOL annotation for database release R232. |
| [98_genomes_metadata](98_genomes_metadata) | Genome metadata and associated retrieval scripts. |

Digital DNA–DNA hybridisation (dDDH) was additionally investigated using the [Type (Strain) Genome Server (TYGS)](https://tygs.dsmz.de/). See the [study analysis report](https://tygs.dsmz.de/user_results/470502?guid=eb7900a7-86af-419d-9f5e-d84f5eb742cc).

### Comparative gene content and mobile genetic elements

| Directory | Contents |
| --- | --- |
| [14_endoglucanase_S](14_endoglucanase_S) | TBLASTN searches using protein MHG0286679.1, custom Python analysis and Clinker comparisons. |
| [15_ICEKp7](15_ICEKp7) | GenBank region extraction and Clinker comparisons with ICEKp7. |
| [16_ICE](16_ICE) | Comparative analysis of the putative ICE across multiple strains, including extracted genomic regions and Clinker output. |
| [17_yersiniabactin](17_yersiniabactin) | GenBank files, commands and Clinker output associated with the yersiniabactin comparison. |

## Selected results and reusable data

| Resource | File |
| --- | --- |
| Genus-wide phylogenomic tree (Newick) | [FastTree output](11_all_Pectobacterium/pectobacterium_project_fastree_all.fasttree) |
| Pairwise ANI matrix | [CSV](12_fastani/pectobacterium_ANI_matrix.csv) |
| ANI heatmap | [PDF](12_fastani/pectobacterium_ANI_heatmap.pdf) |
| ANI dendrogram | [PDF](12_fastani/pectobacterium_ANI_dendrogram.pdf) |
| GTDB-Tk tree annotation | [iTOL colour strip](13_GTDB-Tk/itol_gtdb_colorstrip.txt) |
| Genus-wide genome metadata | [TSV](11_all_Pectobacterium/genomes-metadata.tsv) |
| Additional genome metadata | [TSV](98_genomes_metadata/genomes-metadata.tsv) |
| ICEKp7 comparison | [Clinker HTML](15_ICEKp7/ICEKp7.all.clinker.html) |
| ICE comparison | [Clinker HTML](16_ICE/ICE.all.clinker.html) |
| Yersiniabactin comparison | [Clinker HTML](17_yersiniabactin/ICEKp7.all.clinker.html) |

The Clinker HTML files can be downloaded and opened in a web browser for interactive exploration.

## Principal software and resources

| Software or resource | Application |
| --- | --- |
| [NCBI Datasets](https://www.ncbi.nlm.nih.gov/datasets/) | Genome assembly acquisition |
| [Trim Galore](https://github.com/FelixKrueger/TrimGalore) | Sequencing read trimming |
| [Unicycler](https://github.com/rrwick/Unicycler) | Genome assembly |
| [QUAST](https://github.com/ablab/quast) | Assembly quality assessment |
| [PhaME](https://github.com/LANL-Bioinformatics/PhaME) | Whole-genome SNP-based phylogenomics |
| [FastTree](https://morgannprice.github.io/fasttree/) | Phylogenetic inference |
| [FastANI](https://github.com/ParBLiSS/FastANI) | Average nucleotide identity |
| [GTDB-Tk](https://github.com/Ecogenomics/GTDBTk) | Genome-based classification |
| [TYGS](https://tygs.dsmz.de/) | Genome-based taxonomy and dDDH |
| [BLAST](https://blast.ncbi.nlm.nih.gov/) | Sequence similarity searches |
| [Clinker](https://github.com/gamcil/clinker) | Comparative gene cluster visualisation |
| [iTOL](https://itol.embl.de/) | Phylogenetic tree visualisation and annotation |

## Reproducing the analyses

This repository is a record of the analyses undertaken during the project, rather than a fully automated end-to-end pipeline.

Start with the relevant directory and inspect its commands and input lists. Where available, Conda environment YAML files and package lists document the software environment. Some commands assume that input files have already been downloaded or linked, that Conda environments have been created, or that local paths have been configured.

Review commands before executing them: some contain machine-specific paths, download operations or file-removal commands. Large input datasets and computational intermediates may need to be obtained or regenerated separately.

The manuscript and supplementary information provide the scientific context and details of the analyses. Public genome databases and taxonomic classifications change over time; use the recorded assembly accessions, software versions and database releases when reproducing the original results.

## Data availability

### Whole-genome sequencing

The raw Illumina reads and draft genome assemblies for the three Serbian pepper isolates are available from NCBI under [BioProject PRJNA1423221](https://www.ncbi.nlm.nih.gov/bioproject/1423221). The BioProject also includes other isolates; the records relevant to this article are listed below.

| Isolate | GenBank assembly | BioSample | SRA run | WGS master accession |
| --- | --- | --- | --- | --- |
| PP1 | [GCA_055485595.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_055485595.1) | [SAMN55335832](https://www.ncbi.nlm.nih.gov/biosample/SAMN55335832) | [SRR37219468](https://www.ncbi.nlm.nih.gov/sra/SRR37219468) | [JBVFLC000000000](https://www.ncbi.nlm.nih.gov/nuccore/JBVFLC000000000) |
| PP2 | [GCA_055485575.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_055485575.1) | [SAMN55335833](https://www.ncbi.nlm.nih.gov/biosample/SAMN55335833) | [SRR37219467](https://www.ncbi.nlm.nih.gov/sra/SRR37219467) | [JBVFLB000000000](https://www.ncbi.nlm.nih.gov/nuccore/JBVFLB000000000) |
| PP5 | [GCA_055485555.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_055485555.1) | [SAMN55335834](https://www.ncbi.nlm.nih.gov/biosample/SAMN55335834) | [SRR37219466](https://www.ncbi.nlm.nih.gov/sra/SRR37219466) | [JBVFLA000000000](https://www.ncbi.nlm.nih.gov/nuccore/JBVFLA000000000) |

### Multilocus sequence analysis (MLSA)

Partial sequences of seven housekeeping genes from each of the five pepper isolates (PP1–PP5) were deposited in GenBank. The accession ranges below link to their first and last records.

| Gene | GenBank accession range |
| --- | --- |
| *icdA* | [PZ054272](https://www.ncbi.nlm.nih.gov/nuccore/PZ054272) – [PZ054276](https://www.ncbi.nlm.nih.gov/nuccore/PZ054276) |
| *proA* | [PZ054282](https://www.ncbi.nlm.nih.gov/nuccore/PZ054282) – [PZ054286](https://www.ncbi.nlm.nih.gov/nuccore/PZ054286) |
| *gapA* | [PZ054267](https://www.ncbi.nlm.nih.gov/nuccore/PZ054267) – [PZ054271](https://www.ncbi.nlm.nih.gov/nuccore/PZ054271) |
| *mdh* | [PZ054277](https://www.ncbi.nlm.nih.gov/nuccore/PZ054277) – [PZ054281](https://www.ncbi.nlm.nih.gov/nuccore/PZ054281) |
| *rpoS* | [PZ054287](https://www.ncbi.nlm.nih.gov/nuccore/PZ054287) – [PZ054291](https://www.ncbi.nlm.nih.gov/nuccore/PZ054291) |
| *dnaX* | [PZ054262](https://www.ncbi.nlm.nih.gov/nuccore/PZ054262) – [PZ054266](https://www.ncbi.nlm.nih.gov/nuccore/PZ054266) |
| *recA* | [PZ239163](https://www.ncbi.nlm.nih.gov/nuccore/PZ239163) – [PZ239167](https://www.ncbi.nlm.nih.gov/nuccore/PZ239167) |

### Comparative genome datasets

The manuscript's phylogenomic analysis included 220 genome assemblies: the three newly sequenced isolates, 216 additional *P. brasiliense* assemblies and the *P. jejuense* outgroup. The assemblies were downloaded on 10 November 2026. All 220 versioned accession identifiers have been reconciled against Supplementary Tables S5 and S6 and the retained GTDB-Tk summary; the four sets agree exactly. The full list is provided in Supplementary Table S5 of the article; comparative MLSA sequence accessions are listed in Supplementary Table S2.

- [Genome assembly accession list](01_genomes/assm_accs.txt)
- [Genome identifiers and strain names](01_genomes/genomes.txt)
- PhaME reference: *P. brasiliense* LMG 21371ᵀ ([GCA_000754695.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_000754695.1/)).
- Phylogenomic outgroup: *P. jejuense* type strain ([GCA_026800125.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_026800125.1/)).

## Citation

If you use these analyses, please cite the accompanying article by Popović Milovanović and colleagues in *Microbial Genomics*. Article DOI: [10.1099/mgen.0.001954](https://doi.org/10.1099/mgen.0.001954). Cite the archived research resource where appropriate: [10.5281/zenodo.25091597](https://doi.org/10.5281/zenodo.25091597).

## Contact

For questions about the computational analyses or repository contents, contact David J. Studholme or open a [GitHub issue](https://github.com/davidjstudholme/pectobacterium-from-pepper/issues).

---

[David J. Studholme](https://github.com/davidjstudholme) · [Research catalogue](https://github.com/davidjstudholme/davidjstudholme/blob/main/RESEARCH_CATALOGUE.md)
