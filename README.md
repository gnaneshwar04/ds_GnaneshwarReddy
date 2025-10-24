# ds_GnaneshwarReddy - Data Science Assignment Submission

This repository contains the analysis for the Web3 Trading Team assignment: *Exploring the relationship between trader behavior and market sentiment.*

## Repository Structure

The submission strictly follows the required directory format:

ds_GnaneshwarReddy/
├── notebook_1.ipynb # Main analysis and data processing (Google Colab Link below)
├── csv_files/
│   └── daily_merged_data.csv # Final, aggregated, and merged dataset
├── outputs/
│   └── *.png # Visual results of EDA, charts, etc.
└── ds_report.pdf # Final summarized insights and strategic explanations

## Setup and Execution

### Prerequisites

1.  The candidate must have both raw data files (`Historical Trader Data.csv` and `Fear & Greed Index.csv`) placed directly within the root `ds_CandidateName` directory.

### Execution

1.  **Open `notebook_1.ipynb`** using Google Colab.
2.  **Mount Google Drive:** The first code cell initiates the `drive.mount()` process to connect to the required file paths.
3.  **Run All Cells:** Execute the notebook sequentially. The notebook will handle:
    * Time conversion and daily aggregation.
    * Feature engineering (Daily Win Rate, PnL Volatility).
    * Merging the datasets.
    * Generating the `daily_merged_data.csv` file into the `csv_files/` folder.
    * Generating all required charts into the `outputs/` folder.

## Notebook Link

https://colab.research.google.com/drive/1i5ZRfriVF6XxU33a91Yw2D2meOgc2KWq?usp=sharing

## Key Design Notes

*Risk Proxy:
 Since the `leverage` column was not present in the provided trade data,Standard Deviation of Closed PnL was used as the primary proxy for daily trading risk/volatility.
*Granularity:
All analysis was performed at the daily level to align the high-frequency trade data with the daily market sentiment classifications.