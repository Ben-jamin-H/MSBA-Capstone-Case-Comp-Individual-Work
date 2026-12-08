# PBS Utah Major Donor Prediction

Benjamin Hogan · MSBA Capstone (IS 6813), University of Utah, Fall 2026

Team: Erin Bednarik, Benjamin Hogan, Samantha Huang, and Kate Klinger · Group repository: [MSBA-Capstone-Case-Group-Work](https://github.com/Ben-jamin-H/MSBA-Capstone-Case-Group-Work)

PBS Utah lost its federal funding in 2025 and asked our team which donors its gift officers should call to find new major donors, people who give $1,200 or more a year. I built an exploratory analysis and a modeling notebook on my own, then worked with the team on a shared model and a presentation for PBS Utah. The result we did not expect was that a rule an officer could build in a spreadsheet found next year's major donors as well as our best model. About half of a 1,000-name call list did nearly all of the work. The data also showed PBS Utah losing major-donor giving about as fast as it gains it, so keeping current major donors deserves as much officer time as finding new ones. The course data is a synthetic copy of PBS Utah's records, so what we delivered is a tested procedure PBS Utah can run on its real data.

## Viewing the notebooks

GitHub shows `.html` files as code. To read a rendered notebook, open one of these links, or download the file and open it in a browser.

- Individual EDA: <https://raw.githack.com/Ben-jamin-H/MSBA-Capstone-Case-Comp-Individual-Work/main/eda_donor_prediction.html>
- Individual modeling: <https://raw.githack.com/Ben-jamin-H/MSBA-Capstone-Case-Comp-Individual-Work/main/modeling_donor_prediction.html>
- Group modeling: <https://raw.githack.com/Ben-jamin-H/MSBA-Capstone-Case-Group-Work/main/modeling/pbs_utah_group_modeling.html>

The `.qmd` files are the Quarto sources. Every number in the notebooks' text is computed inline from the data, and checks stop a render if a number written as plain text no longer matches.

## Business problem and objective

Congress ended federal funding for public broadcasting in 2025, and PBS Utah expects a recurring shortfall of about $2 million a year. Each major donor gives far more than a typical donor, but PBS Utah had no data-driven way to tell which of its tens of thousands of smaller donors were most likely to move up. The obvious starting point was a sort on last year's giving.

The objective was to rank current non-major donors by their chance of giving $1,200 or more within the next 12 months, and within 3 to 5 years, so officers could spend limited cultivation time where it pays. At PBS Utah's request we added a second question: which current major donors are most likely to fall below $1,200 next year. Lists were judged by the share of next year's new major donors they held at 1,000 names, tested on years the models had never seen.

## The group's solution

Each of us built an individual modeling notebook. Because they used different populations, training windows, and tests, the four sets of results could not be compared. We agreed on 22 shared decisions and rebuilt the work as one group notebook, with the rules for choosing a model written down before any results were run. After the instructor's review we added six more comparisons, each dated in the notebook and unable to change which model had already been chosen.

The solution is a five-step procedure, and the group notebook is one run of it.

1. Build the best list an officer could make by hand, and test whether a model beats it.
2. Rank by expected dollars and check whether that changes the list.
3. Read the right list length off a curve of return against list size.
4. Repeat steps 1 and 3 for keeping current major donors.
5. Put both lists in dollars per name worked, and decide which call comes next.

![Officer rule versus model](assets/rule_vs_model.png)

| Question | What the course data showed |
|---|---|
| Does a model beat a hand-built rule? | Today's sort found 75.4% of next year's new major donors, the model 82.1%, and an officer rule 81.6%. The rule puts former major donors first, then sorts by last year's giving, with ties broken by years of giving. Model and rule tied, and in the FY2025 influx year the rule held at 81.5% while the model fell to 69.1%. |
| Does ranking by expected dollars help? | It kept 98% of the same names and found no more donors or dollars. |
| How long should the list be? | The first 250 names held 85% of the new major donors and 89% of the dollars that 1,000 names held. Names 501 to 1,000 added about two a year. |
| How fast do major donors leave? | 57% fell below $1,200 the next year, 78% of first-time major donors against 49% of repeat ones. New major donors added $111,440 a year over their prior giving, while donors who were already major gave a net $112,601 less. |
| Who should stewardship call first? | First-time major donors, to keep the most donors. To keep the most dollars, rank by chance of dropping times giving. A two-number lookup table did as well as the model, and its first 25 names held 52% of a year's lost major giving. |
| Which call comes next? | In backtest giving, the first 25 at-risk major donors carried $2,237 per name against $288 for the first 250 prospects. The order held even if stewardship kept only a quarter of that giving. |

Our recommendations to PBS Utah were to rerun the notebook on its real records with the officer rule as the bar, set list sizes from the curves each year, and test stewardship with a random holdout group so it can learn how much giving a call actually keeps.

## My contribution

My individual EDA ([eda_donor_prediction.qmd](eda_donor_prediction.qmd)) took the nine-table release from raw files to modeling recommendations.

- I found that major giving was far rarer than the business case assumed, about 0.32% of donors and 7.7% of donor revenue against the roughly 1% and 19% in the problem statement.
- I showed that a ranking on prior-year giving alone already put 83% to 91% of next-year converters in the top 10% of donors, which made it the bar any model had to beat.
- I found that former major donors who had lapsed were 0.6% of eligible donors but 51% of next-year converters. That fact later became the first step of the officer rule.
- I removed copy rows with content-based rules, including 36,044 payments and 216,128 legacy gifts, and excluded six snapshot fields that would have leaked the outcome.
- I proposed ten revisions to the business problem statement, including replacing the 25% recall target with beating the prior-year baseline.

![Annual giving distribution](assets/giving_distribution.png)

My individual modeling notebook ([modeling_donor_prediction.qmd](modeling_donor_prediction.qmd)) screened 21 model families with time-based backtests and paired, couple-clustered bootstrap intervals. I wrote every decision rule before running the comparison it governed. An L1 logistic regression found 82.8% of test-year converters against 75.4% for the prior-year ranking, a gain of 7.4 points with an interval of 2.6 to 12.3. Because simulated officer contact flattered the test years, I also tested the model on FY2018 to FY2021, before the cultivation program, where the gain shrank to 2.7 points (0.3 to 5.3). The notebook also covers 3 and 5 year outcomes, giving tier, a retention model PBS Utah asked for, and an FY2026 working queue.

In the group work, the group notebook credits me with the validation code, the practice of setting decision rules before results, the checks prompted by the data release notes, the 3 and 5 year projections, and the tier comparison. My L1 logistic regression was one of the four candidate models. I also implemented the six comparisons added after the instructor's review, which produced the officer-rule, list-length, and next-call results above, and I drafted the presentation storyline and deck.

## Business value

On this data, PBS Utah would not need to buy or maintain a model to get a better call list. The officer rule takes a few columns in a spreadsheet, and it held up in the influx year when the model did not. The list-length curve suggests about 500 names is enough for close work, which frees officer time for the donors already giving $1,200 or more. That matters because those donors are leaving about as fast as new ones arrive, and the first few dozen at-risk names carry far more giving per name than the best prospects.

The numbers come from a synthetic release, so the value that carries over is the procedure. Run on real records, the same notebook will tell PBS Utah whether a model earns its cost, how long each list should be, and which call to make first. My individual notebook also sets expectations. Even a perfect prospect list would bring in about $96,000 a year in conversion-year giving, so finding new major donors cannot close a $2 million gap alone.

## Difficulties along the way

- The data is synthetic, and the cultivation tables were invented. Simulated officer contact inflated conversion in the test years, so we added a test on the years before the program.
- The outcome is rare, about 0.15% of eligible donors a year, with only 134 converters across the test years. Intervals were wide, and several comparisons ended in ties we had to report as ties.
- The four individual notebooks answered slightly different questions, so their headline numbers could not be compared. We had to line them up side by side and agree on 22 shared decisions before the group notebook could be built.
- The release contained traps: copy rows with one link removed, snapshot fields that leaked the outcome, a "Legacy" value with no documented meaning, and a funding-cut influx that nearly doubled first-time donors in FY2026.
- Our first benchmark was too easy. The instructor's review asked what an officer could do without a model, and the answer changed the headline from "the model wins" to "a rule ties the model." We handled the new comparisons as dated amendments so they could not be used to pick a different winner.
- Compute was slow. The first full render of my individual notebook took about 14 hours, so I cached model fits to keep later renders near 15 minutes.

## What I learned

- A model should be compared with the strongest simple alternative, and the obvious baseline is rarely that. Building the best hand-made rule first would have saved us a round of revisions.
- Writing decision rules before seeing results kept the analysis honest when results were close. It also made a tie easy to explain to a non-technical audience.
- Results land better as decisions. "List 1,000 donors" and "82% recall" meant less to PBS Utah than "the first 250 names do most of the work" and "this call is worth more per name than that one."
- Time-based validation matters for donor data. One unusual year was enough to separate a rule that generalizes from a model that had only seen calm years.
- I used Claude Code to draft code and prose, and I learned how to check its work. The evaluation code had to reproduce the group EDA's published benchmarks to the decimal before any model was compared, and assertions stop a render when a sentence no longer matches its numbers. Reading the output closely caught a bug that had attached the wrong reasons to donors on the working queue. Each notebook has an appendix on AI use.

## Interview talking points

- Why we recommended a spreadsheet rule over our own model, and how we decided a 0.5-point gap was a tie.
- How a block of about 1,450 donors who all gave exactly $250 explained why today's sort underperformed, and why ordering them by years of giving fixed it.
- How I prevented leakage: features built only from data dated before June 30, snapshot fields excluded, and officer-contact flags used in training but switched off for scoring.
- How we turned two separate lists, prospects and at-risk donors, into one order of work by putting both in dollars per name.
- How we presented results from synthetic data honestly, as a procedure the client can rerun.

## Repository contents

```
MSBA-Capstone-Case-Comp-Individual-Work/
├── README.md
├── eda_donor_prediction.qmd / .html        # individual EDA (source and rendered report)
├── modeling_donor_prediction.qmd / .html   # individual modeling (source and rendered report)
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
