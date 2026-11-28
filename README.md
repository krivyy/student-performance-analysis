# Student Performance Analysis and Prediction

By **Terry Huynh** (C00300806)

This project looks at which factors affect students' exam scores and uses machine learning to predict them, using the [Student Performance Factors](https://www.kaggle.com/datasets/lainguyn123/student-performance-factors/data) dataset from Kaggle.

## Notebooks

Run them in order from the `notebooks` folder:

1. `01_cleaning` - cleaning the data
2. `02_exploration` - which factors relate to exam scores
3. `03_linear_regression`, `04_decision_tree`, `05_random_forest` - the three models
4. `06_comparison` - comparing the models and the conclusion

## Results

Linear Regression was the best model (MAE 0.48, R² 0.73), followed by Random Forest and Decision Tree. Attendance and Hours_Studied had the strongest relationships with exam scores.

## Technologies

- **Python** and **Jupyter Notebook** - used in class, and keeps the code, graphs and explanations together
- **pandas** - loading, cleaning and exploring the data
- **Matplotlib** - graphs
- **scikit-learn** - the models, cross-validation and evaluation
- **CSV files** - for the results

To run: `pip install pandas numpy matplotlib scikit-learn jupyter`, then open the notebooks in Jupyter.

Sources are listed at the bottom of `diary.txt`.
