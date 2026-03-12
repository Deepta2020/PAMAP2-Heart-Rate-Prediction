# Wearable Heart Rate Prediction from Accelerometer Data

## Overview
Predicts heart rate from wearable accelerometer and gyroscope data using XGBoost.
Dataset: PAMAP2 (8 subjects, 1.9M samples)

## Results
- **Test R²:** 0.598
- **Cross-validated R²:** 0.513 ± 0.104
- **RMSE:** ~8-10 bpm
- **Key Finding:** Chest acceleration variability (64%) is the dominant predictor

## Features Engineered
- Acceleration magnitude (hand, chest, ankle)
- Rolling window statistics (mean, std)
- Lag features
- Gyroscope magnitude

## How to Run
```bash
pip install -r requirements.txt
jupyter notebook PAMAP2_HeartRate_Prediction_Clean.ipynb
```

## Dataset
- PAMAP2: https://archive.ics.uci.edu/dataset/231/pamap2+physical+activity+monitoring

## References
- [PAMAP2 Cleaning Notebook on Kaggle](https://www.kaggle.com/)
- [Time Series Feature Engineering Guide on Kaggle](https://www.kaggle.com/)
