# Spleen ageing: single-cell analys of Tabula Muris Senis regarding cell type changes during ageing

This project takes spleen single cell data from the Tabula Muris Senis single cell transcriptomic atlas (an atlas spanning Mus musculus lifespan (1-30 months)), and investigates how ageing affects cell type subsets.

I took on the project to develop my understanding of single cell transcriptomic workflows as well as providing an opportunity to use Python/Pandas, which I have been teaching myself over the last 2 months or so.


## Question
How does mouse spleen cell composition and gene expression change with age?

## Data
- **Dataset:** Tabula Muris Senis, spleen, droplet (10x Genomics) single-cell RNA-seq, with the authors' cell type annotations (file: `tabula-muris-senis-droplet-processed-official-annotations-Spleen.h5ad`)
- **Size:** 35,718 cells from 13 mice aged 1, 3, 18, 21, 24 and 30 months (young: 1-3m, 3 mice; middle: 18-21m, 4 mice; old: 24-30m, 6 mice)
- **Download:** figshare, https://doi.org/10.6084/m9.figshare.8273102.v2 (place the file in `data/`; it is not included in this repo because of its size)
- **Citation:** Tabula Muris Consortium (2020). A single-cell transcriptomic atlas characterizes ageing tissues in the mouse. Nature 583, 590-595.

## Approach
1. Setup and data loading
2. Quality control
3. Doublet removal, normalisation and PCA
4. Clustering: choosing PCs and resolution
5. Cell type composition with age
6. T/NKT robustness check
7. Interferon (ISG) and inflammation scores
8. Pseudobulk differential expression (old vs young)
9. Sex-gene check
10. Extension: B cell subclusters and age
11. Save results


## Key findings
A couple of interesting findings:

- **B cells shift towards an age-enriched state**

  ![B cell clusters by age](figures/umap_bcells_leiden.png)

  ![B cell cluster proportions per mouse, young vs old](figures/bcell_clusters_young_vs_old.png)

  - A B cell subcluster (subcluster 5) with partial age-associated B cell features rises from 1% of B cells in young mice to 9-31% in old mice
  - Follicular and transitional B cells decline in old mice

- **Spleen composition changes with age** (exploratory)

  ![Cell type composition, young vs old](figures/composition_young_vs_old.png)

  - T cells fall from 21.4% to 7.8% and plasma cells rise from 0.3% to 4.0%, consistent across mice (p = 0.024). After correcting for 10 tests (Benjamini-Hochberg) neither is significant (padj = 0.119)

- **Old T cells show a modest interferon signature** (exploratory)

  ![ISG scores, young vs old](figures/isg_score_young_vs_old.png)

  - Using the Hallmark IFN-α gene set, old T cells had 8 ISGs significantly up and 1 down, a higher proportion than for all genes (~9% vs ~3%). No formal enrichment test was done, numbers were small, and age is confounded with sex and mouse


## Limitations

**Study design**
- Small sample size: 3 young vs 6 old mice, so the lowest possible p-value is 0.024 and no composition result survives multiple-testing correction. All findings are exploratory.

- Age is confounded with sex and mouse: all old mice are male and all middle-aged mice are female, so age and sex effects cannot be fully separated.

- Each mouse was processed as its own sample, so mouse-to-mouse batch effects are mixed with real biological differences between ages. In B cells, cells first separated by mouse and sex (first image), so I corrected for this using Harmony (second image).

  ![B cells before Harmony](figures/umap_bcells_age_mouse_sex.png)

  ![B cells after Harmony](figures/umap_bcells_harmony.png)

**Data and labels**
- Cell type labels come from the original authors. Only the 3-month-old cells were expert-annotated; labels for other ages were transferred from them, so age-specific cell states may be mislabelled.

- T and NKT cells are hard to separate transcriptionally, and merging them weakened the T cell decline, so part of that result may reflect mixed labelling.

  ![T cell and NKT cell proportions, young vs old](figures/composition_young_vs_old.png)

- No mitochondrial genes are in the processed file, so mitochondrial QC (a standard check for damaged cells) could not be done.

**Methods**
- QC thresholds affect results: stricter filters removed many erythroid cells and more cells from old mice, and the number of DE genes in proerythroblasts changed a lot with the threshold.

  ![Genes and counts per cell by age](figures/violin_qc_by_age.png)

- Harmony batch correction was done by mouse, which is confounded with age and sex, so it may have removed some real age or sex differences.

- Two old mice contribute few B cells (30-M-2: 28; 30-M-3: 349), so their B cell cluster proportions are less reliable.

- Pseudobulk DE compares whole cell types, so some "age-related genes" may reflect shifts in subtype composition (as seen for B cell subcluster 5) rather than changes within cells.

- B cell subcluster identities are based on marker genes only. Protein-level validation would enhance the validity of claims seen (through techniques such as flow cytometry).


## Repository structure
- `notebooks/02_explore_workflow.ipynb`: main analysis
- `figures/`: all plots generated by the notebook
- `results/`: composition statistics, per-mouse scores and differential expression tables (CSV)
- `genesets/`: MSigDB Hallmark Interferon Alpha Response gene set (mouse)

## How to run
1. Create the environment: `conda env create -f environment.yml`
2. Download the data into `data/`
3. Run the notebook from top to bottom

