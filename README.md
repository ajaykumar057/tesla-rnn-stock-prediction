# 📈 Tesla Stock Price Prediction using RNN (Recurrent Neural Network)

This project implements a **Recurrent Neural Network (RNN) with LSTM layers** to predict Tesla (TSLA) stock prices.  
The model learns from historical stock data and attempts to forecast future price movements.

---

## 🚀 Project Overview
- **Goal:** Predict Tesla stock closing prices using Deep Learning (LSTM RNN).  
- **Approach:** 
  1. Collect and preprocess Tesla stock data.  
  2. Apply feature scaling with MinMaxScaler.  
  3. Train a Recurrent Neural Network (LSTM) on historical prices.  
  4. Evaluate model performance using RMSE and MAE.  
  5. Visualize predictions vs. actual values.  

---

## 📊 Dataset
- Source: [Yahoo Finance](https://finance.yahoo.com/)  
- Stock: **Tesla (TSLA)**  
- Features used: `Date`, `Close`  
- Timeframe: Example uses 5 years of daily stock data.  

---

## 🧠 Model Architecture
- **Framework:** TensorFlow / Keras  
- **Layers:**  
  - LSTM (Long Short-Term Memory)  
  - Dense (fully connected layer)  
- **Loss Function:** Mean Squared Error (MSE)  
- **Optimizer:** Adam  

---

## 📦 Installation
Make sure you have Python 3.8+ and the following libraries:

```bash
pip install numpy pandas matplotlib scikit-learn tensorflow yfinance

