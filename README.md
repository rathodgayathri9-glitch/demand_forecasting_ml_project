# Supermarket Demand Forecasting with Machine Learning

A machine learning project that predicts supermarket sales using Random Forest algorithm. Achieved 95.43% accuracy on test data.

## About This Project

I built this forecasting system to help supermarkets predict daily sales for their products. The goal was to help businesses manage inventory better - avoiding both overstocking (which leads to waste) and understocking (which loses sales).

The model analyzes historical sales data and predicts future demand for each product in each store.

## Dataset

Used the Store Item Demand Forecasting dataset from Kaggle.

**Data Details:**
- 913,000 sales records
- 5 years of data (2013-2017)
- 10 different stores
- 50 different products
- Simple format: date, store, item, sales

I split the data into:
- Training set: 2013-2016 (80% of data)
- Test set: 2017 (20% of data)

## What I Did

### 1. Data Exploration
First, I analyzed the data to understand patterns:
- Looked at sales trends over 5 years
- Checked which stores and items perform best
- Found that weekend sales are much higher than weekdays
- Discovered strong seasonal patterns

### 2. Feature Engineering
Created new features from the basic data to help the model learn better:

**Date-based features:**
- Extracted year, month, day, day of week
- Added indicators for weekends and quarters

**Lag features (using past sales):**
- Yesterday's sales
- Sales from same day last week
- Sales from 2 weeks ago
- Sales from last month

**Rolling averages:**
- 7-day average (to smooth out daily noise)
- 30-day average (to capture longer trends)

These features turned out to be really important - they improved accuracy from about 75% to over 95%.

### 3. Model Training
Used Random Forest algorithm with 100 decision trees. Trained on 2013-2016 data and tested on 2017 data that the model had never seen before.

## Results

**Model Performance:**
- Accuracy (R² score): 95.43%
- Average prediction error: 5.15 units
- This means if actual sales were 50 units, the model typically predicts between 45-55 units

**What I learned from the data:**
- Quarter of the year is the most important factor (seasonal patterns)
- Past sales history is very predictive (lag features)
- Store 2 performs best (67 units/day average)
- Item 15 is the top seller (1.6 million units over 5 years)
- Weekend sales are 45% higher than weekdays
- July is the peak month

## Technologies Used

- Python
- Pandas (data processing)
- Scikit-learn (machine learning)
- Matplotlib & Seaborn (visualization)
- Jupyter Notebook

## Project Structure
```
├── data/
│   └── dataset1_ml/
│       ├── train.csv
│       └── test.csv
├── notebooks/
│   └── 01_explore_dataset1.ipynb
├── outputs/
│   ├── train_prepared.csv
│   ├── test_prepared.csv
│   └── model_performance_analysis.png
└── README.md
```

## How to Run

1. Install required packages:
```bash
pip install pandas numpy scikit-learn matplotlib seaborn
```

2. Open the Jupyter notebook:
```bash
jupyter notebook notebooks/01_explore_dataset1.ipynb
```

3. Run all cells in order

The notebook walks through:
- Loading and exploring the data
- Creating features
- Training the model
- Making predictions
- Creating visualizations

## Visualizations

Created two main dashboards:

1. **Model Performance Dashboard** - Shows how accurate the predictions are
2. **Data Analysis Dashboard** - Displays sales patterns and trends

Both are saved in the outputs folder.

## What I Learned

This was my first end-to-end machine learning project. Key takeaways:

- Feature engineering makes a huge difference - the lag and rolling features were crucial
- Random Forest works really well for this type of problem
- Having 5 years of data helped the model learn seasonal patterns
- The model performs best when there are clear patterns (like quarterly seasonality)

## Future Ideas

If I continue working on this:
- Try XGBoost to see if I can get even higher accuracy
- Build a simple web interface where users can input a date/store/item and get predictions
- Add weather data as an additional feature
- Test on data from other retail stores

## Author

[Rathod Gayathri]

Feel free to reach out if you have questions about the project!



## 📚 References & Resources

- [Kaggle Competition](https://www.kaggle.com/competitions/demand-forecasting-kernels-only)
- [Random Forest Documentation](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestRegressor.html)
- [Time Series Forecasting Guide](https://otexts.com/fpp2/)

---


## Acknowledgments

- Dataset from Kaggle's Store Item Demand Forecasting Challenge
- Thanks to the data science community for helpful tutorials and resources