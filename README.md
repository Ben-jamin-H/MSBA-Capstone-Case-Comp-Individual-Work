# PBS Utah Major Donor Prediction

Benjamin Hogan · MSBA Capstone (IS 6813), University of Utah, Fall 2026

Team: Erin Bednarik, Benjamin Hogan, Samantha Huang, and Kate Klinger · Group repository: [MSBA-Capstone-Case-Group-Work](https://github.com/Ben-jamin-H/MSBA-Capstone-Case-Group-Work)

PBS Utah lost its federal funding in 2025 and needs more donors giving $1,200 or more a year. This repository holds my individual work: an exploratory analysis of the donor data and a model that ranks smaller donors by their chance of becoming major donors next year. My model put 82.8% of next year's new major donors on a list of 1,000, against 75.4% for a ranking on last year's giving. It also showed that a better prospect list cannot close the funding gap alone, which pointed the project toward keeping current major donors. My validation code, my practice of writing decision rules before seeing results, and my checks on the data release became part of the team's shared model. That model went further than mine. It tested my results against a stronger hand-built rule and found that the rule did as well as any model. The course data is a synthetic copy of PBS Utah's records, so both projects deliver methods to test on the real data.

## Viewing the notebooks

GitHub shows `.html` files as code. To read a rendered notebook, open one of these links, or download the file and open it in a browser.

- My EDA: <https://raw.githack.com/Ben-jamin-H/MSBA-Capstone-Case-Comp-Individual-Work/main/eda_donor_prediction.html>
- My modeling: <https://raw.githack.com/Ben-jamin-H/MSBA-Capstone-Case-Comp-Individual-Work/main/modeling_donor_prediction.html>
- Group modeling: <https://raw.githack.com/Ben-jamin-H/MSBA-Capstone-Case-Group-Work/main/modeling/pbs_utah_group_modeling.html>

Each notebook opens with its purpose, has a table of contents, and interprets its tables and charts in the text. The `.qmd` files are the Quarto sources. Numbers in the text are computed inline from the data, and checks stop a render if a number written as plain text no longer matches.

## Business problem and objective

Congress ended federal funding for public broadcasting in 2025, and PBS Utah expects a recurring shortfall of about $2 million a year. Each major donor gives far more than a typical donor, but PBS Utah had no data-driven way to tell which of its roughly 32,000 smaller donors were most likely to move up.

The objective was a ranked prospect list. For each donor who gave in the year just ended but stayed under $1,200, a model estimates the chance of reaching $1,200 within 12 months, with 3 and 5 year projections for long-term cultivation and the likely giving tier. PBS Utah's major gift officers also asked about the major donors they already have, so the project ranks them by risk of falling below $1,200 the next year. Lists are judged by recall at 1,000 names, the share of next year's new major donors on the list, tested on years the model never saw.

## My solution

The EDA took the nine-table release from raw files to a modeling plan.

- Major giving is rarer than the business case assumed: about 0.32% of donors and 7.7% of donor revenue, against the roughly 1% and 19% in the problem statement.
- A ranking on prior-year giving alone already put 83% to 91% of next-year converters in the top 10% of donors. It far outperformed the standard recency, frequency, and value score, so it became the bar for every model.
- Lapsed former major donors were 0.6% of eligible donors but 51% of next-year converters.
- Giving clusters at the tier amounts. About 90% of major donor-years total exactly $1,200, $2,000, $5,000, or $10,000, so becoming a major donor is a jump.
- The EDA ended with ten proposed revisions to the business problem statement, including replacing its 25% recall target with beating the prior-year ranking.

![Annual giving distribution](assets/giving_distribution.png)

The chart shows annual giving per donor on a log scale, with the tier amounts marked. Regular giving tops out a few hundred dollars short of $1,200, and major giving sits in spikes at the tier amounts, so the model has to find donors ready to make a jump.

The modeling notebook screened 21 model families, from logistic regression to gradient boosting, neural networks, and kernel methods. Each was tested with time-based backtests and paired, couple-clustered bootstrap intervals, and the decision rules for each comparison were written before it ran. An L1-penalized logistic regression with 12 active inputs, mostly giving history, was selected.

| Outcome and test | Model | Recall at 1,000 | Prior-year ranking | Gain, points (95% interval) |
|---|---|---|---|---|
| Next 12 months, FY2022 to FY2024 | L1 logistic regression | 82.8% | 75.4% | +7.4 (2.6 to 12.3) |
| Next 12 months, FY2025 check | L1 logistic regression | 75.3% | 69.2% | +6.1 (-1.3 to 13.7) |
| Next 12 months, before the cultivation program, FY2018 to FY2021 | L1 logistic regression | 85.3% | 82.5% | +2.7 (0.3 to 5.3) |
| Within 3 years, FY2021 to FY2022 | L1 logistic regression | 66.4% | 58.8% | +7.6 (3.3 to 12.3) |
| Within 5 years, FY2016 to FY2020 | Explainable boosting machine | 64.0% | 58.4% | +5.5 (3.2 to 7.9) |

The pre-program row is the most honest estimate. Simulated officer contact pushed conversion toward selected donors in FY2022 to FY2024, and before the program existed the gain shrinks to 2.7 points. My retention model ranked current major donors by risk of dropping with a ROC AUC of 0.64, against 0.59 for ranking those closest to the $1,200 line first. The notebook ends with an FY2026 working queue of 1,000 immediate prospects and 2,000 long-term nurture donors, each with a probability and the main reasons they are on the list, plus a risk list of current major donors.

## How my work shaped the group project

Each of the four of us built an individual modeling notebook. They used different populations, training windows, and tests, so the team compared them side by side, agreed on 22 shared decisions, and rebuilt the work as one group notebook. The group notebook credits me with these pieces:

- the validation code, which had to reproduce the group EDA's published benchmarks to the decimal before any model was compared
- the practice of writing decision rules before results, which became the team's selection rules
- the checks prompted by the data release notes, including the test on the years before the cultivation program
- the 3 and 5 year projections and the giving tier comparison
- my L1 logistic regression, one of the four candidate models

After the instructor reviewed the first draft, I implemented the six comparisons the team added. Each one is dated in the notebook and could not change which model had already been chosen. I also drafted the storyline and deck for the presentation to PBS Utah.

Those added comparisons changed my conclusions in two places. My model beat a ranking on last year's giving, but the group also built the best list an officer could make by hand. That rule puts former major donors first, the group my EDA had flagged, then sorts by last year's giving with ties broken by years of giving. It found 81.6% of new major donors against 82.1% for the model, which is a tie, and it held at 81.5% in the FY2025 influx year when the model fell to 69.1%. The same happened for retention: two simple rules, first-time major donors first or a two-number lookup of dollars at risk, matched the model. The group recommended the rules, read the right list length off a curve, about 500 names instead of 1,000, and put prospects and at-risk donors side by side in dollars per name to decide which call comes first.

## Business value

My model gives development staff a ranked list they can work through, with reasons a gift officer can read. On the test years its list held about 3 more next-year major donors a year than the prior-year ranking, worth roughly $7,000 in conversion-year giving. Its larger value was what the numbers said about where to spend effort. A perfect prospect list would bring in about $96,000 a year against a $2 million gap, and only 39% of new major donors were still major the following year. That finding made retention my first recommendation, and retention became half of the group's final presentation.

The group carried that further. PBS Utah would not need to buy or maintain a model to get a better list, because a rule in a spreadsheet matched it. The list can be about half as long, which frees officer time for current major donors. Both projects end in tests PBS Utah can run on its own records: backtest the ranking against prior-year giving, and keep a random holdout in cultivation and stewardship so the effect of an officer's call can finally be measured.

## Difficulties along the way

- The data is synthetic, and the cultivation tables were invented. Simulated contact flattered the test years, which is why I added the pre-program test and the group kept it.
- The outcome is rare, about 0.15% of eligible donors a year. The 12 month test rests on 134 converters, only 59 of whom had never been major donors, so gains of a few points are hard to tell from noise.
- The release had traps. I removed copy rows, including 36,044 payments and 216,128 legacy gifts, with rules based only on each row's content, and dropped six snapshot fields that could be rebuilt from FY2026 giving and would have leaked the outcome.
- The FY2026 funding cut nearly doubled first-time donors, from 4,530 to 8,801. My model predicted only about half of the FY2025 cohort's conversions.
- With a few hundred converters, the gradient boosting libraries overfit at ordinary settings and only caught up once tuning forced them into shallow trees.
- The four individual notebooks could not be compared until the team agreed on shared definitions, populations, and tests.
- The group's first benchmark was too easy. The instructor's review asked what an officer could do without a model, and the answer changed the headline from "the model wins" to "a rule ties the model."
- The first full render of my notebook took about 14 hours of model fitting. I cached the fits, so later renders take about 15 minutes.

## What I learned

- A model should be compared with the strongest simple alternative. Prior-year giving was a good bar, but the group's officer rule was a better one, and building it earlier would have changed my own conclusion.
- With few positive cases, simple models win. Penalized logistic regression matched or beat every flexible method and fits in seconds.
- The test period matters as much as the model. Simulated contact more than doubled the apparent gain, and only a test on earlier years showed it.
- Writing decision rules before results kept the comparisons honest when the data could not separate the options, which happened often in both projects.
- Translating recall into dollars changed the recommendation, from finding donors alone to keeping the ones PBS Utah already has.
- I used Claude Code to draft code and prose, and I learned how to check its work. Assertions stop a render when a sentence no longer matches its numbers. Leakage checks rebuild features from data cut back to June 30. Reading the output closely caught a bug that had attached the wrong reasons to donors on the working queue. Each notebook has an appendix on AI use.

## Interview talking points

- Why a penalized logistic regression beat gradient boosting and neural networks with 37 to 55 positive cases a year.
- How I found that the test years overstated the model, and why the pre-program test is the better estimate.
- How I checked for leakage by rebuilding every feature from data cut off at the prediction date, with a deliberately broken version to prove the check could fail.
- Why the team recommended a spreadsheet rule over my model, and what I would do differently because of it.
- How turning recall into dollars showed that keeping major donors mattered as much as finding them.

## Repository contents

```
MSBA-Capstone-Case-Comp-Individual-Work/
├── README.md
├── eda_donor_prediction.qmd / .html        # my EDA (source and rendered report)
├── modeling_donor_prediction.qmd / .html   # my modeling (source and rendered report)
├── build_panel.py                          # shared data build from the group EDA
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
