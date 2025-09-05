# Gold Price Prediction using LSTM and GRU Architectures

This project applies **time series forecasting** with deep learning to predict gold prices using **LSTM** and **GRU** architectures. Both uni-directional and bi-directional models were developed and compared to identify the most effective forecasting approach.

---

## 📌 Project Overview
- Developed and compared **uni-/bi-directional LSTM and GRU models** for gold price prediction.  
- Achieved the best test performance with a **uni-directional GRU** model, reaching a test **MSE of 0.00127**.  
- Applied essential **time series preprocessing** steps:
  - Normalization
  - Sliding windows
  - Lag features  
- Optimized models using **grid search** for hyperparameters and **early stopping** to prevent overfitting.  
- Visualized predictions and error trends with **Matplotlib** and **Seaborn**.

---

## 🛠️ Tech Stack
- **Programming Language:** Python  
- **Frameworks & Libraries:**
  - [PyTorch](https://pytorch.org/) – Deep Learning framework  
  - [NumPy](https://numpy.org/) – Numerical computations  
  - [Pandas](https://pandas.pydata.org/) – Data preprocessing  
  - [Scikit-learn](https://scikit-learn.org/) – Preprocessing & evaluation metrics  
  - [Matplotlib](https://matplotlib.org/) & [Seaborn](https://seaborn.pydata.org/) – Visualization  

---

## 🚀 Results
- Best performing model: **Uni-directional GRU**  
- Test MSE: **0.00127**  
- Forecast plots showed strong alignment with actual gold price trends.  

---

## 📊 Visualizations
- Predicted vs Actual Gold Prices  
- Training & Validation Loss Curves  
- Error Trend Analysis  

---

## 📂 Project Structure
