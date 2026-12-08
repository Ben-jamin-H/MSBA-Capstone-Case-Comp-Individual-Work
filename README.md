# PBS Utah Major Donor Prediction

Benjamin Hogan · MSBA Capstone (IS 6813), University of Utah, Fall 2026

PBS Utah lost its federal funding in 2025 and needs more donors giving $1,200 or more a year. I explored its donor data and built a model that ranks smaller donors by their chance of becoming major donors next year. The model put 82.8% of next year's new major donors on a list of 1,000, against 75.4% for a ranking on last year's giving. The analysis also showed that a better list cannot close the funding gap alone. Even a perfect list would bring in about $96,000 a year, and major donors who gave less the following year gave about $139,000 a year less in total. So I added a second model that flags current major donors at risk of dropping below $1,200. The course data is a synthetic copy of PBS Utah's records, so the work shows which methods are worth testing on the real data.

## Viewing the notebooks

GitHub shows `.html` files as code. To read a rendered notebook, open one of these links, or download the file and open it in a browser.

- EDA: <https://raw.githack.com/Ben-jamin-H/MSBA-Capstone-Case-Comp-Individual-Work/main/eda_donor_prediction.html>
- Modeling: <https://raw.githack.com/Ben-jamin-H/MSBA-Capstone-Case-Comp-Individual-Work/main/modeling_donor_prediction.html>

The `.qmd` files are the Quarto sources. Numbers in the text are computed inline from the data, and checks stop a render if a number written as plain text no longer matches.

## Business problem and objective

Congress ended federal funding for public broadcasting in 2025, and PBS Utah expects a recurring shortfall of about $2 million a year. Each major donor gives far more than a typical donor, but PBS Utah had no data-driven way to tell which of its roughly 32,000 smaller donors were most likely to move up.

The objective was a ranked prospect list. For each donor who gave in the year just ended but stayed under $1,200, the model estimates the chance of reaching $1,200 within 12 months, with 3 and 5 year projections for long-term cultivation and the likely giving tier. PBS Utah's major gift officers also asked about keeping the major donors they already have, so the project ranks current major donors by risk of falling below $1,200. Lists are judged by recall at 1,000 names, the share of next year's new major donors on the list, tested on years the model never saw.

## Solution

The EDA took the nine-table release from raw files to a modeling plan.

- Major giving is rarer than the business case assumed: about 0.32% of donors and 7.7% of donor revenue, against the roughly 1% and 19% in the problem statement.
- A ranking on prior-year giving alone already put 83% to 91% of next-year converters in the top 10% of donors. It far outperformed the standard recency, frequency, and value score, so it became the bar for every model.
- Lapsed former major donors were 0.6% of eligible donors but 51% of next-year converters.
- Giving clusters at the tier amounts. About 90% of major donor-years total exactly $1,200, $2,000, $5,000, or $10,000, so becoming a major donor is a jump.
- The EDA ended with ten proposed revisions to the business problem statement, including replacing its 25% recall target with beating the prior-year ranking.

![Annual giving distribution](assets/giving_distribution.png)

The modeling notebook screened 21 model families, from logistic regression to gradient boosting, neural networks, and kernel methods. Each was tested with time-based backtests and paired, couple-clustered bootstrap intervals, and the decision rules for each comparison were written before it ran. An L1-penalized logistic regression with 12 active inputs, mostly giving history, was selected.

| Outcome and test | Model | Recall at 1,000 | Prior-year ranking | Gain, points (95% interval) |
|---|---|---|---|---|
| Next 12 months, FY2022 to FY2024 | L1 logistic regression | 82.8% | 75.4% | +7.4 (2.6 to 12.3) |
| Next 12 months, FY2025 check | L1 logistic regression | 75.3% | 69.2% | +6.1 (-1.3 to 13.7) |
| Next 12 months, before the cultivation program, FY2018 to FY2021 | L1 logistic regression | 85.3% | 82.5% | +2.7 (0.3 to 5.3) |
| Within 3 years, FY2021 to FY2022 | L1 logistic regression | 66.4% | 58.8% | +7.6 (3.3 to 12.3) |
| Within 5 years, FY2016 to FY2020 | Explainable boosting machine | 64.0% | 58.4% | +5.5 (3.2 to 7.9) |

The retention model ranked current major donors by risk of dropping with a ROC AUC of 0.64, against 0.59 for ranking those closest to the $1,200 line first. The notebook ends with an FY2026 working queue of 1,000 immediate prospects and 2,000 long-term nurture donors, each with a probability and the main reasons they are on the list. A risk list of current major donors includes the dollars at risk for each.

## My contribution

This repository is my individual work on the project. I wrote the EDA, the data quality review, and the proposed revisions to the problem statement. In the modeling notebook I built the feature pipeline and the leakage checks, the validation code, the model screen and tuning, the 3 and 5 year and tier models, the retention model, and the working queue. I also wrote a list of 12 concerns about the data release for the course instructor. The most important were outcome fields that leak into the snapshot tables and the missing capacity data named in the business problem.

## Business value

The model gives development staff a ranked list they can work through, with reasons a gift officer can read. On the test years, its list held about 3 more next-year major donors a year than the prior-year ranking, worth roughly $7,000 in conversion-year giving. Before the cultivation program the gain was 2.7 points, so a few points of recall is the honest expectation.

The bigger value is what the numbers say about where to spend effort. A perfect prospect list would bring in about $96,000 a year against a $2 million gap. Only 39% of new major donors were still major the following year. That is why the first recommendation is to test the retention ranking. The others are to backtest the conversion model on PBS Utah's real records, log cultivation and stewardship contacts with a random holdout so their effect can be measured, and save capacity ratings each year so they can train a model later. Each recommendation is a test PBS Utah can run on its own records, because results from synthetic data describe methods.

## Difficulties along the way

- The data is synthetic, and the cultivation tables were invented. Simulated officer contact pushed conversion toward selected donors in the test years and made the model look better than it is. I added a test on the years before the program, where the gain fell from 7.4 to 2.7 points.
- The outcome is rare, about 0.15% of eligible donors a year. The 12 month test rests on 134 converters, only 59 of whom had never been major donors, so gains of a few points are hard to tell from noise.
- The release had traps. Copy rows with one link removed or a $0 amount came to 36,044 payments and 216,128 legacy gifts, and I removed them with rules based only on each row's content. Six snapshot fields could be rebuilt from FY2026 giving, so they would have leaked the outcome and were dropped.
- The FY2026 funding cut nearly doubled first-time donors, from 4,530 to 8,801. The model predicted only about half of the FY2025 cohort's conversions, and its gain that year is not significant on its own.
- Flexible models overfit. With a few hundred converters, the gradient boosting libraries only caught up with logistic regression when tuning forced them into shallow, heavily regularized trees.
- The first full render took about 14 hours of model fitting. I cached the fits, so later renders take about 15 minutes.

## What I learned

- A strong simple baseline is the right bar. Prior-year giving was hard to beat, and comparing against it kept me from overselling the model.
- With few positive cases, simple models win. Penalized logistic regression matched or beat every flexible method, and it fits in seconds.
- The test period matters as much as the model. Simulated contact in the test years more than doubled the apparent gain, and only a test on earlier years showed it.
- Writing decision rules before results kept the comparisons honest when the data could not separate the options, which happened often.
- Translating recall into dollars changed the recommendation. The prospect list alone could never close the gap, which pointed the work toward retention.
- I used Claude Code to draft code and prose, and I learned how to check its work. Assertions stop a render when a sentence no longer matches its numbers. Leakage checks rebuild features from data cut back to June 30. Reading the output closely caught a bug that had attached the wrong reasons to donors on the working queue. Each notebook has an appendix on AI use.

## Interview talking points

- Why a penalized logistic regression beat gradient boosting and neural networks on a problem with 37 to 55 positive cases a year.
- How I found that the test years overstated the model, and why the pre-program test is the better estimate.
- How I checked for leakage by rebuilding every feature from data cut off at the prediction date, with a deliberately broken version to prove the check could fail.
- How turning recall into dollars showed that keeping major donors mattered as much as finding them.
- How rules written before results decided close calls, such as keeping the simplest of several equal models.

## Repository contents

```
MSBA-Capstone-Case-Comp-Individual-Work/
├── README.md
├── eda_donor_prediction.qmd / .html        # EDA (source and rendered report)
├── modeling_donor_prediction.qmd / .html   # modeling (source and rendered report)
├── build_panel.py                          # data build: cleaned tables to donor-year panels
├── requirements.txt                        # Python environment for the modeling notebook
└── assets/                                 # figures used in this README
```

The data release, the Parquet cache, saved model fits, and output lists are not tracked.

<details>
<summary>Reproducing the analysis</summary>

1. Download the data release, which uses Git LFS for its larger tables:

   ```bash
   git clone https://github.com/jefftwebb/donor_prediction_capstone_project.git
   cd donor_prediction_capstone_project
   git lfs pull
   ```

2. Copy the `tables/` folder into the root of this repository.
3. EDA: `pip install polars pyarrow pandas plotnine jupyter`, then `quarto render eda_donor_prediction.qmd`. The first render builds a Parquet cache in about a minute.
4. Modeling: create a Python 3.13 environment, `pip install -r requirements.txt`, and render with Quarto pointed at it, for example `QUARTO_PYTHON=.venv/Scripts/python.exe quarto render modeling_donor_prediction.qmd`. The first render fits every model in about 14 hours and saves the fits to `model_cache/`. Later renders take about 15 minutes.

</details>

Tools: Python, Polars, scikit-learn, LightGBM, XGBoost, CatBoost, interpret, plotnine, and Quarto.
