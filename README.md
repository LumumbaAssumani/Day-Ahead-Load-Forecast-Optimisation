# Day-Ahead-Load-Forecast-Optimisation
Group Submission for the Energy Data Analytics Modelling (EDAM) module at the University of Birmingham


The goal of this project was to improve the forecast accuracy for day-ahead electricity loads in Great Britain for the period of October 1, 2024, to December 31, 2024.

By identifying weaknesses in the benchmark models—specifically overprediction during holidays and peak hours—we implemented advanced feature engineering and model tuning to significantly reduce the Mean Absolute Percentage Error (MAPE).

👥 Group 11 Members
Jialin Zhang.
Zheyu Lin.
Fiona Wu.
Lumumba Assumani.
Mohammad Abul Hasnat Khan.
Ibrahim AL-sahil.

📊 Performance Summary.
We successfully outperformed the benchmark models provided in the assignment brief.
Model,Benchmark Testing MAPE,Our Testing MAPE,Improvement
Linear Regression (MLR),5.29%,3.33%,-1.96%
Neural Network (NN),5.54%,3.48%*,-2.06%
*Neural Network result represents the average of an ensemble of 5 random seeds.,,,

Key Improvements
1. Advanced Feature Engineering
Granular Baseloads: Replaced the single baseload model with 9 distinct baseloads covering Monday through Sunday, Bank Holidays, and a specific "Christmas Period" (Dec 22nd – Jan 2nd).

Automated Holiday Integration: Utilized the holidays Python library to ensure the model automatically adjusts for UK-specific bank holidays.

Peak Hour Logic: Introduced binary training features for morning and evening peak demand windows to capture non-linear daily fluctuations.

2. Model Optimization
MLR Refinement: Expanded the equation from 2 features to 5 training features plus specialized holiday logic.

Neural Network Ensemble: Implemented a Multi-Layer Perceptron (MLP) using Keras. To ensure stability and robustness, we ran the model across 5 different random seeds and averaged the predictions.

📂 Repository Structure
EDAM_Group11_Forecast_Improvements_with_new_NN.ipynb: The primary Jupyter notebook containing the full data pipeline, feature engineering, and final model evaluations.

EDAM_Group_11.pptx: The narrated project presentation detailing our methodology and error analysis.

🚀 Constraints & Compliance
This project adheres to the following assignment constraints:

Data Split: The final 3 months (Oct–Dec 2024) were strictly reserved for testing.

Forecast Horizon: In accordance with "day-ahead" requirements, no load data less than 24 hours in advance of the target hour was used for any specific forecast.

⚙️ Requirements
To run the notebook, you will need:
pip install numpy pandas matplotlib seaborn holidays scikit-learn tensorflow keras
