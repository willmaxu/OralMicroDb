# 🌍 OralMicroDb: An Integrated and Interactive Human Oral Microbiome Resource

OralMicroDb integrates 77,852 human oral 16S rRNA gene sequencing samples from 440 projects across 52 countries and regions, covering six major oral sampling categories and 80+ phenotypes.

The resource combines consistently reprocessed microbial profiles, manually curated metadata, and interactive analysis tools to support comparative research across populations, sampling sites, and phenotypes.

---

## 📖 Study Overview

### 📝 Manuscript Title

OralMicroDb: An integrated and interactive resource for exploring the human oral microbiome across populations, sampling sites, and phenotypes

### ✨ Resource Contribution

OralMicroDb links sample-level microbial composition with sampling-site, geographic, demographic, and phenotype annotations. It provides a foundation for comparative microbiome analyses, disease-associated biomarker discovery, investigation of disease-related mechanisms, and microbiome-based prediction research.

---

## 🔬 Resource Features and Example Applications

### 🧬 Large-scale data integration

OralMicroDb brings together publicly available sequencing datasets and in-house cohorts within a common processing framework. Consistent processing reduces variation introduced by different analytical pipelines, although differences in sampling, DNA extraction, amplified regions, and sequencing platforms remain.

### 📋 Manually curated metadata

Sample annotations were curated from sequencing repositories, published studies, and supplementary materials. Available entries were harmonized across sampling categories, geographic information, demographic variables, and phenotypes. Metadata completeness varies across samples and projects.

### 🦷 Comparative analysis across sampling categories

Descriptive analyses illustrate differences in microbial composition across saliva, dental plaque, periodontal-related samples, oral mucosa, oral tumor-related samples, and other oral samples.

### 👥 Exploration of age-associated composition

Age-group analyses describe microbial composition within saliva, dental plaque, and oral mucosa. These cross-sectional comparisons do not establish within-individual changes during aging.

### 💧 Chronological age prediction across projects

Random forest regression was evaluated using project-grouped five-fold cross-validation, with feature filtering and selection performed exclusively within training folds.

Among the three sampling categories evaluated, saliva achieved the highest overall predictive R² (0.472) and lowest mean absolute error (14.04 years). Saliva and dental plaque models outperformed their respective training-mean baselines, whereas the oral mucosa model did not. These results apply to the current datasets and validation framework; prediction errors remain substantial.

---

## 🌐 Interactive Web Portal

The web portal supports interactive exploration of microbial profiles and available metadata across:

- 🦠 Taxonomic groups
- 🦷 Oral sampling categories
- 🏥 Phenotypes
- 🌍 Geographic regions
- 👥 Demographic variables

🔗 Website: https://www.oralmicrodb.com

### 📂 Availability

The current public website is an initial release, and some resource content and functions are not yet publicly accessible. This repository contains selected summary tables and analysis scripts; it does not currently provide the complete ASV tables, sample-level metadata, or an executable end-to-end processing pipeline.

---

## 📊 Database Statistics

| Category | Count |
|----------|-------|
| 🌍 Countries and regions | 52 |
| 📚 Projects | 440 |
| 🧫 Samples | 77,852 |
| 🏥 Phenotypes | 80+ |
| 🦷 Major oral sampling categories | 6 |

---

## 🏛️ Institution

Developed and maintained by the Central Laboratory and Fifth Clinical Division, Peking University School and Hospital of Stomatology.

---

## 📄 Citation

Publication details will be added when available.

Manuscript title:

> OralMicroDb: An integrated and interactive resource for exploring the human oral microbiome across populations, sampling sites, and phenotypes
