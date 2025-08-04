Project Overview
This project analyzes trader behavior and market sentiment using trading data and sentiment classification. It explores various metrics such as leverage, trade size, profitability, and risk patterns across different market sentiment categories.

## Folder Structure
ds_akshay_m/
├── notebook_1.ipynb # Main Google Colab notebook with analysis and visualizations
├── csv_files/ # CSV files with raw and processed data
│ ├── trader_data.csv
│ ├── sentiment_data.csv
│ ├── daily_metrics.csv
│ ├── final_df.csv
│ └── profitability_df.csv
├── outputs/ # Visual outputs such as charts and plots
│ ├── avg_trade_size_by_sentiment.png
│ ├── buy_sell_pie_by_sentiment.png
│ ├── line_avg_pnl_by_sentiment.png
│ ├── barplot_mean_pnl_by_sentiment.png
│ ├── dotplot_leverage_by_sentiment_raw.png
│ ├── correlation_leverage_pnl.png
│ ├── scatter_leverage_vs_pnl.png
│ ├── daily_hourly_trends.png
│ ├── normalized_behavior_vs_sentiment.png
│ └── profit_vs_nonprofit_behavior.png
├── ds_report.pdf # Final report summarizing insights and findings
└── README.md # This file


---

## How to Use

1. **Open the main notebook** (`notebook_1.ipynb`) in [Google Colab](https://colab.research.google.com/).

2. **Mount Google Drive** in Colab to access data and save outputs:

```python
from google.colab import drive
drive.mount('/content/drive')

root_dir = '/content/drive/MyDrive/ds_akshay_m/'

Run all notebook cells to reproduce the analysis, visualizations, and output files.
CSV files are stored in csv_files/ and include both raw data and intermediate processed results.
Visual outputs (charts, graphs) are saved in the outputs/ folder.
Final insights and summary are compiled in ds_report.pdf.

Dependencies
Python 3.12
pandas
numpy
matplotlib
seaborn
scikit-learn

Notes
Make sure to upload your data files to the csv_files/ folder in Google Drive before running the notebooks.
are designed to run on Google Colab with all required libraries pre-installed.
Modify paths in the notebook if your folder structure or Drive location changes.