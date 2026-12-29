# genome-data-analysis
Data Analysis Intern — Genome International India Private Limited
# Genomics & Bioinformatics Internship Portfolio

**Role:** Data Analysis Intern (Remote)  
**Organization:** Genome International India Private Limited  
**Focus:** Python-based bioinformatics, VCF/TSV variant comparison, sequence analysis pipelines, and NCBI gene data scraping.

---

## 1. VCF Variant Comparison Tool

A lightweight, zero-dependency Python 3 script that compares two Variant Call Format (`.vcf` / `.tsv`) genomics files using exact four-part tuple keys `(CHROM, POS, REF, ALT)` and Python set operations.

### Objective
- Parse both input files (`VCF_File_1.tsv` and `VCF_File_2.tsv`) while skipping metadata/header lines (`#`) and blank lines.
- Classify variants into matched (common) and unmatched (file-specific) groups using set operations.
- Export results into five structured TSV files inside the `variable_diff/` directory.
- Print variant values and summary counts directly to the terminal.

### Environment & Modules
- **Language / Runtime:** Python 3 (VS Code integrated terminal)
- **Standard Library:** `pathlib.Path` (cross-platform path handling, `mkdir`, `read_text`, `write_text`)
- **External Dependencies:** None

### Input Dataset Summary

| Metric | `VCF_File_1.tsv` | `VCF_File_2.tsv` |
| :--- | :---: | :---: |
| Total variant rows | 3,426 | 130 |
| Columns | `#CHROM`, `POS`, `REF`, `ALT` | `#CHROM`, `POS`, `REF`, `ALT` |
| Duplicate / missing entries | 0 | 0 |
| Chromosomes covered | `chr1`–`chr22`, `chrX` (23) | `chr1`–`chr22` (22; no `chrX`) |
| SNVs | 2,922 | 102 |
| Deletions | 470 | 27 |
| Insertions | 34 | 1 |

### Methodology & Logic
- **Data Loading (`load(path)`):** Reads each file as UTF-8 text, skips blank lines and lines starting with `#`, splits rows by tab delimiters, and maps each `(CHROM, POS, REF, ALT)` tuple to its original row. Supports both 4-column TSV files (indices `0, 1, 2, 3`) and 5+ column VCF files (indices `0, 1, 3, 4`).
- **Set Operations:** Converts keys from both files into sets (`k1` and `k2`):
  - **Intersection (`k1 & k2`):** Common / matched variants
  - **Difference (`k1 - k2`):** Unmatched variants unique to File 1
  - **Difference (`k2 - k1`):** Unmatched variants unique to File 2
- **Output Generation:** Automatically creates `variable_diff/`, writes the `#CHROM`, `POS`, `REF`, `ALT` header followed by sorted variant rows, and prints summary counts in the terminal.

### Comparison Results (`variable_diff/`)

| Output File | Description | Entry Count |
| :--- | :--- | :---: |
| `common.tsv` | Variants present in both input files (`k1 & k2`) | 130 |
| `file1_vs_file2_match.tsv` | Matched variants from File 1 (`k1 & k2`) | 130 |
| `file1_vs_file2_unmatch.tsv` | Variants unique to File 1 (`k1 - k2`) | 3,296 |
| `file2_vs_file1_match.tsv` | Matched variants from File 2 (`k2 & k1`) | 130 |
| `file2_vs_file1_unmatch.tsv` | Variants unique to File 2 (`k2 - k1`, header only) | 0 |

### Key Finding
All **130 variants** in `VCF_File_2.tsv` are present in `VCF_File_1.tsv`, confirming that File 2 is a **100% subset** of File 1 under the exact `(CHROM, POS, REF, ALT)` key. The 3,296 unmatched variants—including all 58 `chrX` variants—are unique to `VCF_File_1.tsv`.

---

## 2. Five-Module Bioinformatics Pipeline (`module1.py` – `module5.py`)

Built a modular five-script Python pipeline for DNA sequence processing, analysis, and relational database storage.

- Parsed FASTA sequence files and performed DNA motif analysis and GC percentage calculations.
- Batch-inserted processed sequence records into a MySQL database (`bioinfo_db`).
- Executed sequence retrieval and pairwise identity queries.
- Generated structured summary reports for downstream review.

---

## 3. NCBI Gene Web Scraping & Data Export

Developed Python web scraping scripts to extract and organize gene search data from NCBI (`ncbi.nlm.nih.gov`).

- Used `requests`, `BeautifulSoup`, and `pandas` to fetch and parse gene search results.
- Cleaned, structured, and exported extracted records into TSV and CSV formats for further analysis.

---

## Skills & Tech Stack
- **Languages:** Python 3, SQL
- **Libraries & Modules:** `pathlib`, `pandas`, `BeautifulSoup`, `requests`, `gzip`
- **Databases & Tools:** MySQL, VS Code, Git, GitHub
# VCF Variant Analysis and Validation Using Python

## Project Overview

This project is developed using Python to read, analyze, and validate Variant Call Format (VCF) files.

The program accepts a VCF filename through command-line arguments instead of directly assigning the filename inside the Python script.

It extracts genetic variant information, gene annotations, and genotype information from multiple samples. It also checks missing values, performs basic genotype validation, generates CSV output files, and calculates program execution time.

## Features

- Accepts VCF files through command-line arguments.
- Checks whether the input file exists.
- Validates the `.vcf` file extension.
- Detects empty input files.
- Reads VCF metadata and column headers.
- Extracts chromosome, position, reference allele, and alternate allele.
- Extracts gene symbols and gene IDs.
- Analyzes gene annotations, consequences, impacts, and transcripts.
- Extracts sample genotype information:
  - GT (Genotype)
  - AD (Allelic Depth)
  - DP (Read Depth)
  - GQ (Genotype Quality)
  - PL (Phred-scaled Likelihood)
- Identifies missing values and missing genotypes.
- Performs basic genotype allele validation.
- Generates separate CSV output files.
- Measures program execution time.
- Handles common file-related errors.

## Technologies Used

- Python
- CSV Module
- OS Module
- SYS Module
- TIME Module

## Project Structure

```text
VCF-Variant-Analysis/
│
├── vcf_analysis.py
├── WGNNFI_annotated.vcf
├── variant_alleles.csv
├── gene_annotations.csv
├── sample_genotypes.csv
└── README.md
```

*Note: The VCF input file is an example. Add large or sensitive datasets separately rather than committing them unnecessarily.*

## Requirements

- Python 3.x
- No external Python packages are required.

The project uses Python built-in modules.

## How to Run the Project

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Open the Project Folder

```bash
cd VCF-Variant-Analysis
```

### Step 3: Run the Python Script

Pass the VCF filename as a command-line argument.

```bash
python vcf_analysis.py WGNNFI_annotated.vcf
```

You can also provide another VCF file:

```bash
python vcf_analysis.py sample2.vcf
```

## Input Validation and Test Cases

The program supports the following basic input test cases:

| Test Case | Input | Expected Result |
|---|---|---|
| Valid VCF file | `WGNNFI_annotated.vcf` | Performs VCF analysis |
| No filename | No argument | Displays filename error |
| Wrong extension | `sample.txt` | Displays extension error |
| File not found | `missing.vcf` | Displays file-not-found error |
| Empty file | `empty.vcf` | Displays empty-file error |
| Invalid VCF content | `invalid.vcf` | Checks required VCF headers |
| Missing genotype | Missing GT value | Counts missing genotypes |
| Invalid genotype allele | Invalid allele value | Counts invalid genotype alleles |

## Output Files

After successful processing, the program generates three CSV files.

### 1. variant_alleles.csv

Contains:
- Chromosome
- Position
- Reference Allele
- Alternate Allele

### 2. gene_annotations.csv

Contains:
- Chromosome
- Position
- Gene Symbol
- Gene ID
- Consequence
- Impact
- Transcript

### 3. sample_genotypes.csv

Contains:
- Chromosome
- Position
- Sample
- GT
- AD
- DP
- GQ
- PL

## Analysis Summary

The program displays a summary report containing:

- Total unique gene symbols
- Total unique gene IDs
- Total variant records
- Total number of samples
- Total missing values
- Missing genotypes
- Invalid genotype alleles
- Execution time in seconds

## Execution Time

The Python `time` module is used to calculate the execution time.

The program uses `time.perf_counter()` to record the start and end times and calculate the total processing time.

Execution time depends on the input file size and system performance.

## Error Handling

The program handles common input and file errors, including:

- Missing filename arguments
- Unsupported file extensions
- Non-existing files
- Empty files
- Permission errors
- Unsupported text encoding
- Missing or invalid VCF headers

## Future Improvements

- Support additional VCF validation rules.
- Process large VCF files more efficiently.
- Add database integration to store variant information.
- Generate detailed genotype and variant summary reports.
- Add visualization of gene and variant distributions.

## Author

Developed as a Python-based bioinformatics project focused on VCF file processing, genetic variant analysis, gene annotation extraction, genotype validation, and data export.
# Genetic Variant Classification

Classifies genetic variants by clinical significance, functional impact and population allele frequency (MAF), stores the scores in MySQL and shows them in a Flask web app.

## Features
- Scoring with pandas
- MySQL storage
- Search, filters, sorting and pagination

## Run
1. Start MySQL (XAMPP).
2. `python -m pip install -r requirements.txt`
3. `python variantfiles.py`
4. `python app.py`
5. Open http://127.0.0.1:5000

The dataset used is synthetic.
# Flask MySQL Book Scraper
 
Scrapes book titles, prices and stock status from https://books.toscrape.com/, stores them in MySQL and shows them on a web page built with Flask.
 
## Features
- Web scraping with requests and BeautifulSoup
- MySQL database
- Add, view, edit and delete books (GET, POST, PUT, DELETE)
 
## Setup (Windows PowerShell)
1. Run `database.sql` in MySQL Workbench.
2. In the project folder:
 
```powershell
python -m venv venv
venv\Scripts\python -m pip install -r requirements.txt
$env:MYSQL_PASSWORD = Read-Host "MySQL password"
venv\Scripts\python app.py
```
 
3. Open http://127.0.0.1:5000
