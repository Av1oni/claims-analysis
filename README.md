# claims-analysis
# HHA 507.01-02 Data Science for Health Care: Python and R - Fall 2025 Claims 


# Healthcare Claims Data Analysis (May 2024)

This project analyzes sample claims data from Stony Brook University Hospital using Python and pandas. The dataset includes claim-level information (HEADER), service lines (LINE), and diagnosis codes (CODE). The goal was to explore billing patterns, payer mix, common diagnoses and procedures, and how Place of Service affects total charges.

## How to Run
1. Download the three CSV files (HEADER, LINE, CODE) from the course repository.  
2. Upload them into Google Colab or place them in the local `data/` folder.  
3. Open `notebooks/claims_analysis.ipynb`.  
4. Update file paths if needed and run all cells.

## Key Findings
- A few billing providers submitted most of the claims.  
- The payer mix was concentrated among several major payers.  
- Some diagnosis and HCPCS codes appeared very frequently.  
- Inpatient and hospital-based claims had the highest average charges.  
- Office-based services had the lowest charges.

## Required Libraries
- pandas>=1.3.0  
- matplotlib>=3.4.0  
- seaborn>=0.11.0

## Notes
- LINE and CODE files contain multiple rows per claim, so grouping was required to avoid double-counting.  
- Service dates were converted to datetime format for accurate analysis.

