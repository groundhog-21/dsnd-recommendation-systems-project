# IBM Community Article Recommendations

This Udacity Data Science Nanodegree project explores how user–article interactions from the IBM Watson Studio community can support article recommendations. It implements four approaches: popularity-based recommendations, user–user collaborative filtering, content-based recommendations using article titles, and matrix factorization using SVD.

An additional comparison heatmap shows how the methods rank articles differently for a selected user and starting article. Throughout the analysis, recorded interactions are treated as evidence of engagement—not proof of preference or satisfaction.

The completed analysis, explanations, figures, and supplied checks are in [Recommendations_with_IBM.ipynb](starter/Recommendations_with_IBM.ipynb).

## Data and findings

The supplied dataset contains **45,993 interactions**, **714 articles**, and **5,149 user identifiers** after grouping 17 interactions with missing email values under `unknown_user`. Article titles provide the text for content-based recommendations; this version does not require a separate article-content file.

- User activity is strongly right-skewed: the median is **3 interactions**, the mean is approximately **8.93**, and the maximum is **364** per user.
- Article popularity is also concentrated: the most-viewed article, **1429**, has **937 recorded interactions**.
- Interaction counts include repeat visits. The binary user–article matrix instead records whether each interaction pair has ever been observed.
- All 714 articles in the supplied dataset have recorded interactions. This does not establish the size of the entire IBM platform catalog.

## Recommendation methods

| Method | Approach | Main limitation |
| --- | --- | --- |
| Popularity | Rank articles by total recorded interactions, including repeats. | Gives the same ranking to everyone; favors popular articles. |
| User–user collaborative filtering | Compare binary user histories using cosine similarity; recommend unseen articles from similar users. Break similarity ties using distinct-article activity, then prioritize eligible articles by total interaction counts. | Requires user history; sparse histories limit the evidence available. |
| Content-based recommendations | Apply TF-IDF to titles, reduce to 50 latent features, normalize, and fit KMeans with 50 clusters. Rank same-cluster candidates by distinct-user counts. | Short titles provide limited context; recommendations are restricted to one cluster. |
| SVD article similarity | Represent the user–article matrix with latent features and compare article vectors using cosine similarity with 200 components. | Requires interaction data; latent relationships are less directly interpretable. |

Popularity provides a fallback for new users. Initial topic or article preferences could support content-based recommendations, while richer histories support collaborative approaches. The notebook discusses these tradeoffs and possible hybrid strategies.

The neighbour tie-breaker uses **distinct articles**, matching the supplied validation example. Counting repeat interactions changes some neighbour rankings; the notebook documents this ambiguity in the starter instructions.

## Extra: comparing recommendation rankings

The heatmap compares all four methods for an existing user and an article from that user's history:

- Rows are the union of each method's **top three unseen recommendations**, giving at most **12 distinct articles**.
- Each cell shows the article's rank within that method's eligible candidate list, after excluding already-seen articles.
- Five blue shades represent ranks **1–5**; lower-ranked candidates have grey cells with their rank numbers.
- A dash means an article is **outside the method's candidate list**, rather than merely ranked low. For example, the content method only considers articles in the starting article's title cluster.

The comparison reveals that an article ranked highly by one method may rank much lower under another. It illustrates agreement and disagreement, not confidence or recommendation quality.

To explore another pair, change `comparison_user_id` in the history-display cell, run it, then choose an article from its output and set `comparison_article_id` in the heatmap cell. Keep a fixed valid pair when running the notebook from beginning to end.

## Project files

```text
dsnd-recommendation-systems-project/
|-- README.md
|-- requirements.txt                 # Pinned Python dependencies
|-- LICENSE.txt                      # Supplied educational-materials license
|-- .vscode/settings.json            # Interpreter and notebook working directory
|-- fonts/                           # Inter fonts and their license
|-- starter/
|   |-- Recommendations_with_IBM.ipynb
|   |-- my_charts.mplstyle           # Shared chart formatting
|   |-- project_tests.py            # Supplied validation helpers
|   |-- top_5.p                     # Expected popularity-test titles
|   |-- top_10.p
|   |-- top_20.p
|   `-- data/user-item-interactions.csv
`-- .venv/                           # Local environment; excluded from Git
```

Use the notebook in `starter/`, not an automatically generated checkpoint copy. The `.p` files are binary reference data used by the supplied tests and should remain beside the notebook.

## Run locally on Windows

The project was developed on **Windows 11 with Python 3.11.9**, using VS Code's Python and Jupyter extensions. The main libraries are pandas, NumPy, Matplotlib, scikit-learn, and ipykernel.

Clone the repository and enter its directory:

```powershell
git clone https://github.com/groundhog-21/dsnd-recommendation-systems-project.git
cd dsnd-recommendation-systems-project
```

In PowerShell at the project root, create a virtual environment if one does not already exist and install the dependencies:

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m pip check
```

If the Python launcher is unavailable, substitute the path to your Python 3.11 executable. These commands use the environment's interpreter directly, so activation is not required.

1. Open the repository root in VS Code.
2. Open `starter/Recommendations_with_IBM.ipynb`.
3. Select the kernel associated with `.venv/Scripts/python.exe`.
4. Restart the kernel and run all cells in order.
5. Review the test messages and figures, then save the notebook with its outputs.

The included VS Code settings use `starter` as the notebook working directory. In other notebook environments, use that same working directory so relative data, style, font, and test-file paths resolve correctly. The font setup cell registers the bundled Inter fonts and applies `my_charts.mplstyle`.

## Validation and interpretation

A fresh-kernel, top-to-bottom run completed during submission preparation, and its outputs were manually reviewed without reported problems. Additional checks for **user 4997 / article 593** verified all 48 displayed heatmap ranks or missing-candidate markers, along with the top-three row union, uniqueness, the 12-row limit, and exclusion of seen articles.

The notebook retains the instructor's assertions and validation calls. Some supplied checks print failure messages rather than raising exceptions, so review their output as well as execution errors. `project_tests.py` is a helper module, not a standalone test runner.

Passing these checks establishes consistency with the project references and verifies selected display behavior. It does not establish recommendation quality. The reconstruction metrics are calculated on the same matrix used to fit SVD; they are not held-out recommendation metrics. The selected 200 features are a practical starting point, not a proven optimum. Likewise, 50 clusters is a heuristic choice guided by the inertia curve.

Held-out evaluation could assess performance on unseen interactions. Online experiments and direct user feedback could help determine whether recommendations are relevant, useful, and satisfying. None of these measures alone guarantees recommendation quality. These evaluations are proposed future work, not completed experiments in this project.

## Attribution and licenses

The starter files and code, dataset, and supplied tests were provided through the Udacity classroom for the IBM recommendation-system project. This repository builds on those materials with completed implementations, analysis, and the comparison visualization.

See [LICENSE.txt](LICENSE.txt) for the supplied project license and [fonts/OFL.txt](fonts/OFL.txt) for the bundled Inter font license.
