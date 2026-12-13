# Forest Fire Weather Index (FWI) Prediction

A Flask web app that predicts the **Fire Weather Index (FWI)** from weather and fire-danger inputs using **Ridge Regression**.

## Demo

![App screenshot](screenshot.png)

Live demo: _add link after deployment_

## Results

| Metric | Test set |
|---|---|
| R² | 0.984 |
| MAE | 0.56 |

## Dataset

Algerian Forest Fires dataset (about 240 daily records from two regions of Algeria, June to September 2012). The target is FWI.

## Workflow

1. **EDA:** cleaned the data, checked distributions and correlations.
2. **Feature engineering:** handled correlated features and encoded categorical columns.
3. **Model training:** standardized features with `StandardScaler`, trained and evaluated a Ridge Regression model.
4. **Deployment:** saved the model and scaler with pickle and served predictions through Flask.

## Tech Stack

Python, Pandas, NumPy, Scikit-learn, Flask, HTML

## Project Structure

```
├── application.py        # Flask app
├── requirements.txt
├── models/               # ridge.pkl, scaler.pkl
├── templates/            # index.html, home.html
└── notebooks/            # EDA and model training notebooks, dataset
```

## Run Locally

```bash
git clone https://github.com/vishwakarmaaman3885/forest-fire-fwi-prediction.git
cd forest-fire-fwi-prediction
pip install -r requirements.txt
python application.py
```

Open `http://127.0.0.1:5000/predictdata` in your browser, enter the values and click Predict.

## Limitations

- Small dataset, so results may not generalize to other regions or years.
- The app does not yet validate inputs against the training range, so extreme values can give unrealistic predictions.

## License

MIT
