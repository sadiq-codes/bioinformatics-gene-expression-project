# Differential Gene Expression Analysis of Breast Cancer

A Python-based bioinformatics project analyzing public breast cancer gene expression data to identify differentially expressed genes and enriched biological pathways.

## Overview

This project analyzes microarray gene expression data from the GEO database (GSE15852) comparing breast cancer tissue to matched normal tissue. The analysis pipeline identifies genes with significantly altered expression in cancer and explores the biological pathways affected.

## Dataset

- **Source:** GEO (Gene Expression Omnibus)
- **Accession:** [GSE15852](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE15852)
- **Platform:** Affymetrix Human Genome U133A Array (GPL96)
- **Samples:** 86 total (43 breast tumor, 43 matched normal tissue)

## Methods

### 1. Data Preprocessing
- Downloaded raw expression data from GEO
- Filtered probes with excessive missing values
- Log2 transformation for normalization
- Extracted sample metadata (Cancer vs Normal labels)

### 2. Differential Expression Analysis
- Used Scanpy with t-test for statistical comparison
- Cancer vs Normal comparison
- Multiple testing correction (Benjamini-Hochberg)
- Significance thresholds: adjusted p-value < 0.05, |log2 fold change| > 1

### 3. Pathway Enrichment Analysis
- Mapped Affymetrix probe IDs to gene symbols
- Used GSEAPY/Enrichr for pathway analysis
- Queried KEGG pathways and GO Biological Process databases

## Results

### Differential Expression
- **836 significantly differentially expressed genes**
  - 305 upregulated in cancer
  - 531 downregulated in cancer

### Top Upregulated Genes in Cancer
| Gene | Log2 Fold Change | Adjusted P-value |
|------|------------------|------------------|
| PPP1R1A | 6.76 | 9.48e-12 |
| CD24 | 5.69 | 4.89e-12 |
| KRT19 | 4.17 | 1.50e-09 |

### Enriched Pathways
- Cellular response to insulin stimulus
- Positive regulation of metabolic process
- Glucose import regulation
- And 379+ additional significant terms

## Project Structure

```
bioinformatics-gene-expression-project/
├── data/
│   ├── raw/                    # Raw downloaded data
│   └── processed/              # Cleaned, transformed data
├── notebooks/
│   ├── 01_data_download.ipynb      # Data acquisition
│   ├── 02_preprocessing.ipynb       # Data cleaning & transformation
│   ├── 03_differential_expression.ipynb  # DEG analysis
│   └── 04_pathway_analysis.ipynb    # Pathway enrichment
├── results/
│   ├── figures/                # Visualizations
│   │   ├── log_transformation.png
│   │   ├── sample_distribution.png
│   │   ├── volcano_plot.png
│   │   └── pathway_enrichment.png
│   └── tables/                 # Result tables
│       ├── differential_genes.csv
│       ├── significant_genes.csv
│       └── pathway_enrichment.csv
├── requirements.txt
└── README.md
```

## Tools & Technologies

- **Python 3.9**
- **Scanpy** - Single-cell/bulk RNA analysis
- **AnnData** - Annotated data matrices
- **GSEAPY** - Gene set enrichment analysis
- **GEOparse** - GEO data access
- **Pandas, NumPy** - Data manipulation
- **Matplotlib, Seaborn** - Visualization

## Installation

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/bioinformatics-gene-expression-project.git
cd bioinformatics-gene-expression-project

# Create virtual environment
python -m venv bioenv
source bioenv/bin/activate  # On Windows: bioenv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

## Usage

Run the Jupyter notebooks in order:

```bash
jupyter notebook
```

1. `01_data_download.ipynb` - Downloads GSE15852 from GEO
2. `02_preprocessing.ipynb` - Cleans and transforms data
3. `03_differential_expression.ipynb` - Identifies DEGs
4. `04_pathway_analysis.ipynb` - Performs pathway enrichment

## Key Visualizations

### Volcano Plot
Shows differentially expressed genes with statistical significance vs fold change.

### Pathway Enrichment
Bar plots showing top enriched KEGG pathways and GO Biological Processes.

## References

- GSE15852: Expression data from human breast tumors and their paired normal tissues
- Scanpy: Wolf et al., Genome Biology (2018)
- Enrichr: Kuleshov et al., Nucleic Acids Research (2016)

## License

This project is for educational purposes.

## Author

Created as a bioinformatics portfolio project demonstrating computational biology skills.
