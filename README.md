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
