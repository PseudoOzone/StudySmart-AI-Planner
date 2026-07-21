# StudySmart — Data-Driven Study Planner

A Streamlit dashboard that allocates study time using transparent formulas based on exam dates, self-reported confidence, available hours, and workload.

> **Status:** educational prototype. The current application is rule-based; it does not train a machine-learning model or call an LLM. Scores such as “risk,” “burnout,” and “readiness” are planning heuristics, not validated psychological or academic measures.

## Features

- Add, update, and delete subjects
- Track exam dates, planned hours, and confidence
- Allocate available study time across subjects
- Display heuristic risk and workload indicators
- Track confidence history
- Calculate an exam-readiness estimate
- Generate weekly hour targets
- Run a what-if study-hours simulation
- Show rule-based alerts and recommendations

## Tech stack

- Python
- Streamlit
- Pandas
- NumPy
- CSV-based local persistence

The repository does not currently use scikit-learn for model training despite older documentation referring to ML logic.

## How the planner works

The application calculates weighted scores from user-entered values. For example, urgency increases as the exam date approaches, while confidence and planned hours affect the displayed priority and workload indicators.

Because these weights are manually chosen, the outputs should be interpreted as explainable scheduling suggestions rather than predictions.

## Setup

```bash
git clone https://github.com/PseudoOzone/SmartStudy-AI-Planner.git
cd SmartStudy-AI-Planner

python -m venv .venv

# Windows
.venv\Scripts\activate

# macOS or Linux
source .venv/bin/activate

pip install -r requirements.txt
```

Run the Streamlit source file included in the repository:

```bash
streamlit run <streamlit-script>.py
```

For a conventional deployment, rename the main Streamlit source file to `app.py` and run:

```bash
streamlit run app.py
```

## Data storage

The prototype writes study-plan and confidence-history records to CSV files under a local `data/` directory.

This design is suitable for one local user. It is not safe for a shared hosted deployment because multiple users may read or overwrite the same files.

## Known limitations

- CSV loading uses broad exception handling, which can silently replace corrupted or malformed data with an empty table.
- The application should create and validate the `data/` directory before writing files.
- There is no authentication or per-user data isolation.
- Simultaneous writes can corrupt CSV files.
- The risk formula currently increases one score as daily study hours increase, while some explanatory text suggests the opposite. The formula and narrative should be reconciled.
- Normalization can divide by zero when all priorities or hour values are zero.
- Readiness values should be clipped and validated before mapping them into a 0–100 label range.
- Duplicate subject names can make update and delete operations affect multiple rows.
- “AI generated” and “AI interpretation” labels in the interface are rule-based text and should be renamed unless an actual model is added.
- Burnout cannot be inferred reliably from study hours and confidence alone.

## Recommended improvements

- move calculations into tested pure functions
- add input validation and duplicate-subject handling
- use SQLite for reliable persistence
- separate data by authenticated user for hosted deployments
- add unit tests for boundary values and empty datasets
- document every formula and weight
- calibrate planning recommendations through user studies before calling them predictive
- rename the UI to “data-driven” or “adaptive” rather than “AI-powered”

## Responsible use

The dashboard can help structure revision, but it should not be used to diagnose burnout, mental-health conditions, or academic ability. Users should adjust recommendations based on sleep, health, course difficulty, and professional guidance.

## License

Educational and personal use only unless a separate license file states otherwise.
