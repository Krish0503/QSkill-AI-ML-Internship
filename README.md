# QSkill AI/ML Internship

**Krish Barman · AI/ML Intern · 1 May–1 July 2026**

During my virtual AI/ML internship at QSkill, I completed two projects. The housing project uses regression on tabular data, and the spam project uses binary classification on text.

## Projects

| Project | Problem | Approach | Recorded test results |
| --- | --- | --- | --- |
| [House Price Prediction](house-price-prediction/) | Estimate the median home value for a California census block group. | LightGBM regression with eight features from the California Housing dataset. | R² **0.8376**, RMSE **0.4614** |
| [Spam Classification](spam-classification/) | Classify an SMS message as spam or ham (legitimate). | TF-IDF text features and Multinomial Naive Bayes. | Accuracy **96.68%**, spam F1 **85.93%** |

The metrics come from the saved notebook outputs. Each notebook uses an 80/20 train/test split with a random seed of 42.

## Run the notebooks

From the repository root, create a virtual environment and start JupyterLab. These commands work in Windows PowerShell without activating the environment.

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m jupyterlab
```

Open either project folder in JupyterLab, open `main.ipynb`, and run **Restart Kernel and Run All Cells**. The housing notebook downloads its dataset on the first run. The spam dataset is included in its project folder.

## Internship credentials

- [Certificate of Completion](credentials/completion-certificate.webp)
- [Letter of Recommendation](credentials/letter-of-recommendation.webp)

QSkill issued both documents on 5 July 2026.
