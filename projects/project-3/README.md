# Data-Driven Denim: Text Analysis of 10-K Filings

> Group project (Assignment 2, Group 4) at the University of Tübingen: text analysis of the MD&A and risk factors in ten years of 10-K filings (FY2016-2025) of Levi Strauss, Columbia Sportswear and Oxford Industries, combined with XBRL financials and compared with Zalando SE's 2025 annual report. Concludes with a memo to the CFO of Levi Strauss from a controlling perspective.
**Notebook:** [`Assignment_2_Group4_final.ipynb`](Assignment_2_Group4_final.ipynb)

## 🎯 Goal
What do competitors' annual reports reveal about sentiment, uncertainty, strategic positioning and risks, and how can the controlling function use this in planning and budgeting?

## ⚙️ Approach
1. **Collect:** CIKs and SIC codes via the SEC API; automated download of the last ten 10-K filings per firm from EDGAR (with caching and rate limiting under the SEC fair-access policy)
2. **Extract:** MD&A (Item 7) and Risk Factors (Item 1A) from the HTML, 60 sections with plausibility checks
3. **Measure:** tone and uncertainty share with the Loughran-McDonald dictionary (incl. negation window); the course benchmark is reproduced exactly (Levi FY2025: 13,161 words, tone −0.737)
4. **Interpret:** comparison of the firms, revenue growth from the XBRL API (adjusted for ASC 606 concept switches and restatements), top negative words
5. **International comparison:** Zalando annual report (PDF, PyMuPDF), mapping of the German management report to the 10-K sections and a critical check of whether the US dictionaries fit a German report
6. **Controller's perspective:** positioning (cost leadership vs. differentiation) checked against gross margin, SG&A ratio and inventory; early-warning signals in the risk factors (tariffs, pandemic, supply chain, geopolitics, AI); tone of forward-looking statements vs. next-year growth

## 📊 Key findings
- Levi Strauss has the most negative tone in both sections, but this is mainly impairment and restructuring language rather than weaker business
- The tone of forward-looking statements has no predictive power for next-year revenue growth
- The risk factors work as an early-warning system: tariffs, the pandemic, supply-chain problems and geopolitics appear there, partly before the effects show up in the figures
- Zalando is the only firm with a positive tone, partly due to a different reporting regime (risk *and opportunity* report); the US dictionaries fit only to a limited extent
- Final output: sketch of a quarterly competitor report for the budgeting process

## 🛠️ Technologies
- Python 3, Jupyter Notebook
- pandas, requests, lxml, regex, matplotlib, PyMuPDF, pysentiment2
- SEC EDGAR, XBRL Company Facts API, Loughran-McDonald dictionary

## 🚀 Getting started
```bash
git clone https://github.com/lazzariantonio50-lang/Portfolio.git
cd Portfolio/projects/project-3
pip install pandas requests lxml pysentiment2 pymupdf matplotlib jupyter
jupyter notebook Assignment_2_Group4_final.ipynb   # Kernel → Restart & Run All
```

## 📚 What I learned
- Collecting, cleaning and quantifying unstructured data (reports) automatically
- Questioning text metrics critically: what does the dictionary really measure, and where does it mislead?
- Combining text and financial metrics and deriving concrete recommendations for controlling
