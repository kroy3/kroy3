# Kushal Raj Roy

I am a **computational biologist** and a PhD student in the iBio program at the University of Iowa, where I study the cochlea using single-nucleus RNA-seq. I also founded **Genoproteomics**, a precision medicine venture that brings together multi-omics, structural biology, and AI.

I build analysis methods for single-cell and multi-omics data, and I contribute to open-source bioinformatics tools. Open science, reproducible research, and mentorship matter to me.

[LinkedIn](https://linkedin.com/in/kroy3) · [ORCID](https://orcid.org/0000-0002-4664-7462)

<br clear="right" />

---

## Currently

- Developing a QC and analysis pipeline for **single-nucleus RNA-seq in cochlear immunology**, characterizing cell-type-specific transcriptional response and immune cell populations in the inner ear.
<p align="center"><img src="cochlear_snrna_sketch.png" width="420" alt="Multi-omics integration: layered molecular data converging through a graph network into clustered embeddings"/></p>

---

## Open-source contributions

| Merged pull requests | Upstream projects | Tools authored | Packages maintained |
|:---:|:---:|:---:|:---:|
| **11** | **5** | **1** | **2** |

| Project | Contribution |
|---|---|
| [scverse/scanpy](https://github.com/scverse/scanpy) | Made `sc.tl.filter_rank_genes_groups` **raise a clear error when ranked genes are missing from `adata`** ([#4497](https://github.com/scverse/scanpy/pull/4497), fixes [#1487](https://github.com/scverse/scanpy/issues/1487)) |
| [nf-core/scdownstream](https://github.com/nf-core/scdownstream) | Added support for **custom CellTypist model files** (local paths or URLs) in the `--celltypist_model` parameter of the single-cell downstream analysis pipeline ([#384](https://github.com/nf-core/scdownstream/pull/384)); added an optional **gene annotation step** that adds biotype and chromosome to the final AnnData, from a GTF or MyGene.info ([#394](https://github.com/nf-core/scdownstream/pull/394), closes [#173](https://github.com/nf-core/scdownstream/issues/173)); added an optional **per-sample sex prediction** QC step from chrY and XIST counts ([#423](https://github.com/nf-core/scdownstream/pull/423), closes [#171](https://github.com/nf-core/scdownstream/issues/171)); added optional **GRNBoost2 gene regulatory network inference** per cluster or group, written to the final AnnData ([#424](https://github.com/nf-core/scdownstream/pull/424), closes [#119](https://github.com/nf-core/scdownstream/issues/119)) |
| [galaxyproject/tools-iuc](https://github.com/galaxyproject/tools-iuc) | Author of the **scDblFinder** Galaxy tool for doublet detection in single-cell RNA-seq ([#8883](https://github.com/galaxyproject/tools-iuc/pull/8883)); fixed a **1-second HTTP read timeout** in the sra-tools wrappers that could make SRA downloads fail ([#8977](https://github.com/galaxyproject/tools-iuc/pull/8977)); made the MultiQC wrapper **stage Qualimap RNA-seq output and pair Qualimap files by sample** ([#8975](https://github.com/galaxyproject/tools-iuc/pull/8975)); exposed **LSD2 molecular-dating options** (`--date-tip`, `--date-ci`, and others) in the IQ-TREE wrapper for both date sources ([#8978](https://github.com/galaxyproject/tools-iuc/pull/8978)) |
| [IGS/gEAR](https://github.com/IGS/gEAR) | Added a **single-nucleus RNA-seq dataset type** to the gEAR gene expression portal ([#1363](https://github.com/IGS/gEAR/pull/1363)) |
| [Genentech/gReLU](https://github.com/Genentech/gReLU) | Made TF-MoDISco ISM attributions **handle zero or negative model predictions**, with an opt-in `ism_compare_func` and a clear error instead of NaNs ([#213](https://github.com/Genentech/gReLU/pull/213), addresses [#80](https://github.com/Genentech/gReLU/issues/80)) |

**In review**

- [Genentech/phase1b](https://github.com/Genentech/phase1b): corrected the **futility stopping rule** in the posterior probability design vignette to match `ocPostprob()` ([#157](https://github.com/Genentech/phase1b/pull/157), closes [#151](https://github.com/Genentech/phase1b/issues/151))

---

## Software

| | |
|---|---|
| **[Decant](https://github.com/kroy3/Decant)** | R package for ambient RNA decontamination and contamination-aware differential expression in scRNA-seq and snRNA-seq. In development; results so far are on simulated data. |
| **[GeoShift](https://github.com/kroy3/GeoShift)** | Python package for cross-geometry pretraining of E(3)-equivariant graph neural networks. Code for the *AIP Advances* paper below. |

---

## Education

| | |
|---|---|
| **University of Iowa** | PhD in progress, Integrated Biology (iBio) |
| **University of Houston** | MSc, Biochemistry |
| **Savitribai Phule Pune University** | BSc, Microbiology |

---

## Publications

**Peer-reviewed journal articles**

- **Cross-Geometry Pretraining for Equivariant Neural Networks: Improving Molecular Property Prediction Under Computational Constraints.**
  *AIP Advances* 16(10), 105006, 2026. [10.1063/5.0317737](https://doi.org/10.1063/5.0317737) · [Code](https://github.com/kroy3/GeoShift)

- **Leveraging Agentic AI in Human-Computer Co-Creation: Cognitive Barriers, Trust Dynamics, and the Directive-Delegation Spectrum.**
  *Design and Artificial Intelligence*, 100100, 2026. [10.1016/j.daai.2026.100100](https://doi.org/10.1016/j.daai.2026.100100)

- **Protein Function Prediction with Pretrained Transformers: Performance, Pitfalls, and Practical Guidance.**
  *Eurobiotech Journal*, 2026. [10.2478/ebtj-2026-0005](https://doi.org/10.2478/ebtj-2026-0005) · Scopus-indexed

- **miRNA-mRNA Multi-omics Integration in Breast Cancer Staging.**
  *Advances in Biomarker Sciences and Technology* 9(1), 70-82. [10.1016/j.abst.2026.06.003](https://doi.org/10.1016/j.abst.2026.06.003)

- **ReactionForge: A Temporal Graph Network for Suzuki-Miyaura Cross-Coupling Yield Prediction.**
  *International Journal of Complexity in Applied Science and Technology* (Inderscience), 2026, forthcoming. [10.1504/IJCAST.2026.10079754](https://doi.org/10.1504/IJCAST.2026.10079754) · [Code](https://github.com/kroy3/ReactionForge)

- **Machine Learning Driven Catalyst Selection: Identifying Nickel's Advantage Over Palladium for Suzuki Miyaura Cross Coupling.**
  *International Journal of Complexity in Applied Science and Technology* (Inderscience), 2026, forthcoming. [10.1504/IJCAST.2026.10079563](https://doi.org/10.1504/IJCAST.2026.10079563)

Full record: [ORCID 0000-0002-4664-7462](https://orcid.org/0000-0002-4664-7462)

---

## Tools

| | |
|---|---|
| **Languages** | Python · R · Bash · SQL |
| **ML / Deep learning** | PyTorch · PyTorch Geometric · scikit-learn · HuggingFace Transformers |
| **Single-cell & genomics** | Seurat · Scanpy · edgeR · DESeq2 · STAR · Snakemake · Nextflow / nf-core · Galaxy (planemo) |
| **Omics & proteomics** | Waters UPLC-QDa · MassLynx · MaxQuant · STRING · Cytoscape |
| **Data science** | Pandas · NumPy · Matplotlib · Seaborn · Plotly · Jupyter |
| **Infrastructure** | Git · Docker · GitHub Actions · Conda · SLURM · AWS (S3/EC2) |
| **Structural biology** | PyMOL · AlphaFold2 |

---

## Outside the lab

Playing guitar, science documentaries, the history of molecular biology, and creative visual projects. Originally from Bangladesh, currently in Iowa City, IA.

---

<p align="left"><img src="https://github-readme-stats.vercel.app/api?username=kroy3&show_icons=true&theme=default&hide_border=true" alt="GitHub stats" /></p>
