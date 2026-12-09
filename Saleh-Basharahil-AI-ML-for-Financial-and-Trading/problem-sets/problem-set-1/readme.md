# Problem Set 1: 16-Week Self-Learning AI & ML Syllabus for Financial and Trading (IPO Framework)

* **Student:** Saleh Basharahil
* **Domain:** AI/ML for Financial and Trading
* **Approach:** Self-learning, hands-on progressive project-based modules following the **Input → Process → Output (IPO)** engineering lifecycle loop.

---

## Module 1 (Weeks 1–2): Python Setup, Financial Data Wrangling & EDA
* **Project:** Historical Stock & Crypto Market Data Cleaner and Explorer
* **Input:** Raw OHLCV (Open, High, Low, Close, Volume) CSV/API market data, Python 3, Pandas, NumPy, Matplotlib/Seaborn.
* **Process:** Clean missing timestamps, adjust for splits/dividends, compute log returns and volatility, and visualize price distributions and correlations.
* **Output:** Cleaned financial dataset (`clean_market_data.csv`), summary statistics table, and an Exploratory Data Analysis (EDA) notebook.

## Module 2 (Weeks 3–4): Technical Feature Engineering & Baseline Linear Models
* **Project:** Baseline Next-Day Return & Trend Predictor
* **Input:** Cleaned OHLCV dataset from Module 1, Scikit-learn, chronological train/test split (no random shuffling).
* **Process:** Engineer financial indicators (Moving Averages, RSI, MACD, lagged returns, rolling volatility), scale features, and train baseline Linear and Logistic Regression models.
* **Output:** Baseline regression/classification metrics (MAE, RMSE, Directional Accuracy) and an initial prediction vs. actual plot.

## Module 3 (Weeks 5–6): Tree-Based Ensembles for Market Regimes
* **Project:** Multi-Factor Signal Classifier with Random Forest & XGBoost
* **Input:** Engineered technical & volume feature matrix, Scikit-learn, XGBoost/LightGBM, time-series cross-validation splits.
* **Process:** Train Random Forest and Gradient Boosted Trees to classify bullish/bearish moves, tune hyperparameters, and extract top predictive indicators.
* **Output:** Validation performance report outperforming the baseline, tuned model parameters, and a feature importance chart.

## Module 4 (Weeks 7–8): Walk-Forward Validation, Overfitting & Risk Audit
* **Project:** Leakage-Free Walk-Forward Backtest & Error Analysis
* **Input:** Trained models from Modules 2–3, out-of-sample market periods (bull, bear, sideways), prediction residuals.
* **Process:** Implement walk-forward validation to prevent look-ahead bias, apply regularization/pruning, and analyze drawdowns and high-error market days.
* **Output:** Walk-forward evaluation table, failure-mode audit notes, and a reusable validation script.

## Module 5 (Weeks 9–10): Neural Networks & Deep Learning (MLP)
* **Project:** Multi-Layer Perceptron for Non-Linear Factor Interactions
* **Input:** Normalized financial features, PyTorch/TensorFlow, MSE/Cross-Entropy loss, Adam optimizer.
* **Process:** Build a feed-forward neural network with Dropout and weight decay; monitor training vs. validation loss across epochs to avoid overfitting noisy market data.
* **Output:** Saved MLP weights, learning curve plots, and benchmark comparison against XGBoost.

## Module 6 (Weeks 11–12): Sequence Modeling (LSTM / GRU / 1D-CNN)
* **Project:** Multi-Step Time-Series Price & Volatility Forecaster
* **Input:** Sliding-window sequential tensors `(samples, lookback_window, features)`, PyTorch/TensorFlow sequence layers.
* **Process:** Construct rolling sequence windows strictly within each split, train LSTM/GRU networks, and compare different lookback horizons (e.g., 10 vs. 30 days).
* **Output:** Sequence forecast plots, RMSE/Sharpe-proxy metrics, and optimal lookback window findings.

## Module 7 (Weeks 13–14): Unsupervised Learning, Market Regimes & Anomaly Detection
* **Project:** Market Regime Clustering & Flash-Crash/Volume Anomaly Detector
* **Input:** Unlabeled return/volatility/volume vectors, PCA, K-Means/Gaussian Mixture Models, Isolation Forest.
* **Process:** Cluster historical periods into distinct market regimes (low-volatility trend, high-volatility crash) and flag abnormal volume/price spikes.
* **Output:** Regime-colored price chart, cluster profile summary, and an anomaly alert log.

## Module 8 (Weeks 15–16): End-to-End Trading Signal Pipeline & Capstone Report
* **Project:** Reproducible Financial ML Pipeline & Strategy Evaluation
* **Input:** Raw market feed, modular Python pipeline scripts, best-performing model, transaction cost & slippage assumptions.
* **Process:** Automate data ingestion, feature generation, signal prediction, and simulated portfolio evaluation with realistic trading fees; document model risks.
* **Output:** Complete capstone repository folder, reproducible execution notebook, and final performance & risk-limitation report.
