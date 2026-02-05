
# Heart Disease EDA & Demo

Comprehensive exploratory data analysis (EDA) and a small demo app for predicting heart disease using the `heart.csv` dataset.

## Table of Contents
- **Project**: Short project description
- **Files**: Key files in this repository
- **Dataset**: Source and column descriptions
- **Setup**: Install and run instructions
- **Usage**: Running the notebook and the demo
- **Findings**: Brief EDA highlights
- **Contributing**: How to contribute
- **License & Contact**: Project license and author

## Project

This repository contains an exploratory analysis of a heart disease dataset and a small demo app to show how the dataset can be used for simple modeling and visualization. The work is intended for learning and demonstration purposes.

## Files
- **[app.py](app.py)** — Minimal demo script (Flask/Streamlit/CLI depending on implementation). Run for a quick interactive demo.
- **[Heart EDA.ipynb](Heart%20EDA.ipynb)** — Jupyter notebook with EDA, visualizations, preprocessing steps, and model experiments.
- **[heart.csv](heart.csv)** — Dataset used for analysis.
- **[readme.md](readme.md)** — This file.

## Dataset
The dataset used is provided in `heart.csv`. Column names (from the file header):

- `Age`
- `Sex`
- `ChestPainType`
- `RestingBP`
- `Cholesterol`
- `FastingBS`
- `RestingECG`
- `MaxHR`
- `ExerciseAngina`
- `Oldpeak`
- `ST_Slope`
- `HeartDisease` (target; 0 = no disease, 1 = disease)

Source: included in the repo as `heart.csv` (original dataset attribution should be preserved if applicable).

## Setup

Recommended: create and activate a Python virtual environment, then install the required packages. If a `requirements.txt` is not present, common packages used by the notebook are shown below.

Create environment and install:

```bash
python -m venv .venv
.
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt  # if available
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

If you prefer Conda:

```bash
conda create -n heart-eda python=3.10 -y
conda activate heart-eda
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

## Quick Start / Usage

Run the Jupyter notebook to reproduce the EDA and modeling steps:

```bash
jupyter notebook "Heart EDA.ipynb"
```

Run the demo app (if `app.py` provides a runnable interface):

```bash
python app.py
# or, if using streamlit:
streamlit run app.py
```

Open the notebook or the running app in your browser and follow the sections for visualizations and model outputs.

## EDA & Findings (Highlights)
- Age, sex, chest pain type, resting blood pressure, cholesterol, and max heart rate are primary features explored.
- The target column `HeartDisease` is binary (0/1); class balance should be checked before modeling.
- Visualizations include histograms, boxplots, pairwise comparisons, and correlation heatmaps (see the notebook).
- Example observation: chest pain type and exercise-induced angina show strong association with the target in this dataset.

For full plots and code, see the notebook: [Heart EDA.ipynb](Heart%20EDA.ipynb).

## Reproducing Results
- Ensure dependencies are installed (see Setup).
- Open and run cells in `Heart EDA.ipynb` in order.
- If `app.py` depends on a trained model file, check the notebook for model export steps or retrain within the notebook.

## Contributing
- Feel free to open issues or submit pull requests to improve the EDA, add models, or provide clearer visualization.
- Suggested improvements: add tests, include a `requirements.txt`, add a small dataset sampling script, or provide a saved model artifact and a clear API for `app.py`.

## License
This project is provided for educational purposes. Add an explicit license file (`LICENSE`) if you want to clarify reuse terms.

## Contact
If you have questions, mention them in GitHub issues or contact the repository owner.

