# Taxonomic Reclassification, Comparative Genomics, and Biosynthetic Gene Clusters Profiling of a Potential Probiotic *Bacillus spizizenii* (Strain NM007)

[![Bioinformatics](https://img.shields.io/badge/Focus-Comparative%20Genomics-blue.svg)]()
[![Organism](https://img.shields.io/badge/Organism-Bacillus%20spizizenii%20NM007-green.svg)]()
[![Status](https://img.shields.io/badge/Analysis-Raw%20Outputs%20%26%20Scripts-orange.svg)]()

This repository hosts the raw bioinformatic outputs, analytical summaries, and supplementary data associated with the whole-genome sequencing (WGS) and comparative genomic analysis of the potential aquaculture probiotic strain **NM007** (*Bacillus spizizenii*, formerly classified as *Bacillus rugosus* via 16S rRNA sequencing).

---

## 📄 Publication Details

**Title:** Taxonomic Reclassification, Comparative Genomics, and Biosynthetic Gene Clusters Profiling of a Potential Probiotic *Bacillus spizizenii*

**Authors:**  
Nermeen M. Shokrak$^{1,*}$, Radi A. Mohamed$^1$, Ehab R. El-Helow$^2$, Bahaa Abdella$^{1,3,*}$

**Affiliations:**
1. Aquaculture Department, Faculty of Aquatic and Fisheries Sciences, Kafrelsheikh University, 33516 Kafrelsheikh, Egypt
2. Department of Botany & Microbiology, Faculty of Science, Alexandria University, 21511 Alexandria, Egypt
3. Department of Biological Sciences and Biotechnology, Faculty of Science and Technology, Universiti Kebangsaan Malaysia (UKM), Bangi, 43600, Selangor, Malaysia

**Corresponding Authors:**
- **Nermeen M. Shokrak:** [nermeen.shokrak@gmail.com](mailto:nermeen.shokrak@gmail.com)
- **Bahaa Abdella:** [ba.abdella@gmail.com](mailto:ba.abdella@gmail.com)

---

## 🔬 Study Overview

In previous work, probiotic strain **NM007** substantially improved growth performance, digestive enzyme activities, and immune responses in Nile tilapia (*Oreochromis niloticus*). This repository provides the underlying *in silico* data used to:
1. **Reclassify** strain NM007 from *Bacillus rugosus* to *Bacillus spizizenii* using phylogenomics (ANI and dDDH).
2. **Evaluate** draft genome assembly quality, completeness, and contamination.
3. **Mine** biosynthetic gene clusters (BGCs) for antimicrobial and secondary metabolite potential.
4. **Profile** carbohydrate-active enzymes (CAZymes) for substrate utilization capacity.
5. **Screen** for antimicrobial resistance (AMR) determinants and virulence-associated features.

> **Note:** Findings reported here represent *in silico* predictions derived from a draft genome assembly. Targeted phenotypic, metabolomic, and functional assays remain necessary to verify metabolite production, enzymatic/antimicrobial activity, and overall safety.

---

## 📊 Key Genomic Highlights

| Metric / Feature | Result |
| :--- | :--- |
| **Assigned Species** | *Bacillus spizizenii* (Reference: *B. spizizenii* TU-B-10$^\text{T}$) |
| **Genome Size** | 4.14 Mb |
| **Number of Contigs** | 53 |
| **Sequencing Coverage** | 87$\times$ |
| **Completeness / Contamination** | 100% / 0.19% |
| **Average Nucleotide Identity (ANI)** | 99.32% |
| **dDDH ($d_4$ / $d_6$ formulas)** | 95.3% / 96.7% |
| **Putative BGCs (antiSMASH)** | 10 regions (e.g., bacillaene, subtilin, bacillibactin, mycosubtilin, subtilosin A, pulcherriminic acid, and a low-similarity surfactin-like region) |

---

## 📂 Repository Structure

```text
├── 01_genome_assembly_qc/      # Assembly metrics, coverage, completeness & contamination reports
├── 02_phylogenomics/           # ANI, dDDH (d4 & d6), and phylogenomic tree outputs
├── 03_antismash_bgcs/          # Raw antiSMASH output files and putative BGC region summaries
├── 04_cazyme_annotation/       # Carbohydrate-active enzyme (CAZyme) profiling tables
├── 05_amr_virulence/           # AMRFinderPlus and virulence factor screening results
└── README.md                   # Repository documentation
```

*(Note: Update folder names above if your repository uses a different directory structure.)*

---

## 🛠️ Core Analytical Workflow

The raw outputs in this repository were generated using standard microbial genomics workflows:
- **Genome Quality Assessment:** Evaluation of contig metrics, genome size (4.14 Mb), sequencing depth (87$\times$), completeness, and contamination.
- **Taxonomic Assignment:** Whole-genome comparison against type strain *B. spizizenii* TU-B-10$^\text{T}$ using Average Nucleotide Identity (ANI) and digital DNA–DNA hybridization (dDDH).
- **Secondary Metabolite Mining:** Biosynthetic gene cluster identification and similarity scoring via **antiSMASH**.
- **Functional Annotation:** Profiling of carbohydrate-active enzymes (CAZymes) to predict carbohydrate substrate utilization.
- **Safety Screening:** Identification of antimicrobial resistance determinants (e.g., via **AMRFinderPlus**) and virulence-related features.

---

## 🔑 Keywords

*Bacillus spizizenii*, *Bacillus rugosus*, NM007, Taxonomic revision, Nomenclature, Whole-genome sequencing, Bacillaceae, Comparative genomics, antiSMASH, Probiotics, Aquaculture.

---

## 📖 Citation

If you use the raw data or results from this repository in your research, please cite the associated publication:

> Shokrak, N. M., Mohamed, R. A., El-Helow, E. R., & Abdella, B. *Taxonomic Reclassification, Comparative Genomics, and Biosynthetic Gene Clusters Profiling of a Potential Probiotic Bacillus spizizenii*. (Manuscript details to be updated upon publication).

---

## 📬 Contact

For questions regarding the raw genomic data, methodology, or potential collaborations, please reach out to **Nermeen M. Shokrak** ([nermeen.shokrak@gmail.com](mailto:nermeen.shokrak@gmail.com)) or **Bahaa Abdella** ([ba.abdella@gmail.com](mailto:ba.abdella@gmail.com)).