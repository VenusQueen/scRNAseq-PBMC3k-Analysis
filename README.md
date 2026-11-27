# Single-Cell RNA-seq Analysis of Human PBMCs

A reproducible exploratory analysis of the public **10x Genomics PBMC 3k** dataset in Python using **Scanpy**. The notebook demonstrates foundational single-cell RNA-seq preprocessing, clustering, and preliminary immune-cell annotation.

## Research question

Can a standard single-cell RNA-seq workflow distinguish broad immune-cell populations in peripheral blood mononuclear cells (PBMCs) using their gene-expression profiles?

## Analysis workflow

1. Load the public PBMC 3k dataset through `scanpy.datasets.pbmc3k()`.
2. Calculate quality-control metrics: detected genes, total counts, and mitochondrial transcript percentage.
3. Filter low-quality cells and low-prevalence genes; the notebook uses `min_genes=200`, `min_cells=3`, mitochondrial percentage <5%, and detected genes <2,500.
4. Normalize to 10,000 counts per cell and log-transform.
5. Identify highly variable genes, scale, and perform PCA.
6. Construct a nearest-neighbor graph and visualize cells with UMAP.
7. Cluster cells using the Leiden algorithm (`resolution=0.5`).
8. Identify candidate cluster markers using the Wilcoxon method and apply an initial manual cell-type mapping.
9. Export an AnnData object to `pbmc3k.h5ad` when the notebook is executed.

## Notebook

**[Open the analysis notebook](scRNAseq_PBMC3k_Tasnim.ipynb)**

The notebook includes code, visualizations, and an accompanying draft report.

## Running the analysis

Use Python 3 in Jupyter Notebook or JupyterLab. Install the packages required by the notebook:

```bash
python -m pip install scanpy leidenalg igraph jupyter
```

Open `scRNAseq_PBMC3k_Tasnim.ipynb` and execute cells in order. The workflow calls `scanpy.datasets.pbmc3k()`, which may download a public dataset on first use. An internet connection and sufficient memory/disk space may therefore be needed.

**Reproducibility note:** This repository does not yet pin dependency versions or include an automated test. The notebook also contains an additional download command for a 10x file that is not used by the subsequent `scanpy.datasets.pbmc3k()` loading step.

## Interpretation and limitations

This is an educational/exploratory analysis of a public human immune-cell dataset, **not a clinical diagnostic model or a new biological discovery**. Cluster-to-cell-type assignments are preliminary: the code maps only clusters `0`–`4`, while the accompanying draft discusses additional populations. Those additional labels should not be treated as fully implemented or validated by this notebook. Cluster IDs and marker profiles can vary with software versions and analysis choices.

The current notebook does **not** implement PAGA trajectory inference or RNA velocity analysis. These are potential future extensions, not completed analyses.

## Author

Tasnim Ansari  
M.S. Bioinformatics & Computational Biology, University of Maryland  
[GitHub profile](https://github.com/VenusQueen)
