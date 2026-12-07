<p align="center">
  <img src="./assets/hero-hud.svg" width="100%" alt="000-00 // KUSHAL RAJ ROY. Computational biology, single-cell genomics, geometric AI. PhD student in Integrated Biology, University of Iowa."/>
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=15&duration=2600&pause=1100&color=00F5D4&background=050505&center=true&vCenter=true&width=760&height=34&lines=%24+001+%2F%2F+ambient+RNA+modelled%2C+not+subtracted;%24+002+%2F%2F+0.891+ambient+removal+on+held-out+mixtures;%24+003+%2F%2F+E%283%29-equivariant+transfer+from+50+conformations;%24+004+%2F%2F+R%C2%B2+0.835+on+1%2C728+held-out+reactions;%24+005+%2F%2F+cochlear+BLB+atlas%3A+in+preparation" alt="Terminal readout: ambient RNA modelled, not subtracted. 0.891 ambient removal on held-out mixtures. E(3)-equivariant transfer from 50 conformations. R squared 0.835 on 1,728 held-out reactions. Cochlear BLB atlas in preparation."/>
</p>

## 000-00 // INDEX

<p align="center">
  <a href="#000-00--index"><code>000-00 INDEX</code></a> <code>+</code>
  <a href="#001-00--thesis"><code>001-00 THESIS</code></a> <code>+</code>
  <a href="#002-00--specimen-index"><code>002-00 SPECIMENS</code></a> <code>+</code>
  <a href="#003-00--telemetry"><code>003-00 TELEMETRY</code></a> <code>+</code>
  <a href="#004-00--instrumentation"><code>004-00 INSTRUMENTATION</code></a> <code>+</code>
  <a href="#005-00--transmission"><code>005-00 TRANSMISSION</code></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/NODE-UNIVERSITY_OF_IOWA-00F5D4?style=flat-square&labelColor=050505" alt="Node: University of Iowa"/>
  <img src="https://img.shields.io/badge/FOCUS-snRNA--seq_%2F%2F_COCHLEA-00F5D4?style=flat-square&labelColor=050505" alt="Focus: snRNA-seq of the cochlea"/>
  <img src="https://img.shields.io/badge/UPSTREAM_PRs-11_MERGED_%2F%2F_5_PROJECTS-00F5D4?style=flat-square&labelColor=050505" alt="11 merged upstream pull requests across 5 projects"/>
  <img src="https://img.shields.io/badge/PAPERS-7_IN_2026-00F5D4?style=flat-square&labelColor=050505" alt="7 papers in 2026"/>
  <img src="https://img.shields.io/github/followers/kroy3?style=flat-square&label=FOLLOWERS&labelColor=050505&color=00F5D4" alt="GitHub followers"/>
</p>

<img src="./assets/divider-pulse.svg" width="100%" alt=""/>

## 001-00 // THESIS

<table>
<tr>
<td width="64%" valign="top">

<code>+ 001A // STATEMENT +</code>

A single-nucleus droplet captures one nucleus and whatever ambient RNA is floating in the suspension. In the cochlea, where rare sensory cells sit among abundant supporting and stromal cells, that soup can make a stromal transcript read as a sensory marker. My work at the **University of Iowa, Sung Lab** is single-nucleus RNA-seq of the inner ear: blood-labyrinth barrier transcriptional states and cochlear immune cells, resolved per nucleus.

To answer that question the counts have to be trusted first. **Decant** puts each sample's measured ambient RNA inside the negative binomial mean, `mu = native + ambient`, instead of subtracting it before the test.

On the other hand, the same constraint (little clean data, a lot of structure) drives my computational chemistry work. **GeoShift** pretrains an E(3)-equivariant graph network across QM9 and MD17 geometries, then transfers to new molecules from 50 conformations. **ReactionForge** predicts Suzuki-Miyaura yields with calibrated evidential uncertainty.

Overall, one method in both domains: model the nuisance signal explicitly, then report the number with the dataset it was measured on.

</td>
<td width="36%" valign="top" align="center">
<img src="./assets/signal-topology.svg" width="100%" alt="FIG 001.A, schematic. Left: droplets with stochastic ambient RNA scatter obscuring three cell populations. Right: the same populations resolved into tight cluster manifolds once ambient RNA is modelled. Decant ambient removal 0.891 against 0.655 for DecontX on held-out human/mouse mixtures."/>
</td>
</tr>
</table>

<table>
<tr>
<td width="25%" valign="top">
<code>+ PILLAR 01A +</code><br/>
<b>SIGNAL</b><br/><br/>
<b><code>0.891</code></b> ambient removal on held-out human/mouse mixtures. DecontX: <code>0.655</code>.<br/><br/>
<sub>■ Species mixtures only. No gain yet shown in real tissue.</sub>
</td>
<td width="25%" valign="top">
<code>+ PILLAR 01B +</code><br/>
<b>INFERENCE</b><br/><br/>
<b><code>0 / 80</code></b> leaked genes called by <code>ambient_de</code>. Naive edgeR: <code>53</code>.<br/><br/>
<sub>■ Simulated 6 vs 6 case/control. Experimental.</sub>
</td>
<td width="25%" valign="top">
<code>+ PILLAR 01C +</code><br/>
<b>GEOMETRY</b><br/><br/>
<b><code>50</code></b> rMD17 conformations per molecule for few-shot transfer after QM9 + MD17 pretraining.<br/><br/>
<sub>■ Full pipeline sized for one GPU.</sub>
</td>
<td width="25%" valign="top">
<code>+ PILLAR 01D +</code><br/>
<b>REACTIVITY</b><br/><br/>
<b><code>R² 0.835</code></b>, RMSE <code>11.3</code> yield points on 1,728 held-out Suzuki-Miyaura reactions.<br/><br/>
<sub>■ One split, one seed. Perera et al. 2018 data.</sub>
</td>
</tr>
</table>

<img src="./assets/divider-pulse.svg" width="100%" alt=""/>

## 002-00 // SPECIMEN INDEX

| DOSSIER | MECHANISM // EVIDENCE | LIVE | INSTRUMENTATION |
|:--|:--|:--|:--|
| <code>002A-00</code><br/>**[Decant](https://github.com/kroy3/Decant)**<br/><sub>R package // ambient RNA</sub> | Ambient RNA modelled inside the NB mean rather than subtracted. Removal `0.891` vs `0.655` DecontX on held-out mixtures; corrected counts never exceed observed counts. Contamination-aware DE is experimental. [Docs](https://decant.readthedocs.io/en/latest/) | <img src="https://img.shields.io/github/stars/kroy3/Decant?style=flat-square&label=STARS&labelColor=050505&color=00F5D4" alt="Decant stars"/><br/><img src="https://img.shields.io/github/last-commit/kroy3/Decant?style=flat-square&label=LAST%20COMMIT&labelColor=050505&color=00F5D4" alt="Decant last commit"/> | `R` `Seurat` `edgeR` |
| <code>002B-00</code><br/>**[ReactionForge](https://github.com/kroy3/ReactionForge)**<br/><sub>GNN // reaction yield</sub> | Weisfeiler-Lehman message passing, reactant-product cross-attention, Normal-Inverse-Gamma evidential head. `R² 0.835`, RMSE `11.3` on 1,728 held-out reactions; 74% / 95% within ±1σ / ±2σ. Temporal GRU memory implemented, not yet evaluated. | <img src="https://img.shields.io/github/stars/kroy3/ReactionForge?style=flat-square&label=STARS&labelColor=050505&color=00F5D4" alt="ReactionForge stars"/><br/><img src="https://img.shields.io/github/last-commit/kroy3/ReactionForge?style=flat-square&label=LAST%20COMMIT&labelColor=050505&color=00F5D4" alt="ReactionForge last commit"/> | `PyTorch` `PyG` |
| <code>002C-00</code><br/>**[GeoShift](https://github.com/kroy3/GeoShift)**<br/><sub>Equivariant GNN // molecular properties</sub> | Cross-geometry pretraining of an E(3)-equivariant GNN on QM9 (50,000 molecules) and MD17, multitask on U0, HOMO-LUMO gap, H, G, Cv, few-shot transfer to rMD17 from 50 conformations. *AIP Advances* 16(10), 105006. | <img src="https://img.shields.io/github/stars/kroy3/GeoShift?style=flat-square&label=STARS&labelColor=050505&color=00F5D4" alt="GeoShift stars"/><br/><a href="https://doi.org/10.1063/5.0317737"><img src="https://img.shields.io/badge/DOI-10.1063%2F5.0317737-00F5D4?style=flat-square&labelColor=050505" alt="DOI 10.1063/5.0317737"/></a> | `PyTorch` `E(3)` `QM9` |
| <code>002D-00</code><br/>**[nf-core/scdownstream](https://github.com/nf-core/scdownstream/pulls?q=is%3Apr+author%3Akroy3)**<br/><sub>Upstream // 4 merged PRs</sub> | Custom CellTypist models, GTF / MyGene.info gene annotation, per-sample sex prediction from chrY and XIST counts, GRNBoost2 networks per cluster. | <img src="https://img.shields.io/github/stars/nf-core/scdownstream?style=flat-square&label=STARS&labelColor=050505&color=00F5D4" alt="nf-core/scdownstream stars"/><br/><img src="https://img.shields.io/github/last-commit/nf-core/scdownstream?style=flat-square&label=LAST%20COMMIT&labelColor=050505&color=00F5D4" alt="nf-core/scdownstream last commit"/> | `Nextflow DSL2` `nf-core` |
| <code>002E-00</code><br/>**Cochlear BLB Atlas**<br/><sub>snRNA-seq // inner ear</sub> | Tissue to nuclei to droplets to a QC'd count matrix to cell types and immune states. Blood-labyrinth barrier transcriptional dynamics per nucleus. No public repository yet. | <img src="https://img.shields.io/badge/STATUS-IN_PREPARATION-9CA3AF?style=flat-square&labelColor=050505" alt="Status: in preparation"/> | `snRNA-seq` `Seurat v5` |

<details>
<summary><code>002X-00 // UPSTREAM LEDGER</code> <b>11 merged pull requests, 5 projects</b></summary>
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

</details>

<img src="./assets/divider-pulse.svg" width="100%" alt=""/>

## 003-00 // TELEMETRY

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=kroy3&show_icons=true&include_all_commits=true&hide_border=true&bg_color=050505&title_color=00F5D4&text_color=E5E7EB&icon_color=00F5D4&ring_color=00F5D4&custom_title=003-01%20%2F%2F%20COMMIT%20TELEMETRY" height="170" alt="GitHub stats for kroy3"/>
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=kroy3&layout=compact&langs_count=8&hide=html&hide_border=true&bg_color=050505&title_color=00F5D4&text_color=E5E7EB&custom_title=003-02%20%2F%2F%20LANGUAGE%20MASS" height="170" alt="Most used languages for kroy3"/>
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=kroy3&hide_border=true&background=050505&ring=00F5D4&fire=00F5D4&currStreakNum=E5E7EB&currStreakLabel=00F5D4&sideNums=E5E7EB&sideLabels=9CA3AF&dates=6B7280&stroke=1F2937" alt="Contribution streak for kroy3"/>
</p>

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=kroy3&bg_color=050505&color=9CA3AF&line=00F5D4&point=E5E7EB&area=true&area_color=00F5D4&hide_border=true&title_color=00F5D4&radius=0&custom_title=003-03%20%2F%2F%20CONTRIBUTION%20WAVEFORM" width="100%" alt="Contribution activity graph for kroy3"/>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/kroy3/kroy3/output/github-contribution-grid-snake-dark.svg" width="100%" alt="003-04 // contribution grid traversed by a snake, regenerated daily"/>
</p>

<img src="./assets/divider-pulse.svg" width="100%" alt=""/>

## 004-00 // INSTRUMENTATION

<table>
<tr>
<th width="50%" align="left"><code>004A-00 // SINGLE-CELL + STATISTICAL GENOMICS</code></th>
<th width="50%" align="left"><code>004B-00 // GEOMETRIC AI + COMPUTATIONAL CHEMISTRY</code></th>
</tr>
<tr>
<td valign="top">
▸ <b>LANG</b> &nbsp;<code>R</code> <code>Python</code> <code>Bash</code> <code>SQL</code><br/>
▸ <b>OBJECTS</b> &nbsp;<code>Seurat v5</code> <code>AnnData</code> <code>Scanpy</code><br/>
▸ <b>STATS</b> &nbsp;<code>DESeq2</code> <code>edgeR</code><br/>
▸ <b>AMBIENT / QC</b> &nbsp;<code>CellBender</code> <code>Decant</code> <code>scDblFinder</code><br/>
▸ <b>ALIGN</b> &nbsp;<code>STAR</code><br/>
▸ <b>WORKFLOW</b> &nbsp;<code>Nextflow DSL2</code> <code>nf-core</code> <code>Galaxy</code> <code>Snakemake</code>
</td>
<td valign="top">
▸ <b>DEEP LEARNING</b> &nbsp;<code>PyTorch</code> <code>PyTorch Geometric</code> <code>Hugging Face</code><br/>
▸ <b>FOUNDATION</b> &nbsp;<code>Geneformer</code><br/>
▸ <b>CLASSICAL ML</b> &nbsp;<code>XGBoost</code> <code>scikit-learn</code><br/>
▸ <b>STRUCTURE</b> &nbsp;<code>PyMOL</code> <code>AlphaFold2</code><br/>
▸ <b>COMPUTE</b> &nbsp;<code>GPU/HPC</code> <code>SLURM</code> <code>Docker</code> <code>Conda</code>
</td>
</tr>
</table>

<p align="center">
  <img src="https://skillicons.dev/icons?i=r,py,pytorch,bash,linux,docker,anaconda,git,githubactions,aws,vscode&theme=dark&perline=11" alt="R, Python, PyTorch, Bash, Linux, Docker, Anaconda, Git, GitHub Actions, AWS, VS Code"/>
</p>

<img src="./assets/divider-pulse.svg" width="100%" alt=""/>

## 005-00 // TRANSMISSION

<code>+ SELECTED 2026 +</code>

■ `005A` **Cross-geometry pretraining for equivariant neural networks: improving molecular property prediction under computational constraints.** *AIP Advances* 16(10), 105006. [10.1063/5.0317737](https://doi.org/10.1063/5.0317737) · [code](https://github.com/kroy3/GeoShift)

■ `005B` **Leveraging agentic AI in human-computer co-creation: cognitive barriers, trust dynamics, and the directive-delegation spectrum.** *Design and Artificial Intelligence*, 100100. [10.1016/j.daai.2026.100100](https://doi.org/10.1016/j.daai.2026.100100)

■ `005C` **Protein function prediction with pretrained transformers: performance, pitfalls, and practical guidance.** *The EuroBiotech Journal*. [10.2478/ebtj-2026-0005](https://doi.org/10.2478/ebtj-2026-0005)

<details>
<summary><code>005X-00 // FULL 2026 RECORD</code> <b>7 papers</b></summary>
<br/>

- **Decoding Infection Through Multi-Omics: Deep Learning Architectures, Disease Applications, and Transmission Modeling.** *Decoding Infection and Transmission*, 100107, 2026. Review. [10.1016/j.dcit.2026.100107](https://doi.org/10.1016/j.dcit.2026.100107)
- **Cross-Geometry Pretraining for Equivariant Neural Networks: Improving Molecular Property Prediction Under Computational Constraints.** *AIP Advances* 16(10), 105006, 2026. [10.1063/5.0317737](https://doi.org/10.1063/5.0317737) · [code](https://github.com/kroy3/GeoShift)
- **Leveraging Agentic AI in Human-Computer Co-Creation: Cognitive Barriers, Trust Dynamics, and the Directive-Delegation Spectrum.** *Design and Artificial Intelligence*, 100100, 2026. [10.1016/j.daai.2026.100100](https://doi.org/10.1016/j.daai.2026.100100)
- **Protein Function Prediction with Pretrained Transformers: Performance, Pitfalls, and Practical Guidance.** *The EuroBiotech Journal*, 2026. [10.2478/ebtj-2026-0005](https://doi.org/10.2478/ebtj-2026-0005)
- **miRNA-mRNA Multi-omics Integration in Breast Cancer Staging.** *Advances in Biomarker Sciences and Technology* 9(1), 70-82. [10.1016/j.abst.2026.06.003](https://doi.org/10.1016/j.abst.2026.06.003)
- **ReactionForge: A Temporal Graph Network for Suzuki-Miyaura Cross-Coupling Yield Prediction.** *International Journal of Complexity in Applied Science and Technology*, 2026, forthcoming. [10.1504/IJCAST.2026.10079754](https://doi.org/10.1504/IJCAST.2026.10079754) · [code](https://github.com/kroy3/ReactionForge)
- **Machine Learning Driven Catalyst Selection: Identifying Nickel's Advantage Over Palladium for Suzuki Miyaura Cross Coupling.** *International Journal of Complexity in Applied Science and Technology*, 2026, forthcoming. [10.1504/IJCAST.2026.10079563](https://doi.org/10.1504/IJCAST.2026.10079563)

</details>

<p align="center">
  <a href="https://orcid.org/0000-0002-4664-7462"><img src="https://img.shields.io/badge/000--01-ORCID_0000--0002--4664--7462-00F5D4?style=flat-square&labelColor=050505" alt="000-01 ORCID 0000-0002-4664-7462"/></a>
  <a href="https://linkedin.com/in/kroy3"><img src="https://img.shields.io/badge/000--02-LINKEDIN_%2F%2F_kroy3-00F5D4?style=flat-square&labelColor=050505" alt="000-02 LinkedIn kroy3"/></a>
  <a href="https://decant.readthedocs.io/en/latest/"><img src="https://img.shields.io/badge/000--03-DECANT_DOCS-00F5D4?style=flat-square&labelColor=050505" alt="000-03 Decant documentation"/></a>
  <a href="https://github.com/search?q=author%3Akroy3+is%3Apr+is%3Amerged&type=pullrequests"><img src="https://img.shields.io/badge/000--04-UPSTREAM_PR_LEDGER-00F5D4?style=flat-square&labelColor=050505" alt="000-04 merged upstream pull requests"/></a>
</p>

<p align="center">
  <img src="./assets/footer-manifest.svg" width="100%" alt="END OF MANIFEST // KROY3 • UNIVERSITY OF IOWA"/>
</p>
