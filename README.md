<div align="center">

# 💸 Personal Finance Health Checker

### ✨ Making sense of money, one transaction at a time.

![Python](https://img.shields.io/badge/Python-B9D9EB?style=for-the-badge&logo=python&logoColor=243B53)
![Matplotlib](https://img.shields.io/badge/Matplotlib-E8DDF5?style=for-the-badge)
![Regex](https://img.shields.io/badge/Regex-F9E6AC?style=for-the-badge)
![Google Colab](https://img.shields.io/badge/Colab-FADADD?style=for-the-badge&logo=googlecolab&logoColor=333333)

Gonzaga University

[Explore the notebook](finance_health_checker.ipynb) · [Try the sample data](sample_transactions.csv)

</div>

## 🌷 A little about this project

As a Finance and Business Analytics student, I wanted to bring my interests in personal finance and programming together. I built this Python tool to turn everyday credit card statements into meaningful insights, with AI assistance during development.

Instead of manually sorting transactions, I can see where money goes, compare spending with a budget, and identify potential overspending.

## 📊 A look at the results

| Transactions processed | Spending categories | Budget used in demo |
| :---: | :---: | :---: |
| **69** | **8** | **52.4%** |

<div align="center">

<img src="assets/spending-results.svg" alt="Original Matplotlib spending by category chart" width="750">

*Original project visualization from my Colab notebook.*

</div>

### 💰 Budget check

In the supplied project demo, the tool analyzed $2,620.71 in spending against a $5,000 budget and returned a low overspending risk message. The chart shows the same category totals as the original notebook.

## 🪄 How it works

| Step | What happens |
| --- | --- |
| 📂 **Import** | Read CSV or text-based Chase-style PDF statements |
| 🧹 **Process** | Extract transaction details and clean the input |
| 🏷️ **Categorize** | Use keyword rules and regular expressions |
| 💵 **Analyze** | Compare spending against a user-defined budget |
| 📈 **Visualize** | Display spending by category using Matplotlib |

## 🚀 Try it yourself

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/thule3002/personal-finance-health-checker/blob/main/finance_health_checker.ipynb)

1. Open the notebook in Colab or Jupyter.
2. Download and upload the included `sample_transactions.csv`.
3. Run the notebook, enter the filename, and choose a budget.
4. Enter `y` to display the spending chart.

For local use, install dependencies with `pip install -r requirements.txt`.

## 🧠 What I learned

This project brought together financial analysis, data cleaning, rule-based classification, Python programming, and data visualization. It also gave me experience using AI as a coding assistant.

## 🔒 A note on privacy and limitations

The repository includes synthetic sample transactions and aggregate project results only; original bank statements and saved personal notebook outputs are not included. PDF parsing is designed for a specific statement layout, and keyword-based categories may need review. CSV expenses use negative amounts and credits use positive amounts.

---

<div align="center">

**Built with curiosity, Python, and a love for finance. 💗**

[Spokane Housing Market Analysis](https://github.com/thule3002/spokane-housing-market-analysis) · [Enigma 2.0 Portfolio](https://github.com/thule3002/enigma-portfolio-optimization) · [Costco WACC](https://github.com/thule3002/costco-wacc-analysis) · [Coffee Shop Customer Analysis](https://github.com/thule3002/coffee-shop-customer-analysis) · [Charles Book Club](https://github.com/thule3002/charles-book-club-classification) · [Back to my GitHub](https://github.com/thule3002)

</div>
