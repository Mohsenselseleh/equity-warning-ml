# equity-warning-ml
Does Machine Learning Improve Early Warnings of Explosive Equity Prices? Evidence from Ten Markets
Mohsen Selseleh · Research code, input data and forecast results

The study compares five ways to forecast the onset of explosive equity prices 4–12 months ahead. The main evaluation covers 2,313 market-months in 2005–2024, including 115 positive cases. The signal-only logistic model achieves 0.184 average precision, compared with 0.192 for the five-predictor logistic model.
Start here
Use Python 3.12 in a fresh environment. From the extracted repository root, run
python -m pip install -r requirements.txt
python code/check_scores.py
python -m jupyterlab
Open [Paper1.ipynb](code/Paper1.ipynb) in JupyterLab and select Run All Cells. Keep the folder structure intact. The notebook reads the saved monthly prices by default (FROZEN = True). No FRED account or Baa download is needed for the main analysis. Set FROZEN = False only to refresh prices from FRED. Revisions can change results.

Each run creates an equity_... directory and ZIP in the notebook working directory. The notebook checks the test statistic, forecast labels and decomposition. The repository version clears saved outputs, points to the included data and uses scikit-learn 1.6.1 as reported in the manuscript.
Find the results
Manuscript	Where to look
Table 2	[Full-sample tests](replication/gsadf.csv)
Table 3	Run the separate size check below with all 400 replications
Tables 4–6	[Sample](replication/sample.csv), [scores](replication/main_scores.csv), [intervals](replication/intervals.csv) and [episode leads](replication/main_events.csv)
Tables 7–8	[Policy losses](replication/policy.csv) and [review capacity](replication/capacity.csv)
Tables 9–10	Files ending in _scores.csv and [slot comparisons](replication/slot_comparisons.csv)
[Replication outputs](replication/) come from running the main analysis on the archived prices. The [earlier archive](results/) contains a separate quick run with extra specifications. Its simulation files are preliminary. Use the standalone size check for Table 3.

For the main comparison, use [b1_d3.csv](results/b1_d3.csv). Its five baseline forecast columns match the regenerated predictions across all 2,313 rows. The older results/main.csv differs in some random forest probabilities. The pinned scikit-learn version follows the manuscript.

Coverage of supplementary analyses. The original fitting code for the extra market-indicator and US macroeconomic specifications in Section 4.5 was absent from the supplied notebooks. Their forecasts are available. The included [score check](code/check_scores.py) recomputes average precision, AUROC, Brier scores and sample counts for 13 models across six designs from archived predictions. It does not refit those models.
Browse the data
File	Contents
[prices.csv](data/prices.csv)	Monthly equity indices for Australia, Brazil, Switzerland, Germany, France, the United Kingdom, India, Japan, South Korea and the United States. Coverage varies by market. Blank entries indicate missing values.
[sources.csv](data/sources.csv)	FRED series identifiers, links, retrieval timestamps and coverage from the original archive
[FEDFUNDS.csv](data/FEDFUNDS.csv)	Monthly effective federal funds rate, percent
[results](results/)	Archived model outputs, event dates, test statistics, model scores, loss comparisons, Shapley results and quick simulations. See [run details](results/run.txt).
The three data files preserve the supplied copies. Consult each series' source and reuse terms. No additional rights to third-party data are granted here.
Run the size check
From the repository root with Python 3.12, in a fresh virtual environment, run
python -m pip install -r requirements.txt
python code/size_check.py --stop 2
python code/size_check.py
The first simulation command tests two seeds. The second resumes through all 400 seeds. Alternatively, open [the notebook](code/size_check.ipynb) in Jupyter or Colab and run all cells. The script is a standalone export of that notebook with a command-line stop option.

Both versions simulate 540 months of 21 trading days and compare month-end prices with monthly averages using 199 bootstrap draws. No external data are required. The summary and per-seed checkpoints appear in size_check_T540_B199_D21_v1/ under the working directory. Use a fresh directory after changing the algorithm. Only the global rejection rate measures GSADF test size.
Retrieve the Baa spread locally
Run python code/download_BAA10Y.py with internet access to save the current daily FRED BAA10Y series to data/BAA10Y.csv. The script refuses to overwrite a previous download. Keep this file local. A fresh download may differ from the historical vintage.

The archive omits the spread file and removes the BAA10Y column from six monthly prediction tables (b1 and b6 at d3, d6 and d9). Model predictions are preserved. The downloader does not reconstruct the original monthly transformations.
