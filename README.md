# **Medical Insurance Cost Predictor**

An end-to-end Machine Learning regression project that predicts individual medical insurance charges based on demographic and health factors. The repository includes a modular training pipeline (`data_ingestion`, `data_eda`, `model_trainer`) and an interactive Streamlit web application for real-time cost estimation.

## Project Structure

```text
├── artifacts/                  # Generated datasets, visuals, and trained models (ignored in Git)
│   ├── data/
│   ├── models/
│   └── visuals/
├── src/
│   └── insurance_cost_predicter/
│       ├── __init__.py
│       ├── data_ingestion.py   # Loads and splits raw insurance dataset
│       ├── data_eda.py         # Exploratory data analysis and visualization generation
│       ├── logger.py           # Execution logging configuration
│       └── model_trainer.py    # Trains and evaluates regression models
├── streamlit.py                # Interactive web UI for insurance cost prediction
├── train_pipeline.py           # Orchestrates the full training workflow
├── .gitignore
└── README.md
