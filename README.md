# 📊 Crop Quality Prediction App

![SIH 2025](https://img.shields.io/badge/SIH_2025-National_Winner-FF6F00?style=flat-square)
![Status](https://img.shields.io/badge/Deployment-Not_Deployed-lightgrey?style=flat-square)
![Flask](https://img.shields.io/badge/Flask-Web_App-000000?style=flat-square&logo=flask&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)

A **Flask** web app that predicts crop quality grades (`A`–`D`) from soil and fertilizer parameters using a trained scikit-learn model. Part of **Krishi Netra** (*National Winner, SIH 2025*).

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

## Krishi Netra Ecosystem
| Component | Repo | Description |
|---|---|---|
| 🌿 Disease Detector | [disease](https://github.com/sanjana-jha-001/disease) | CNN-based leaf disease classification |
| 🤖 AI Chatbot | [krishinetrabot](https://github.com/sanjana-jha-001/krishinetrabot) | Gemini-powered agricultural assistant |
| 🌾 Price Predictor | [flask-apo-deploy](https://github.com/sanjana-jha-001/flask-apo-deploy) | Agricultural commodity price prediction API |

## Deployment Status
**Not deployed** (local Flask app).
