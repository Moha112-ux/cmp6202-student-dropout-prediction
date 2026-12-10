# Student dropout prediction

Coursework for CMP6202 (AI and Machine Learning), 2026-27.

I'm using the UCI student dropout dataset to see whether a student's outcome (dropout,
still enrolled or graduate) can be predicted from what the university knows when they
enrol and after their first year. The idea is that a student support team could use
something like this to spot students who might drop out and contact them earlier.

## Data

The data is in `data/data.csv`. It's the original file from UCI, not changed.

- Predict Students' Dropout and Academic Success, UCI Machine Learning Repository
  (https://doi.org/10.24432/C5MC89)
- Licence: CC BY 4.0
- 4,424 students, 36 features, plus the `Target` column
- The file uses `;` as the separator, not `,`

Classes: Graduate 2,209, Dropout 1,421, Enrolled 794. It's quite imbalanced, so
I'm using a stratified split.

Dataset by Realinho, V., Vieira Martins, M., Machado, J. and Baptista, L. (2021).

## What's in here

- `data/data.csv` - the dataset
- `notebooks/student_dropout_analysis.ipynb` - the whole project: data checks, train/test split,
  EDA, pre-processing, logistic regression and random forest, grid search, cross-validation,
  and the final test-set comparison
- `figures/` - the charts and the test results table used in the report (the notebook
  recreates these when it runs)

## Running the code

1. Install Python 3.11 or newer.
2. Install the packages:
   ```
   pip install -r requirements.txt
   ```
3. Start Jupyter from the repo folder and open the notebook:
   ```
   jupyter notebook notebooks/student_dropout_analysis.ipynb
   ```
4. Run all cells (Kernel > Restart & Run All). It takes about 2 minutes, mostly the
   random forest grid search. The random seed is fixed (42), so you should get the same
   numbers as the report.

## Results (test set, 885 students)

| Model | Accuracy | Macro F1 | Dropout recall |
|---|---|---|---|
| Logistic regression | 0.73 | 0.69 | 0.68 |
| Random forest | 0.76 | 0.71 | 0.71 |

## Use of generative AI

The code in the notebook and the first draft of this README were written by Claude (Anthropic),
a generative AI assistant, to carry out my design decisions. Full details are in the
Declaration of Generative AI Use (Section 1.3) of the report.
