# Student Exam Score Prediction

A regression project that estimates a student's exam score from study habits and background, built as a self-reflection tool for students.

**Module:** Programming for Data Science (MEC7143CEM), Individual Portfolio

## Dataset

[Student Performance Factors](https://www.kaggle.com/datasets/ayeshaseherr/student-performance/data) from Kaggle, published by Ayesha Saher (CC0 licence). It has 6,607 rows and 20 columns, and the target is `Exam_Score`. The publisher describes the data as synthetic.

## Method

1. Data quality checks, cleaning and encoding
2. Exploratory data analysis
3. Comparison of a mean baseline, Linear Regression, Random Forest and Gradient Boosting (5-fold cross-validation)
4. Testing, evaluation and Huber regression as an adaptation
5. A Gradio web prototype

## Results (test set)

| Model | RMSE | MAE | R² |
|---|---|---|---|
| Mean baseline | 3.761 | 2.823 | -0.001 |
| Linear Regression (final) | 1.799 | 0.444 | 0.771 |
| Huber Regression | 1.800 | 0.405 | 0.771 |

## Files

- `student-exam-score-prediction.ipynb`: code and outputs
- `StudentPerformanceFactors.csv`: dataset

## How to Run

1. Open the notebook in Google Colab.
2. Upload `StudentPerformanceFactors.csv` to the Colab session.
3. Run all cells from top to bottom. The last Gradio cell creates a temporary web link.

## Limitations

The data is synthetic, very high scores are predicted poorly, and results show association, not cause. The tool must not be used for grading or selection.
