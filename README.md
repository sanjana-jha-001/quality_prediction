# 📊 Crop Quality Prediction App

A **Flask** web app that predicts crop quality grades (`A`–`D`) from soil and fertilizer parameters using a trained scikit-learn model.

> Part of the **Krishi Neta AgriTech AI Platform**.

## Features
- Predicts crop quality from `Fertilizer`, `temp`, `N`, `P`, and `K` inputs.
- Maps predictions to readable grades: `A (High Quality)`, `B (Medium Quality)`, `C (Low Quality)`, and `D (Poor Quality)`.
- Simple HTML form interface under `templates/`.

## Files
- `main.py` — Flask server and prediction route.
- `quality_prediction_model1.joblib` — Trained model artifact.
- `model_columns1.json` — Expected feature column order.
- `quality (4).ipynb` — Model training notebook.
- `templates/` — HTML templates.

## Run Locally
```bash
pip install flask joblib pandas scikit-learn
python main.py
```
Then open `http://127.0.0.1:5000`.

## Deployment Status
**Not deployed** (local Flask app).
