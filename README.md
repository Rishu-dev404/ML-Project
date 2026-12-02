# Student Result Prediction System

Streamlit app that predicts whether a student will **Pass** or **Fail**
from study hours, attendance, assignment score, and previous CGPA.

Model: `student_result_model.joblib` (Logistic Regression, scikit-learn 1.6.1)
Features expected, in order: `Study_Hours`, `Attendance`, `Assignment_Score`, `CGPA_3`

## Run it

```powershell
cd "E:\ML Project"
.venv\Scripts\streamlit run app.py
```

Or open the folder in VS Code and use **Terminal → Run Task** / the Run button —
`.vscode/settings.json` already points the editor at `.venv`.

## First-time setup (new machine / fresh clone)

```powershell
py -3.11 -m venv .venv
.venv\Scripts\python -m pip install --upgrade pip
.venv\Scripts\python -m pip install -r requirements.txt
```

## Troubleshooting

- **`ModuleNotFoundError` or a red squiggle under an import** → the wrong
  Python is selected. Pick `.venv\Scripts\python.exe`
  (`Ctrl+Shift+P` → *Python: Select Interpreter*).
- **`FileNotFoundError: student_result_model.joblib`** → the model file must
  sit in the same folder as `app.py`. The app now resolves the path relative
  to itself, so this should not occur.
- **Warning about version mismatch when loading the model** → reinstall the
  pinned versions: `.venv\Scripts\python -m pip install -r requirements.txt`
  (never let scikit-learn drift from the version that trained the model).
