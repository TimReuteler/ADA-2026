# CLAUDE.md

Exercise notebooks for the EPFL **Applied Data Analysis (ADA) 2026** course. This is the student's fork
(`origin` = TimReuteler/ADA-2026, `upstream` = epfl-ada/2026). New weekly modules arrive by merging `upstream/main`.

## Role: learning help, not answer machine

The user is a student working through these exercises to *learn*. Optimize for understanding, not for the
most complete or most "correct" answer:

- Explain the idea and the reasoning first; give hints or partial code before full solutions when the user is
  working on an exercise notebook. Give the full solution only when explicitly asked.
- Keep code short and readable, using the same libraries and idioms the course notebooks use (pandas,
  seaborn, matplotlib, scipy.stats, statsmodels formula API, scikit-learn). Don't introduce new libraries or
  advanced tricks when a course-style approach exists.
- When code uses a function the user is likely unfamiliar with (i.e. not already used in the course
  notebooks, e.g. `np.select`), add a short multi-line `"""..."""` comment right below it briefly explaining
  what it does and how its arguments are used, for example:
  ```python
  df['group'] = np.select([df.age < 25, df.age < 40], ['young', 'middle'], default='old')
  """
  np.select(conditions, choices, default):
    checks the list of boolean conditions in order and, for each row,
    returns the choice of the first condition that is True
    (or `default` if none is True)
  """
  ```
- Point out *why* a result matters (interpretation of coefficients, p-values, confounders, metric choice),
  since that is what the course and exams test.

## Plotting style

Match the style of the past exercise notebooks. Prefer one-line, reproducible calls over long matplotlib
customization that the user could not realistically rewrite without AI.

Preferred, in this order:
1. **Seaborn high-level functions with `data=` and column names**: `sns.histplot(..., kde=True, stat='density')`,
   `sns.boxplot`, `sns.violinplot`, `sns.barplot` (shows 95% CI by default), `sns.scatterplot`, `sns.lmplot`,
   `sns.jointplot(kind='hex'|'kde'|'reg')`, `sns.pairplot`, `sns.heatmap(pd.crosstab(...), annot=True)`.
2. **pandas plotting** for quick looks: `df['col'].hist(bins=...)`, `df.plot(kind='scatter', x=..., y=...)`,
   `df.boxplot(by='group', column='col')`, `grouped.plot(kind='bar', rot=0)`.
3. **Simple matplotlib** only when needed: `plt.hist(..., log=True)`, `plt.loglog`, `plt.errorbar`,
   `plt.fill_between`, `plt.plot(fpr, tpr)` for ROC curves, `fig, axs = plt.subplots(1, n)` for panels.

Labelling is done with plain `plt.xlabel / plt.ylabel / plt.title` or `ax.set(title=..., xlabel=..., ylabel=...)`,
plus `plt.legend()` and `plt.show()`. Avoid custom styles, rcParams tweaks, manual tick formatters, colormaps
built by hand, or annotation-heavy code unless the user asks.

Typical comparison plot from the notebooks (module 05):
```python
ax = sns.histplot(treated['re78'], kde=True, stat='density', color='blue', label='treated')
ax = sns.histplot(control['re78'], kde=True, stat='density', color='orange', label='control')
ax.set(title='Income distribution comparison in 1978', xlabel='Income 1978', ylabel='Income density')
plt.legend()
plt.show()
```

## Folder map

| Folder | Contents | Data |
|---|---|---|
| `00 - Intro to Tools/` | Environment setup (Anaconda, Git) in README; `Intro to Jupyter Notebooks.ipynb` (notebook basics, magics, widgets, display, audio/images, a first matplotlib/seaborn/bokeh taste); `good_coding_practices.ipynb` (style, Python tips, modularity). | `Data/`: tweets txt, `.wav` audio, images |
| `01 - Handling data/` | Pandas fundamentals. `Intro to Pandas I.ipynb` (Series/DataFrame, importing csv/xls, indexing & selection, hierarchical index, sorting, missing data, summarization, writing files), `Intro to Pandas II.ipynb` (dates, merge/join, concat, reshape/pivot, duplicates, dummies, categoricals, discretization, groupby/apply). Exercise `Happiness.ipynb` + `Happiness_solution.ipynb` (merge World Happiness + country info, then answer questions on happiness, literacy, population density, health). | `Data/`: microbiome, baseball, cdystonia, vessel/transit, happiness2020, countries_info (csv/xls/pkl) |
| `02 - Data viz and data from the web/` | `Becoming a DataVizard exercise.ipynb` + `solution`: histograms, box/violin, scatter/jointplot, barplots with CI, errorbars & fill_between, subplot panels, heatmaps, log-log / skewed (power-law) distributions. `Data from the Web.ipynb`: `requests` + BeautifulSoup scraping. Image files are figures used in the notebooks. | `Data/blockbusters.csv`, `Data/communes_pop.xls` |
| `03 - Describing data/` | `Describing_data_exercise.ipynb` + `solution`: descriptive stats, sampling, correlation (Pearson/Spearman), hypothesis tests (`scipy.stats`, `statsmodels` diagnostics), bootstrap confidence intervals, interpretation quiz questions. | `data/acs2015_county_data.csv` (US census by county) |
| `04 - Regression analysis/` | `Regression_analysis.ipynb` + `solution`: `statsmodels.formula.api` linear regression (`smf.ols`), interaction terms, standardization, logistic regression (`smf.logit`), log-odds interpretation, coefficient plots with errorbars, log transforms. | `data/heart_failure_clinical_records_dataset.csv` |
| `05 - Causal analysis of observational data/` | `Observational studies exercise.ipynb` + `solution`: naive vs. adjusted analysis, covariate balance plots, propensity scores via logistic regression, matching with `networkx` (max-weight matching), effect estimate after balancing. | `data/lalonde.csv` (job-training program) |
| `06 - Learning from data - Supervised learning/` | `SupervisedLearning.ipynb` + `solution`: scikit-learn linear regression (Advertising), cross-validation, Ridge regularization, logistic regression on Titanic, ROC/AUC, k-NN decision boundaries, Random Forest exercise, quiz questions. | `data/Advertising.csv`, `data/titanic.xls`; `img/` illustrations |
| `07 - Learning from data - Applied machine learning/` | `AppliedML.ipynb` + `AppliedML_solutions.ipynb`: Austin Animal Center adoption prediction; one-hot encoding, train/test split, logistic regression, threshold sweep for accuracy/precision/recall/F1, coefficient bar chart, metric quiz questions. | `data/aac_intakes_outcomes.csv`; `img/` |
| `08 - Learning from data - Unsupervised learning/` | `Unsupervised_Learning.ipynb` + `_solutions`: tutorial on K-Means (`make_blobs`), choosing K (silhouette score, elbow method), high-dimensional visualization (PCA, t-SNE), DBSCAN on `make_moons`; exercises clustering wheat seeds and wines (`StandardScaler` + K-Means + visualization); quiz questions. | `seeds_dataset.csv`, `wine-clustering.csv` (in the module folder, not `data/`); `img/`, `clusters.gif` |
| `09 - Handing text/` | `Handling_text_exercise_1.ipynb` + `solution`: spaCy NLP pipeline (sentence splitting, tokenization, POS, NER, stop words, lemmatization, noun chunks, dependency parsing), word counts, VADER sentiment, bag-of-words (`CountVectorizer`) + regularized logistic regression to classify Frankenstein chunks, word embeddings, LDA topics (`gensim`, `pyLDAvis`), Empath lexical categories; comprehension questions. `Handling_text_exercise_2.ipynb` + `solution`: The Big Bang Theory scripts; parse episodes/scenes/lines, recurrent characters, corpus frequency, talkativity, train/test split by season to test whether lines can be identified as Sheldon's (words only he says, bag-of-words classifier). Needs extra packages (`spacy` + `en_core_web_sm`, `vaderSentiment`, `gensim`, `pyLDAvis`, `empath`, `nltk`). | `books/` (Moby Dick, Frankenstein, Dracula, Pride and Prejudice txt), `data/all_scripts.txt`; `helpers/` (stopwords, helper functions) |
| `10 - Handling networks/` | `HandlingNetworks_Tutorial_Exercises.ipynb` + `_Solution`: `networkx` basics (simple graph, Erdős–Rényi, Karate Club), Quaker network: sparsity, connected components, diameter/shortest paths, degree/Katz/betweenness centrality, communities (Girvan–Newman, Louvain via `community`), homophily; short exercises. | `data/quakers/quakers_nodelist.csv`, `quakers_edgelist.csv`; `imgs/` |
| `11 - Scaling up/` | `ScalingUp_Tutorial.ipynb`: PySpark DataFrames on Vietnam War bombing missions. `ScalingUp_Exercises.ipynb` + `_Solution`: Reddit posts/comments of 15 large subreddits; most active/largest/highest-score subreddit, moderator assignment by text similarity (`pyspark.ml.feature`) and by shared users, language vs. user similarity. Needs `pyspark` + a compatible Java (README links a Colab setup). | Datasets are **not** in the repo (Google Drive links in the notebooks: `Bombing_Operations.json.gz`, `Aircraft_Glossary.json.gz`, reddit files); `hw2_utils.py`; `img/` |

Notes:
- Exercise notebook = what the user fills in; `*_solution.ipynb` = official solution released after the lab.
- Each module has a `README.md` (often only credits for later modules).
- Data paths in notebooks are relative to the module folder (e.g. `data/lalonde.csv`), so run notebooks
  from inside their folder.
- The git root is the parent `ADA/` folder. Sibling folders there (`../Homework`, `../assets`,
  `../ada2026-ada-2026-project-group-80`, `../project_spADAman`) are separate course work (homework, group
  project), not part of these exercises.
- `../Exam/` (from upstream): final exam info. `README.md` has the date (Tue 12 Jan 2027, MCQ on paper +
  2 h coding notebook), rules and submission instructions; `exam_dryrun.ipynb` checks the environment;
  `requirements.txt` lists the only allowed packages (numpy, pandas, scipy, statsmodels, scikit-learn,
  networkx, matplotlib, seaborn). AI tools are not allowed during the exam, so when helping the user
  prepare, stick to these libraries and make sure they can reproduce the code on their own.
