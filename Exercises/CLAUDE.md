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
- For every function that matters for the exam, add a short multi-line `"""..."""` comment right below
  it, even if earlier course notebooks already used it. Say what it does, its key arguments and what it
  returns. These strings are the raw material for the coding cheat sheet (see "Exam preparation"), so
  write them to be understood without the surrounding notebook. For example:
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

## Don't copy the official solutions

The `*_solution.ipynb` files are for checking work, not a template. The user often prefers a different
approach from the course's. The style of their own answers (series 01–06 and on) is the reference.

- **Check only:** read a solution to verify a result or find a mistake in the user's answer. Never build
  suggested code from it, and don't paste its code or wording.
- **The user's approach wins:** if their answer is correct but the solution does it differently, keep
  theirs. Mention the other approach in one line only if it's useful for the exam, as an
  "alternative is to use ..." note.
- **Simplest, most intuitive version first:** "same libraries and idioms as the course" means the same
  *tools* (pandas, seaborn, statsmodels, scikit-learn), not the solution's exact code.

### The user's style (from their answers in 01–06)
- Small named steps: intermediate variables (`set_A`, `treated_df`, `yearly_stats`), a short `#` comment
  before each step.
- Pandas chains are fine inside parentheses, one method per line, with each step explained in a
  `"""..."""` note right below.
- No copy-pasted repetition: use a list of columns (`df[cols] = ...`) or a simple `for` loop
  (over states, over parameter values, with `iterrows` when going row by row).
- `"""..."""` notes also hold the reasoning behind a choice and working alternatives kept for reference.
- Quick sanity checks: `display(df.head())`, `len(...)`, `pd.crosstab(...)`. Results printed with
  f-strings (`f"{x:.2f}"`).
- Interpretations go in a markdown cell, as short bullets with the key numbers in bold: coefficient,
  p-value, CI, `exp(coef)` as an odds factor, effect size (Cohen), plus caveats (sample size, "holding X
  constant", correlation ≠ causation).
- Quiz answers: "Answer: b) because ...", then one line on why each other option is wrong.

### Preferred idioms (one way per task, used consistently)
The course notebooks often do the same thing in several ways. Stick to these, in suggestions,
corrections and code checks alike, unless the user decides otherwise:
- **Whole-column operations instead of loops** when the same operation applies to every column or row
  (e.g. standardization: `(X - X_train.mean()) / X_train.std()`).
- **Plot arrays in one call** with `[:, 0]` / `[:, 1]` slicing, not a loop over points
  (e.g. centroids: `plt.scatter(centers[:, 0], centers[:, 1], ...)`).
- **Reassign instead of `inplace=True`**: `df = df.dropna()`.
- **0/1 labels**: `(df["col"] == value).astype(int)`.
- **Train/test split without sklearn**: `df.sample(frac=0.8, random_state=...)` + `df.drop(index=train.index)`.
- **fit on train, transform/apply on test** (scaling, PCA); never use test-set statistics.
- **`fit_predict`** when only the labels are needed; **`fit` + attributes** (`labels_`, `cluster_centers_`,
  `coef_`) when more than one result is needed.
- **Counts / confusion matrix**: `pd.crosstab(...)`, shown with `sns.heatmap(..., annot=True, fmt="d")`.
- **Best setting from a sweep**: `values[np.argmax(scores)]`.
- **Collecting loop results**: a list of dicts turned into a DataFrame, one row per iteration:
  `results.append({"k": k, "score": score})`, then `results = pd.DataFrame(results)`; plot with
  `data=results` and column names.
- **Grid of plots over a parameter**: `fig, axs = plt.subplots(n_rows, n_columns)`, `axs = axs.flatten()`,
  `for i, value in enumerate(values)`, plot on `axs[i]`; hide unused subplots with `ax.axis("off")`.
  Template in the 08 notebook (below the DBSCAN eps grid).
- A `"""..."""` note never ends a cell (Jupyter would print it); end with `""";` or put the note higher up.

The cheat sheet (see "Exam preparation") is built from the user's answers and `"""..."""` notes, not from
the official solutions.

## Exam preparation

Final exam: Tue 12 Jan 2027 (details in `../Exam/README.md`). The user prepares in two steps:

1. **Now: finish series 07–11**, following the learning-help rules above.
2. **Then: a cheat sheet for the coding part**, built once all exercises are done.
   - Sources: the exercise notebooks 00–11, the user's answers, and above all the `"""..."""` strings.
   - Location: `../Revision/`, the user's own folder, which course updates never touch.
   - Format: written as a notebook or markdown, then exported to a printable PDF.
   - Organized by task, not by module: load & clean, plots, descriptive stats & tests,
     regression (statsmodels), causal analysis & matching, supervised learning & metrics,
     clustering & dimensionality reduction, text, networks. Tag each snippet with its
     source module, e.g. `[06]`.
   - Only packages from `../Exam/requirements.txt`. spaCy/gensim (module 09) and PySpark
     (module 11) are not in the exam environment: keep their scikit-learn/pandas parts
     (e.g. `CountVectorizer`, string methods) and leave the rest out.
   - Snippets short and course-style, with a one-line explanation, so the user can
     rewrite them without AI.
   - Still open: the exam README allows "lecture slides and lab notebooks" in the coding
     part but doesn't mention personal notes. Ask the course staff on Ed before relying on it.

**Out of scope: the MCQ (written) part of the exam.** The user prepares it entirely on their own.
Don't work on it, don't suggest MCQ summaries or theory sheets, and don't add MCQ material to the
cheat sheet. Focus only on the exercises and the coding part.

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
- `../Exam/` (from upstream): `README.md` has the exam rules and submission instructions;
  `exam_dryrun.ipynb` checks the environment; `requirements.txt` lists the only allowed packages (numpy,
  pandas, scipy, statsmodels, scikit-learn, networkx, matplotlib, seaborn). AI tools are not allowed
  during the exam, so stick to these packages (see "Exam preparation").
