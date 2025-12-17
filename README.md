# 📈 Hull Tactical Market Prediction

**Kaggle Competition** | **Prize: $100,000** | **Deadline: June 16, 2026**

## Competition Overview

Develop models to predict market movements using a blend of public market data and Hull Tactical's proprietary signals. This competition challenges the Efficient Market Hypothesis.

- **1st Place**: $50,000
- **2nd Place**: $25,000  
- **3rd Place**: $15,000
- **4th Place**: $10,000

## 🎯 Quick Start

```bash
# Setup environment
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# Download data
kaggle competitions download -c hull-tactical-market-prediction
unzip hull-tactical-market-prediction.zip -d data/raw/

# Run baseline
python src/training/baseline.py
```

## 📁 Project Structure

```
├── data/
│   ├── raw/              # Original competition data
│   └── processed/        # Feature-engineered data
├── notebooks/
│   ├── 01_eda.ipynb      # Exploratory data analysis
│   ├── 02_baseline.ipynb # Baseline model
│   └── 03_experiments.ipynb
├── src/
│   ├── features/         # Feature engineering
│   ├── models/           # Model definitions
│   ├── training/         # Training pipelines
│   └── evaluation/       # Sharpe ratio, metrics
├── agents/               # Research agent
├── submissions/          # Submission files
└── config/               # Hyperparameters
```

## 🔬 Key Approaches

### Quantitative Strategies
- Time series forecasting (ARIMA, Prophet)
- Gradient boosting (XGBoost, LightGBM, CatBoost)
- Neural networks (LSTM, Transformer)
- Ensemble methods

### Evaluation Metric
Modified Sharpe Ratio - rewards strategies that outperform benchmark while maintaining disciplined risk.

## 📊 Key Milestones

- [ ] Understand market data structure
- [ ] Build time series baseline
- [ ] Feature engineering from signals
- [ ] Train ML models
- [ ] Optimize for Sharpe ratio
- [ ] Final submission

---

*Kaggle Competition Entry by Jeremy Potts*

