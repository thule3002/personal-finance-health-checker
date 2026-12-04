# Personal Finance Health Checker

A Python-based financial analytics project developed for BMIS 331 at Gonzaga University, with AI assistance during development.

## Overview
This tool automates credit card statement analysis by extracting transactions, classifying expenses using regular expressions, summarizing spending, comparing totals against a budget, and displaying a bar chart.

## Features
- CSV input and text-based Chase-style PDF parsing using pdfplumber
- Rule-based expense categorization
- Spending totals by category and separate positive transaction totals
- Configurable budget and overspending risk messages
- Matplotlib spending visualization

## Try the project
1. Download or clone this repository.
2. Open `finance_health_checker.ipynb` in Jupyter or Colab and run the cells. In Colab, upload `sample_transactions.csv` first.
3. When prompted, enter `sample_transactions.csv`, accept the default budget of $1,500, and enter `y` to display the chart.

## Example results (synthetic data)
The included fictional dataset contains nine transactions, $1,055 in gross spending and $200 in positive transactions. Spending is approximately 70.3% of the default budget. These figures are illustrative, not personal financial records.

## Limitations
The PDF parser targets a specific statement layout and does not support scanned PDFs or all banks. CSV amounts must be negative for expenses and positive for credits. Positive amounts are grouped together, not independently identified as refunds or payments. Categories are keyword-based and may require review. Use a positive budget and a statement covering the intended budget period.

## Privacy
Original saved notebook outputs and personal metadata were removed. The example CSV is synthetic. No actual bank statements are included.
