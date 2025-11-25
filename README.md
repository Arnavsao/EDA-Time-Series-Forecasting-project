# EDA Time Series Forecasting Project

A comprehensive Exploratory Data Analysis (EDA) and Time Series Forecasting project for daily minimum temperature data using statistical and deep learning approaches.

## 📋 Project Overview

This project performs exploratory data analysis and forecasting on daily minimum temperature data spanning from 1981 to 1990. The analysis includes:

- **Exploratory Data Analysis**: Statistical summaries, visualizations, and pattern identification
- **Time Series Forecasting**: Implementation of ARIMA and LSTM models for temperature prediction
- **Model Comparison**: Evaluation of baseline, ARIMA, and LSTM forecasting approaches

## 🚀 Features

- **Data Preprocessing**: Date parsing, missing value handling, and data normalization
- **Visualizations**: 
  - Time series plots
  - Yearly and monthly patterns
  - Distribution analysis
  - Rolling statistics
  - ACF/PACF plots for ARIMA model selection
- **Forecasting Models**:
  - Naive baseline forecast
  - ARIMA(5,1,0) model
  - LSTM neural network model
- **Model Evaluation**: MAE and RMSE metrics for model comparison

## 📦 Installation

### Prerequisites

- Python 3.8 or higher
- pip package manager

### Setup Instructions

1. Clone the repository:
```bash
git clone <repository-url>
cd "DA project"
```

2. Install required dependencies:
```bash
pip install -r requirements.txt
```

Alternatively, if you're using Google Colab, the notebook includes installation commands.

## 📊 Dataset

The project uses `1_Daily_minimum_temps.csv` which contains:
- **Date**: Daily timestamps from 1981-01-01 to 1990-12-31
- **Temp**: Daily minimum temperature values

**Dataset Statistics**:
- Total records: 3,652 days
- Missing values: 2 (handled via forward/backward fill)
- Date range: January 1, 1981 to December 31, 1990

## 🎯 Usage

### Running the Notebook

1. Open `EDA_Weather_Forecast.ipynb` in Jupyter Notebook or Google Colab
2. Ensure the CSV file `1_Daily_minimum_temps.csv` is in the same directory
3. Run all cells sequentially

### For Google Colab Users

The notebook includes a file upload cell. Simply run the cells and upload your CSV file when prompted.

### For Local Jupyter Users

Make sure the CSV file is in the project directory and update the file reading cell if necessary.

## 📁 Project Structure

```
DA project/
│
├── EDA_Weather_Forecast.ipynb    # Main analysis notebook
├── 1_Daily_minimum_temps.csv     # Dataset file
├── requirements.txt               # Python dependencies
└── README.md                     # Project documentation
```

## 🔧 Dependencies

The project requires the following Python packages:

- **pandas**: Data manipulation and analysis
- **numpy**: Numerical computations
- **matplotlib**: Data visualization
- **scikit-learn**: Machine learning utilities and metrics
- **statsmodels**: Statistical modeling (ARIMA)
- **tensorflow**: Deep learning framework (LSTM)

See `requirements.txt` for specific version requirements.

## 📈 Model Performance

### Evaluation Metrics

| Model | MAE | RMSE |
|-------|-----|------|
| Naive Baseline | 3.98 | 4.87 |
| ARIMA(5,1,0) | 3.76 | 4.60 |
| LSTM | 1.74 | 2.21 |

**Note**: The LSTM model shows superior performance with significantly lower MAE and RMSE compared to statistical approaches.

## 🔍 Key Analysis Steps

1. **Data Loading & Preprocessing**: Parse dates, handle missing values, set datetime index
2. **Exploratory Analysis**: Summary statistics, distribution analysis, temporal patterns
3. **Time Series Decomposition**: Rolling statistics, ACF/PACF analysis
4. **Train-Test Split**: 80-20 split for model evaluation
5. **Model Training**: Fit ARIMA and LSTM models
6. **Forecasting**: Generate 30-day ahead predictions
7. **Evaluation**: Compare model performance using MAE and RMSE

## 📝 Notes

- The notebook is optimized for Google Colab but can be run locally with Jupyter
- Missing values are handled using forward fill followed by backward fill
- The ARIMA model uses order (5,1,0) based on ACF/PACF analysis
- LSTM model uses a sequence length of 30 days and 64 LSTM units
- All models are evaluated on the same test set for fair comparison

## 👤 Author

Arnavsao

## 📄 License

This project is open source and available for educational purposes.

---

**Last Updated**: 2025
