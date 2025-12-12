# Lung Disease Prediction — Streamlit Project

Overview
--------

This repository contains a Streamlit application for lung disease prediction. The interactive app `work.py` supports:

- Tabular predictions using a serialized scikit-learn/joblib model (`best_model.pkl`).
- Image (X-ray) classification using a Keras/TensorFlow model (`model_lung.keras`).

Everything needed to run the demo locally (models, notebooks, dataset) is included in the repository.

Repository layout
-----------------

- `work.py` — Main Streamlit app. Run this with Streamlit to start the UI.
- `model_lung.keras` — Keras/TensorFlow image classification model.
- `best_model.pkl` — Serialized tabular model (joblib).
- `lung cancer dataset (updated).csv` — Tabular dataset used for EDA/training.
- `project-final.ipynb`, `lung-cancer-prediction (1).ipynb` — Notebooks for EDA, preprocessing and training.
- `requirements.txt` — Python dependencies for this project.

Quick start
-----------

1. Create and activate a virtual environment (recommended):

```powershell
python -m venv .venv
.\\venv\\Scripts\\Activate.ps1
pip install --upgrade pip
pip install -r requirements.txt
```

2. Run the Streamlit app from the project root:

```bash
python -m streamlit run work.py
```

3. Open the printed URL (typically `http://localhost:8501`) in your browser.

How the app works
-----------------

- Models are loaded and cached using `@st.cache_resource` to speed up interactive use.
- Tabular mode: the app builds a single-row `pandas.DataFrame` with patient features and calls `tabular_model.predict(df)`.
- Image mode: uploaded images are converted to RGB, resized to 224×224, preprocessed with MobileNetV2 `preprocess_input`, then fed to `cnn_model.predict()`; prediction indices are mapped to labels in `work.py`.

Preconditions
-------------

- Place `best_model.pkl` and `model_lung.keras` in the project root before starting the app.
- Verify that the Python packages listed in `requirements.txt` are installed in the active environment.



Privacy and deployment
----------------------

- The dataset contains health-related information — treat it as sensitive and remove personally identifiable information before sharing.
- For production, containerize the app (Docker) and pin dependency versions. Add monitoring and input validation before exposing the model publicly.



Contact
-------

If you want example screenshots, tests, or a deployment recipe, tell me which and I will add them.
