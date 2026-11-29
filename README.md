# Credit Scorecard for Home-Equity Loans

This project builds a credit scorecard: a points table that gives each loan applicant a score, where a higher score means a lower chance of defaulting. It uses the public HMEQ dataset of 5,960 home-equity loans, about 20% of which went bad (defaulted). The final scorecard uses 6 characteristics and separates good and bad loans well on unseen test data (Gini 0.78, KS 0.62), and its scores stayed stable between the training and test data (PSI 0.0021).

## Key results

| Measure | Train | Test | What it means |
|---|---|---|---|
| Gini | 0.8042 | 0.7811 | How well the score ranks bad loans below good ones (0 = random, 1 = perfect) |
| KS | 0.6485 | 0.6165 | The largest gap between how bads and goods are spread across the scores (higher = better separation) |
| PSI vs test | | 0.0021 | How much the test scores shifted from training (under 0.1 = stable) |
| PSI vs simulated sample | | 0.0755 | The shift for a made-up "next year" group with extra applicants whose debt-to-income is missing (under 0.1 = stable) |
| Number of characteristics | 6 | 6 | Pieces of applicant information the scorecard uses |

Train and test results are close, so the scorecard is not just memorising the training data.

The simulated "next year" sample is deliberately riskier (27.05% bad rate). Its share of customers in the lowest score band rose from 10.62% to 16.84%, which pushed PSI up to 0.0755. That is still under 0.1, but it is the kind of early warning a monitoring report would flag.

## Choosing a cut-off score

A lender approves applicants who score **at or above** a chosen cut-off. The table shows what each cut-off would have meant for the 1,788 test loans (1,431 goods and 357 bads):

| Cut-off score | Approved | Bad rate among approved | Bads declined | Goods declined | Approved goods / bads |
|---|---|---|---|---|---|
| No cut-off (approve everyone) | 100.00% | 19.97% | 0.00% | 0.00% | 1,431 / 357 |
| 440 | 94.80% | 16.05% | 23.81% | 0.56% | 1,423 / 272 |
| 460 | 90.83% | 13.24% | 39.78% | 1.54% | 1,409 / 215 |
| 480 | 86.02% | 11.05% | 52.38% | 4.40% | 1,368 / 170 |
| 500 | 80.65% | 8.53% | 65.55% | 7.83% | 1,319 / 123 |
| 520 | 74.38% | 6.99% | 73.95% | 13.56% | 1,237 / 93 |
| 540 | 66.50% | 5.47% | 81.79% | 21.45% | 1,124 / 65 |
| 560 | 52.96% | 3.91% | 89.64% | 36.41% | 910 / 37 |
| 580 | 36.63% | 1.37% | 97.48% | 54.86% | 646 / 9 |
| 600 | 18.06% | 0.93% | 99.16% | 77.64% | 320 / 3 |

**How to read it:** at a cut-off of 520, the lender would approve 74.38% of applicants. The bad rate among those approved would drop from 19.97% to 6.99%, and 73.95% of the bad loans would be declined, at the cost of also turning away 13.56% of good customers. Higher cut-offs mean fewer bad loans but fewer customers too. The right cut-off depends on the lender's appetite for risk versus growth. The full table, every 10 points, is in `outputs/cutoff_table.csv`.

## Top risk drivers

The training data has an average bad rate of 19.9%. These four characteristics separated good and bad loans most strongly (highest Information Value), and all four are in the final scorecard:

1. **Missing debt-to-income ratio:** applicants with no debt-to-income figure had a **62.5%** bad rate (880 loans). Applicants with a ratio up to about 40 had bad rates of only 4.7%–7.0%.
2. **Late payments on existing credit:** applicants with 2 or more delinquent credit lines had a **57.3%** bad rate, compared with 13.9% for those with none.
3. **Major negative credit reports:** applicants with 2 or more derogatory reports had a **61.0%** bad rate, compared with 16.5% for those with none.
4. **Missing property value:** applicants with no property value recorded had a **91.9%** bad rate, but this is a small group (74 loans).

Note on the first driver: its Information Value (1.8054) is unusually high, and most of it comes from the "missing" group. Before using this in practice, it would be worth checking *why* the figure is missing. If it reflects how defaulted loans were recorded rather than something known at application, it would overstate the scorecard's power.

## Which characteristics were left out, and why

**Final scorecard (6):** debt-to-income (DEBTINC), delinquent credit lines (DELINQ), derogatory reports (DEROG), property value (VALUE), age of oldest credit line (CLAGE) and job type (JOB).

**Excluded before modelling for business reasons.** These passed the Information Value screen, but their bad rates don't follow a pattern that makes business sense, so their points would be hard to justify:

| Characteristic | Bad rate across its bins (low to high) | Reason |
|---|---|---|
| Years in current job (YOJ) | 22.5%, 24.6%, 16.4%, 22.4%, 16.4% | Zig-zags, with no consistent trend |
| Number of credit lines (CLNO) | 23.7%, 17.7%, 18.1%, 16.3%, 22.6% | Zig-zags (falls, then rises again) |
| Combined loan-to-value (CLTV) | 21.7%, 18.5%, 19.4%, 20.2%, 13.7% | The most highly borrowed group has the lowest bad rate, which goes against business logic |

**Dropped by the model** because they added nothing once the other characteristics were included (p-value above 0.05): mortgage balance (MORTDUE, p = 0.571), loan amount (LOAN, p = 0.137) and recent credit enquiries (NINQ, p = 0.085).

**Dropped as too weak:** loan purpose (REASON), with an Information Value of 0.0111, below the 0.02 minimum.

## Method

- **Split:** the loans were divided 70/30 into training (4,172) and test (1,788) sets, keeping the same bad rate in both. Everything was learned on the training set only.
- **Binning:** each characteristic was grouped into up to 5 equal-sized bins (counts such as late payments use 0 / 1 / 2+). Small bins were merged, and missing values kept their own bin because "missing" can itself signal risk.
- **WoE / IV:** Weight of Evidence measures how much safer or riskier each bin is than average, and Information Value measures how useful each characteristic is overall. Characteristics with an IV below 0.02 were dropped.
- **Logistic regression:** 3 characteristics were first excluded for business reasons (see above). A statistical model was then fitted on the WoE values, and characteristics with the wrong sign or no significant effect were removed one at a time, leaving 6.
- **Score scaling:** the model was converted to points, so that 600 points means odds of 50 goods to 1 bad, and every extra 20 points doubles those odds (PDO 20).
- **Validation:** the scorecard was checked on the test set with Gini, KS, a gains table (bad rate by score band), a cut-off table (approval rate vs bad rate) and PSI (score stability).

## What's in this repo

- `data/hmeq.csv`: the input data (5,960 loans)
- `notebooks/scorecard.ipynb`: the full analysis, step by step, with a short explanation and the output of each step
- `outputs/`: the result tables as CSV files
  - `model_summary.csv`: headline results (Gini, KS, PSI)
  - `iv_summary.csv`: every characteristic's IV, whether it was kept, and why
  - `characteristic_analysis.csv`: counts, bad rates and WoE for every bin
  - `scorecard_points.csv`: the final scorecard (points per bin)
  - `gains_table.csv`: bad rate by score band on the test set
  - `cutoff_table.csv`: approval rate and bad rate at every cut-off score, in steps of 10 points
  - `psi_table.csv`: score stability by band
- `requirements.txt`: the Python libraries needed
- `README.md`: this file

## How to run

1. Install Python 3, then install the libraries:
   ```
   pip install -r requirements.txt
   ```
2. Open the notebook:
   ```
   jupyter notebook notebooks/scorecard.ipynb
   ```
   (or open it in VS Code)
3. Choose **Run All**. The notebook reads `data/hmeq.csv` and rewrites the CSV files in `outputs/`.

## Limitations

- **Different product:** these are consumer home-equity loans, not truck finance, so the risk drivers and cut-offs would not carry over directly.
- **Approved loans only:** the data only includes loans that were granted, so we don't know how rejected applicants would have performed.
- **No dates:** the data has no application dates, so the scorecard could not be tested on a later time period (an out-of-time test).
- **Simulated drift:** the "next year" PSI test uses a made-up sample built from the test data (all applicants with missing debt-to-income plus half of the rest), not real future applicants.
- **Small sample:** 5,960 loans is small for a scorecard. Some bins hold only a few hundred loans (or fewer), so their points are less certain.

## About this project

Built with AI-assisted coding (Claude Code). I checked the WoE and IV calculations independently against Excel.
