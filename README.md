[README.md](https://github.com/user-attachments/files/36076882/README.md)
# Equitable-Recourse-in-Loan-Approval-Models
Equitable Recourse: Auditing and Mitigating the Disparate Cost of Counterfactual Explanations Across Demographic Groups in Loan-Approval Models

Code for the dissertation *Equitable Recourse: Auditing and Mitigating the
Disparate Cost of Counterfactual Explanations Across Demographic Groups in
Loan-Approval Models* (MSc Machine Learning and Artificial Intelligence,
Liverpool John Moores University).

The question is not whether a loan model rejects some groups more often, but
whether the advice it gives rejected applicants costs the same to act on. Each
notebook covers one part of that: measuring the cost gap, checking whether it
survives controls for legitimate risk factors, testing whether the advice is
attainable under a realistic effort budget, testing whether it still works
after the model is retrained, and trying to close the gap at the point where
recourse is generated rather than by touching the classifier.

## Notebooks

| Notebook | What it does | Runtime |
| --- | --- | --- |
| `01_data_and_models.ipynb` | Loads both datasets, fits the three classifiers, reports AUC, F1, Brier score and rejection rate | 5 min |
| `02_cost_audit_taiwan.ipynb` | Recourse cost by sex, marital status and education, then the same gap with risk factors controlled | 25 min |
| `03_feasibility_taiwan.ipynb` | Coverage under a bounded recourse budget, swept from 2 to 50 MAD units | 30 min |
| `04_stability_taiwan.ipynb` | Invalidation of issued recourse under ten bootstrap refits | 20 min |
| `05_fair_generation_taiwan.ipynb` | Penalized generation, swept over the penalty weight | 20 min |
| `06_ablation_taiwan.ipynb` | Four conditions separating targeting from extra computation | 15 min |
| `07_german_replication.ipynb` | Cost audit and stability on German Credit | 15 min |

Each notebook is self-contained: it loads its own data, fits its own models and
defines its own generator, so they can be run in any order or on their own.
Setup code is therefore repeated across notebooks by design.

Runtimes are rough, measured on a four-core CPU machine. Colab's free runtime
is slower, roughly by half again. No GPU is used.

## Running them

Upload a notebook to Google Colab and run all cells. Nothing needs editing;
the Taiwanese data is downloaded from the UCI archive at the top of each
notebook that uses it, and `xlrd` is installed in the first cell because Colab
does not ship it.

Locally:

    pip install -r requirements.txt
    jupyter notebook

Each notebook writes its results to CSV and its figure to PNG in the working
directory.

## Data

Both datasets are public and are downloaded by the notebooks themselves.

- **Default of Credit Card Clients** (Taiwan, 30,000 applicants, 23 features).
  UCI Machine Learning Repository, dataset 350.
  Yeh, I.-C. and Lien, C.-H. (2009). The comparisons of data mining techniques
  for the predictive accuracy of probability of default of credit card clients.
  *Expert Systems with Applications*, 36(2), 2473-2480.
- **Statlog German Credit** (1,000 applicants, 20 features). Hofmann, H. (1994),
  UCI Machine Learning Repository, dataset 144. Read here from a mirrored CSV
  that keeps the documented column names.

One caveat carries through the German results. Attribute 9 codes sex and
marital status in a single variable and has no category for a single woman, so
every marital comparison on that dataset is restricted to men and establishes
direction rather than magnitude.

## Reproducibility

The seed is 42 throughout, splits are stratified on outcome and the protected
attribute, and the counterfactual search is seeded per applicant. Figures and
coefficients reproduce; the search is stochastic, so individual costs move by a
small amount between runs and group-level effect sizes are stable to about the
second decimal.
