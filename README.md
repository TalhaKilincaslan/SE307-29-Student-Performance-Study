# Student Performance Data Study

**SE307 Programming with Python · Fall 2026–27 · SE307-29 · Individual**

## Members

| Name | Student no. | GitHub username |
|---|---|---|
| Talha Kılınçaslan | 230201040 | @TalhaKilincaslan |

## What the project does

This study explores mathematics grades using five charts. A linear regression model estimates final grades, and logistic regression flags grades below 10 out of 20. The analysis examines prediction errors and discusses the limits of applying these results to other schools.

## How to install and run

### VS Code on Windows

Install Python 3.13 and the Microsoft Python and Jupyter extensions in VS Code. For a fresh checkout, run these commands in PowerShell.

```powershell
git clone https://github.com/TalhaKilincaslan/SE307-29-Student-Performance-Study.git
cd SE307-29-Student-Performance-Study
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
code .
```

Open [the notebook](notebooks/project.ipynb). Choose **Select Kernel → Python Environments → .venv** and click **Run All**.

### Google Colab

Open the notebook from GitHub or upload the file to Colab. Restart the runtime and run all cells.

## Example output

The mathematics file contains 395 rows and 33 columns, with no missing values or exact duplicate rows. Final grades range from 0 to 20. Of the 395 grades, 130 (32.9%) are below 10 and 265 (67.1%) are at least 10. The 38 zero grades are included in these counts.

All five charts use the same 316 training rows. The other 79 rows are reserved for model evaluation.

| Training data | Finding |
|---|---|
| Final grades | The most frequent grade was 10 (46 students). |
| Weekly study time | The median was 12 for 5–10 hours and 11 for over 10 hours. The distributions overlap. |
| Past failures | 63 of 250 students with no past failures scored below 10, compared with 20 of 40 with one failure. |
| Absences | The linear correlation with the final grade was weak (r = 0.041). |
| Second-period grades | For 275 of 316 students, the final grade differed from the second-period grade by at most one point. |

### Predicting the final grade

On the 79 test rows, carrying G2 forward had the lowest mean absolute error (1.025 points). Linear regression improved on the training median (1.206 versus 3.367 points), but its error was about 0.18 points higher than using G2 alone. Two raw predictions fell outside the 0–20 grade range. Both were kept in the evaluation.

### Identifying grades below 10

Logistic regression correctly classified 73 of 79 test rows (92.4% accuracy). It flagged 23 of the 26 students below 10 and missed 3. Three other students were flagged incorrectly. Precision, recall and F1 were each 88.5%. The G2 rule caught the same number of low grades but produced five false alarms. The improvement amounts to two fewer false alarms on this split, so it needs confirmation on more data.

## Data

The notebook downloads the archive from UCI into memory and reads only `student-mat.csv`. An internet connection is required.

Cortez, P. (2008). [Student Performance](https://doi.org/10.24432/C5TG7T). UCI Machine Learning Repository. Mathematics subset, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

## Folder structure

- `notebooks/project.ipynb` — analysis and report based on the course template
- `requirements.txt` — Python dependencies for local development
- `README.md` — project overview, setup instructions and presentation link

## Who did what

Talha Kılınçaslan (@TalhaKilincaslan) is the sole student responsible for data analysis, modelling, documentation and presentation.

## External code, libraries and AI tools

| Tool | Purpose |
|---|---|
| SE307 course templates | Notebook and README structure |
| NumPy, pandas, Matplotlib, seaborn, scikit-learn | Notebook setup for analysis and modelling |
| ipykernel | Local Jupyter kernel |
| OpenAI Codex | Project planning, local environment setup, README and notebook drafts, data checks, train/test split, five charts, regression, classification, interpretation and tests |

## Presentation video

Google Drive link pending.
