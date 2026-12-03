<p align="center">
  <img src="assets/header.svg" width="100%" alt="Kushal Raj Roy, computational biologist and PhD student at the University of Iowa. I study the inner ear with single-nucleus RNA-seq and build the open-source tools that analysis needs."/>
</p>

<p align="center">
  <a href="https://linkedin.com/in/kroy3"><img src="assets/link-linkedin.svg" height="40" alt="LinkedIn"/></a>
  &nbsp;
  <a href="https://orcid.org/0000-0002-4664-7462"><img src="assets/link-orcid.svg" height="40" alt="ORCID 0000-0002-4664-7462"/></a>
  &nbsp;
  <a href="https://decant.readthedocs.io/en/latest/"><img src="assets/link-decant.svg" height="40" alt="Decant documentation"/></a>
</p>

<img src="assets/research.svg" width="100%" alt="Current work: a QC and analysis pipeline for single-nucleus RNA-seq of the cochlea, from tissue to nuclei, droplet capture, a QC'd count matrix, and cell types and immune states."/>

## Open source

<img src="assets/stats.svg" width="100%" alt="11 merged pull requests, 5 upstream projects, 1 Galaxy tool authored, 7 papers in 2026."/>

<p>
  <a href="https://github.com/nf-core/scdownstream/pulls?q=is%3Apr+author%3Akroy3"><img src="assets/pr-scdownstream.svg" width="49%" alt="nf-core/scdownstream: 4 merged PRs. Custom CellTypist models, gene annotation, sex-prediction QC, GRNBoost2 networks."/></a>
  <a href="https://github.com/galaxyproject/tools-iuc/pulls?q=is%3Apr+author%3Akroy3"><img src="assets/pr-tools-iuc.svg" width="49%" alt="galaxyproject/tools-iuc: 4 merged PRs. Authored the scDblFinder tool, SRA timeout fix, MultiQC with Qualimap, IQ-TREE dating options."/></a>
  <a href="https://github.com/scverse/scanpy/pull/4497"><img src="assets/pr-scanpy.svg" width="49%" alt="scverse/scanpy: 1 merged PR. Clear error for missing ranked genes."/></a>
  <a href="https://github.com/IGS/gEAR/pull/1363"><img src="assets/pr-gear.svg" width="49%" alt="IGS/gEAR: 1 merged PR. snRNA-seq dataset type."/></a>
  <a href="https://github.com/Genentech/gReLU/pull/213"><img src="assets/pr-grelu.svg" width="49%" alt="Genentech/gReLU: 1 merged PR. ISM attributions for zero or negative predictions."/></a>
  <a href="https://github.com/Genentech/phase1b/pull/157"><img src="assets/pr-phase1b.svg" width="49%" alt="Genentech/phase1b: 1 PR in review. Futility stopping-rule fix."/></a>
</p>

<details>
<summary><b>Every pull request</b></summary>
<br/>

| Project | Pull request |
|---|---|
| nf-core/scdownstream | [#384](https://github.com/nf-core/scdownstream/pull/384) custom CellTypist model files (local path or URL) |
| | [#394](https://github.com/nf-core/scdownstream/pull/394) optional gene annotation step: biotype and chromosome from a GTF or MyGene.info (closes [#173](https://github.com/nf-core/scdownstream/issues/173)) |
| | [#423](https://github.com/nf-core/scdownstream/pull/423) optional per-sample sex prediction from chrY and XIST counts (closes [#171](https://github.com/nf-core/scdownstream/issues/171)) |
| | [#424](https://github.com/nf-core/scdownstream/pull/424) optional GRNBoost2 gene regulatory networks per cluster or group (closes [#119](https://github.com/nf-core/scdownstream/issues/119)) |
| galaxyproject/tools-iuc | [#8883](https://github.com/galaxyproject/tools-iuc/pull/8883) new scDblFinder tool for single-cell doublet detection |
| | [#8977](https://github.com/galaxyproject/tools-iuc/pull/8977) fixed a 1-second HTTP read timeout that could fail SRA downloads |
| | [#8975](https://github.com/galaxyproject/tools-iuc/pull/8975) MultiQC stages Qualimap RNA-seq output and pairs files by sample |
| | [#8978](https://github.com/galaxyproject/tools-iuc/pull/8978) LSD2 molecular-dating options in the IQ-TREE wrapper |
| scverse/scanpy | [#4497](https://github.com/scverse/scanpy/pull/4497) `filter_rank_genes_groups` raises a clear error for missing genes (fixes [#1487](https://github.com/scverse/scanpy/issues/1487)) |
| IGS/gEAR | [#1363](https://github.com/IGS/gEAR/pull/1363) single-nucleus RNA-seq dataset type |
| Genentech/gReLU | [#213](https://github.com/Genentech/gReLU/pull/213) TF-MoDISco ISM handles zero or negative predictions, opt-in `ism_compare_func` (addresses [#80](https://github.com/Genentech/gReLU/issues/80)) |
| Genentech/phase1b | [#157](https://github.com/Genentech/phase1b/pull/157) *in review:* futility stopping rule in the vignette now matches `ocPostprob()` (closes [#151](https://github.com/Genentech/phase1b/issues/151)) |

</details>

## Software

<a href="https://github.com/kroy3/Decant"><img src="assets/decant.svg" width="100%" alt="Decant: an experimental R package for ambient RNA decontamination in scRNA-seq and snRNA-seq, with a differential expression test that models ambient RNA instead of subtracting it."/></a>

<p>
  <a href="https://github.com/kroy3/GeoShift"><img src="assets/proj-geoshift.svg" width="49%" alt="GeoShift: Python package for cross-geometry pretraining of E(3)-equivariant graph networks. Code for the AIP Advances 2026 paper."/></a>
  <a href="https://github.com/kroy3/ReactionForge"><img src="assets/proj-reactionforge.svg" width="49%" alt="ReactionForge: graph neural network for Suzuki-Miyaura yield prediction with calibrated uncertainty. R squared 0.835 on 1,728 held-out reactions."/></a>
</p>

## Publications

<a href="https://doi.org/10.1016/j.dcit.2026.100107"><img src="assets/pub-dcit.svg" width="100%" alt="Latest: Decoding Infection Through Multi-Omics: Deep Learning Architectures, Disease Applications, and Transmission Modeling. Decoding Infection and Transmission, 2026. Review."/></a>

<p>
  <a href="https://doi.org/10.1063/5.0317737"><img src="assets/pub-geoshift.svg" width="49%" alt="Cross-Geometry Pretraining for Equivariant Neural Networks. AIP Advances, 2026."/></a>
  <a href="https://doi.org/10.1016/j.daai.2026.100100"><img src="assets/pub-agentic.svg" width="49%" alt="Leveraging Agentic AI in Human-Computer Co-Creation. Design and Artificial Intelligence, 2026."/></a>
  <a href="https://doi.org/10.2478/ebtj-2026-0005"><img src="assets/pub-protein.svg" width="49%" alt="Protein Function Prediction with Pretrained Transformers. Eurobiotech Journal, 2026."/></a>
  <a href="https://doi.org/10.1016/j.abst.2026.06.003"><img src="assets/pub-mirna.svg" width="49%" alt="miRNA-mRNA Multi-omics Integration in Breast Cancer Staging. Advances in Biomarker Sciences and Technology 9(1)."/></a>
  <a href="https://doi.org/10.1504/IJCAST.2026.10079754"><img src="assets/pub-reactionforge.svg" width="49%" alt="ReactionForge: A Temporal Graph Network for Suzuki-Miyaura Yield Prediction. IJCAST, 2026, forthcoming."/></a>
  <a href="https://doi.org/10.1504/IJCAST.2026.10079563"><img src="assets/pub-nipd.svg" width="49%" alt="Machine Learning Driven Catalyst Selection: Nickel's Advantage Over Palladium. IJCAST, 2026, forthcoming."/></a>
</p>

<details>
<summary><b>Full citations</b></summary>
<br/>

- **Decoding Infection Through Multi-Omics: Deep Learning Architectures, Disease Applications, and Transmission Modeling.** *Decoding Infection and Transmission*, 100107, 2026. Review. [10.1016/j.dcit.2026.100107](https://doi.org/10.1016/j.dcit.2026.100107)
- **Cross-Geometry Pretraining for Equivariant Neural Networks: Improving Molecular Property Prediction Under Computational Constraints.** *AIP Advances* 16(10), 105006, 2026. [10.1063/5.0317737](https://doi.org/10.1063/5.0317737) · [code](https://github.com/kroy3/GeoShift)
- **Leveraging Agentic AI in Human-Computer Co-Creation: Cognitive Barriers, Trust Dynamics, and the Directive-Delegation Spectrum.** *Design and Artificial Intelligence*, 100100, 2026. [10.1016/j.daai.2026.100100](https://doi.org/10.1016/j.daai.2026.100100)
- **Protein Function Prediction with Pretrained Transformers: Performance, Pitfalls, and Practical Guidance.** *Eurobiotech Journal*, 2026. [10.2478/ebtj-2026-0005](https://doi.org/10.2478/ebtj-2026-0005)
- **miRNA-mRNA Multi-omics Integration in Breast Cancer Staging.** *Advances in Biomarker Sciences and Technology* 9(1), 70-82. [10.1016/j.abst.2026.06.003](https://doi.org/10.1016/j.abst.2026.06.003)
- **ReactionForge: A Temporal Graph Network for Suzuki-Miyaura Cross-Coupling Yield Prediction.** *International Journal of Complexity in Applied Science and Technology*, 2026, forthcoming. [10.1504/IJCAST.2026.10079754](https://doi.org/10.1504/IJCAST.2026.10079754) · [code](https://github.com/kroy3/ReactionForge)
- **Machine Learning Driven Catalyst Selection: Identifying Nickel's Advantage Over Palladium for Suzuki Miyaura Cross Coupling.** *International Journal of Complexity in Applied Science and Technology*, 2026, forthcoming. [10.1504/IJCAST.2026.10079563](https://doi.org/10.1504/IJCAST.2026.10079563)

Full record on [ORCID](https://orcid.org/0000-0002-4664-7462).

</details>

## Toolbox

<img src="assets/toolbox.svg" width="100%" alt="Toolbox. Languages: Python, R, Bash, SQL. Single-cell: Seurat, Scanpy, edgeR, DESeq2, STAR. Workflows: Nextflow and nf-core, Snakemake, Galaxy, Docker, Conda, SLURM. Deep learning: PyTorch, PyTorch Geometric, scikit-learn, Hugging Face Transformers. Proteomics: Waters UPLC-QDa, MassLynx, MaxQuant, STRING, Cytoscape. Structure: PyMOL, AlphaFold2. Data and infrastructure: Pandas, NumPy, Matplotlib, Plotly, Jupyter, Git, GitHub Actions, AWS."/>

## Path

<img src="assets/path.svg" width="100%" alt="Sylhet, Bangladesh; BSc Microbiology at Savitribai Phule Pune University; MSc Biochemistry at the University of Houston; PhD in Integrated Biology at the University of Iowa."/>

<p align="center"><sub>Outside the lab: guitar, science documentaries, and the history of molecular biology.</sub></p>
