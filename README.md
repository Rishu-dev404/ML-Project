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
