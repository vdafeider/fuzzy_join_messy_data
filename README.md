# Company Dataset Matching & Address Consolidation

A Python notebook that fuzzy-matches companies between two CRM datasets by company name and location, consolidates addresses, and identifies overlapping customer accounts.

## Problem Statement

Two CRM exports contain overlapping customer bases with inconsistent company names (abbreviations, legal suffixes, typos, branch names) and inconsistent address formatting. This notebook resolves entity identity across both datasets and produces a single matched output.

## Input

| File | Description |
|---|---|
| `company_dataset_1.csv` | Primary CRM export — company name, customer number, and shipping address fields |
| `company_dataset_2.csv` | Secondary CRM export — same fields with different column naming conventions |

## Pipeline Overview

### 1. Data Cleaning
- **Company names** — uppercased; legal suffixes (`INC`, `LTD`, `LIMITED`, `C/O`) and generic industry words (`COMPANY`, `MANAGEMENT`, `TECHNOLOGIES`, etc.) removed; punctuation normalized
- **Postal codes** — stripped to uppercase alphanumeric; values under 5 characters discarded
- **State/Province** — full names and common misspellings mapped to two-letter ISO codes (US states + Canadian provinces)
- **Country** — normalized to `"Canada"` / `"USA"`; inferred from state code when missing
- **City** — accent removal, `Saint/Sainte/Ste` → `ST` normalization, hardcoded correction dictionary for ~16 common Canadian city typos
- **Street addresses** — US addresses parsed with `usaddress` library for structured normalization; Canadian addresses concatenated from raw fields

### 2. Fuzzy Entity Clustering
Each dataset is independently clustered using a graph-based approach:
- A similarity graph is built where nodes are company names and edges connect names that pass a five-condition **ultra-safe fuzzy match gate**:
  1. `token_set_ratio ≥ 80`
  2. `fuzz.ratio ≥ 83`
  3. Numeric substrings must be identical (prevents `NTCC 816` matching `NTCC 868`)
  4. Length difference `< 30%`
  5. First token similarity `≥ 90%`
- Connected components (DFS) form clusters; the longest name is chosen as the canonical entity name

### 3. Cross-Dataset Matching
Canonical names from Dataset 1 are matched against canonical names from Dataset 2 using the same ultra-safe fuzzy gate. Match quality scores are retained.

### 4. Address Overlay
For each matched company pair, addresses from Dataset 1 are fuzzy-compared against addresses from Dataset 2 (`token_set_ratio ≥ 70`) to identify shared locations.

## Output

**`final_address_matches.csv`** — one row per Dataset 1 canonical company entity:

| Column | Description |
|---|---|
| `custname_tb1` | Canonical company name from Dataset 1 |
| `addresses_list_tb1` | All unique addresses for this entity (Dataset 1) |
| `custname_tb2` | Matched company name from Dataset 2 (`None` if no match) |
| `addresses_list_tb2` | Addresses from the matched Dataset 2 entity |
| `overlayed_addresses` | Dataset 1 addresses that fuzzy-matched a Dataset 2 address |
| `name_match_rate` | `token_set_ratio` score of the name match |
| `base_name_score` | Character-level `fuzz.ratio` score |

## Key Libraries

| Library | Purpose |
|---|---|
| `pandas` / `numpy` | Data manipulation |
| `rapidfuzz` | Fuzzy string matching and scoring |
| `usaddress` | US postal address parsing |
| `unicodedata` / `re` | Text normalization |
| `matplotlib` / `seaborn` | EDA visualizations (missing data heatmap) |

## Requirements

```bash
pip install pandas numpy rapidfuzz usaddress seaborn matplotlib
```

## Usage

1. Place `company_dataset_1.csv` and `company_dataset_2.csv` in the same directory as the notebook
2. Open `join.ipynb` in Jupyter
3. Run all cells
4. Output is written to `final_address_matches.csv`
