# Hi, I'm Kushal 👋

I'm a PhD student in Integrated Biology at the **University of Iowa**. I study the inner ear with single-nucleus RNA-seq, and I build the open-source tools that analysis needs.

## My journey

<p align="center">
  <img src="./assets/path.svg" width="100%" alt="Sylhet, Bangladesh; BSc Microbiology at Savitribai Phule Pune University; MSc Biochemistry at the University of Houston; PhD in Integrated Biology at the University of Iowa."/>
</p>

1. **Sylhet, Bangladesh.** This is where I grew up.
2. **Pune, India: BSc in Microbiology** at Savitribai Phule Pune University. Here I learned biology at the bench: cells, microbes, and how to run an experiment.
3. **Houston, Texas: MSc in Biochemistry** at the University of Houston. Here I started writing code to answer biological questions. My projects included graph neural networks for chemical reactions, transformers for predicting protein function, and multi-omics in cancer.
4. **Iowa City, Iowa: PhD in Integrated Biology** (now). I work in the Sung Lab, using single-nucleus RNA-seq to study the cochlea: the blood-labyrinth barrier and the immune cells of the inner ear.

My data kept raising the same problem. In a single-nucleus experiment, background ("ambient") RNA can make one cell type look like another, so I started building tools to deal with it. That's how **Decant** began, and it's why I contribute to the pipelines I use every day.

## What I'm working on

- 🧬 **Cochlear blood-labyrinth barrier atlas** (in preparation). This is a single-nucleus RNA-seq map of the inner ear.
- 🧹 **[Decant](https://github.com/kroy3/Decant)**. This R package models ambient RNA rather than just subtracting it. ([docs](https://decant.readthedocs.io/en/latest/))
- 🔧 **Open-source contributions** to single-cell tools: nf-core, Galaxy, scverse, and others.

## Projects

| Project | What it does |
|:--|:--|
| [Decant](https://github.com/kroy3/Decant) | Corrects ambient RNA contamination in single-cell and single-nucleus data (R) |
| [GeoShift](https://github.com/kroy3/GeoShift) | Pretrains a geometry-aware neural network so it can learn new molecules from little data ([paper](https://doi.org/10.1063/5.0317737)) |
| [ReactionForge](https://github.com/kroy3/ReactionForge) | Predicts chemical reaction yields and how confident each prediction is |

## Open-source contributions

19 merged pull requests across 8 projects (as of December 2026):

- **nf-core/scdownstream**: custom CellTypist models ([#384](https://github.com/nf-core/scdownstream/pull/384)), gene annotation ([#394](https://github.com/nf-core/scdownstream/pull/394)), sex prediction ([#423](https://github.com/nf-core/scdownstream/pull/423)), and gene regulatory networks ([#424](https://github.com/nf-core/scdownstream/pull/424))
- **nf-core/msproteomics**: one condition per sample in DIA-NN runs, with samplesheet conflicts caught at launch ([#37](https://github.com/nf-core/msproteomics/pull/37)), one MSstats subject per sample in DIA experimental designs ([#34](https://github.com/nf-core/msproteomics/pull/34)), MSstats comparisons against a reference condition ([#32](https://github.com/nf-core/msproteomics/pull/32)), and two fixes to the SDRF metadata the pipeline writes ([#30](https://github.com/nf-core/msproteomics/pull/30), [#31](https://github.com/nf-core/msproteomics/pull/31))
- **nf-core/modules** and **nf-core/test-datasets**: a corrected test for the fmhfunprofiler module ([#13959](https://github.com/nf-core/modules/pull/13959)) and the demo database it runs against ([#2414](https://github.com/nf-core/test-datasets/pull/2414))
- **galaxyproject/tools-iuc**: a new scDblFinder doublet-detection tool ([#8883](https://github.com/galaxyproject/tools-iuc/pull/8883)), plus fixes and options for SRA downloads, MultiQC, and IQ-TREE ([#8977](https://github.com/galaxyproject/tools-iuc/pull/8977), [#8975](https://github.com/galaxyproject/tools-iuc/pull/8975), [#8978](https://github.com/galaxyproject/tools-iuc/pull/8978))
- **scverse/scanpy**: a clearer error for missing genes ([#4497](https://github.com/scverse/scanpy/pull/4497)) and dendrograms that handle unused categories ([#4588](https://github.com/scverse/scanpy/pull/4588))
- **IGS/gEAR**: a single-nucleus RNA-seq dataset type ([#1363](https://github.com/IGS/gEAR/pull/1363))
- **Genentech/gReLU**: safer handling of TF-MoDISco ISM scores ([#213](https://github.com/Genentech/gReLU/pull/213))

## Publications (2026)

<details>
<summary><b>7 papers</b> (click to expand)</summary>
<br/>

- **Cross-Geometry Pretraining for Equivariant Neural Networks: Improving Molecular Property Prediction Under Computational Constraints.** *AIP Advances* 16(10), 105006. [doi](https://doi.org/10.1063/5.0317737) · [code](https://github.com/kroy3/GeoShift)
- **Leveraging Agentic AI in Human-Computer Co-Creation: Cognitive Barriers, Trust Dynamics, and the Directive-Delegation Spectrum.** *Design and Artificial Intelligence*, 100100. [doi](https://doi.org/10.1016/j.daai.2026.100100)
- **Protein Function Prediction with Pretrained Transformers: Performance, Pitfalls, and Practical Guidance.** *The EuroBiotech Journal*. [doi](https://doi.org/10.2478/ebtj-2026-0005)
- **Decoding Infection Through Multi-Omics: Deep Learning Architectures, Disease Applications, and Transmission Modeling.** *Decoding Infection and Transmission*, 100107. Review. [doi](https://doi.org/10.1016/j.dcit.2026.100107)
- **miRNA-mRNA Multi-omics Integration in Breast Cancer Staging.** *Advances in Biomarker Sciences and Technology* 9(1), 70-82. [doi](https://doi.org/10.1016/j.abst.2026.06.003)
- **ReactionForge: A Temporal Graph Network for Suzuki-Miyaura Cross-Coupling Yield Prediction.** *Int. J. Complexity in Applied Science and Technology*, forthcoming. [doi](https://doi.org/10.1504/IJCAST.2026.10079754) · [code](https://github.com/kroy3/ReactionForge)
- **Machine Learning Driven Catalyst Selection: Identifying Nickel's Advantage Over Palladium for Suzuki Miyaura Cross Coupling.** *Int. J. Complexity in Applied Science and Technology*, forthcoming. [doi](https://doi.org/10.1504/IJCAST.2026.10079563)

</details>

## Tools I use

**R** (Seurat, DESeq2, edgeR) · **Python** (Scanpy, PyTorch) · **Workflows** (Nextflow, nf-core, Galaxy, Snakemake) · **Compute** (HPC/SLURM, Docker, Conda)

## Get in touch

[ORCID](https://orcid.org/0000-0002-4664-7462) · [LinkedIn](https://linkedin.com/in/kroy3)
