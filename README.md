# Invoice AI Intelligent Hub

A Streamlit-based application for AI-driven invoice processing and freight cost auditing.

## Features

- **Single Invoice Predictor**: Interactively input invoice details to calculate fair freight costs and compliance risk
- **Database Audit Center**: Connect to SQLite database and perform bulk compliance audits
- **Batch Processing (CSV Upload)**: Upload CSV files for high-speed parallel predictions
- **Model Insights & Metrics**: View predictive model information

## Project Structure

```
├── app.py                          # Main Streamlit application
├── data/
│   └── inventory.db               # SQLite database with vendor invoice data
├── freight_cost_prediction/
│   ├── train.py                   # Freight cost model training script
│   ├── data_preprocessing.py      # Data loading and feature preparation
│   └── model_evaluation.py        # Model evaluation metrics
├── invoice_flagging/
│   ├── train.py                   # Invoice flag model training script
│   ├── data_preprocessing.py      # Invoice risk label creation
│   ├── model_evaluation.py        # Classifier evaluation metrics
│   └── model/
│       ├── predict_flag_invoice.pkl
│       └── scaler.pkl
├── inference/
│   ├── predict_freight.py         # Freight cost prediction function
│   └── predict_invoice_flag.py    # Invoice flag prediction function
├── models/
│   └── predict_freight_model.pkl  # Trained freight prediction model
└── notebooks/
    ├── Predicting Freight Cost.ipynb
    └── Invoice Flagging.ipynb
```

## Models

### Freight Regression Model
- **Type**: Random Forest Regressor
- **Target**: `Freight` cost
- **Input**: `Dollars` (invoice amount)
- **Purpose**: Detect freight overcharges by predicting fair freight costs

### Risk Flag Classifier
- **Type**: Tuned Random Forest Classifier
- **Target**: `flag_invoice` (0=compliant, 1=anomaly)
- **Features**: `invoice_quantity`, `invoice_dollars`, `Freight`, `total_item_quantity`, `total_item_dollars`
- **Purpose**: Audit invoices against warehouse receiving records

## Installation

```bash
pip install -r requirements.txt
```

## Usage

```bash
streamlit run app.py
```

## Live Demo

**[Vendor Invoice Intelligence System](https://vendor-invoice-intelligence-system-jevrnwb2uhtlokxdlyxypo.streamlit.app/)**

## Requirements

- Python 3.8+
- streamlit
- pandas
- numpy
- scikit-learn
- joblib
- seaborn
- matplotlib