# **WEEK 1: SALES PREDICTION USING SIMPLE LINEAR REGRESSION**

## **PROJECT OVERVIEW**

This project predicts sales using the Superstore Dataset. It uses Python and Machine Learning to build two Simple Linear Regression models based on Quantity and Discount.

## **OBJECTIVES**

- Load and explore the dataset.
- Select Quantity and Discount as input features.
- Predict Sales values.
- Train and test two models.
- Evaluate models using MAE and R2 Score.
- Visualize actual and predicted sales.

## **TECHNOLOGIES USED**

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

## **DATASET DETAILS**

**Dataset Name:** Superstore Dataset – Final

**Dataset Source:** Kaggle

**Dataset Link:** [https://www.kaggle.com/datasets/vivek468/superstore-dataset-final](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final?utm_source=chatgpt.com)

## **PROJECT WORKFLOW**

1. Import required libraries.
2. Load and explore the dataset.
3. Select input and target variables.
4. Split data into 80% training and 20% testing.
5. Build two Linear Regression models.
6. Predict sales values.
7. Evaluate model performance.
8. Visualize the results.

## **MODEL DEVELOPMENT**

**Model 1: Quantity vs Sales**

- Input: Quantity
- Target: Sales
- Algorithm: Simple Linear Regression

**Model 2: Discount vs Sales**

- Input: Discount
- Target: Sales
- Algorithm: Simple Linear Regression

## **MODEL EVALUATION RESULTS**

| Evaluation Metric | Quantity Model | Discount Model |
| ----------------- | -------------- | -------------- |
| MAE               | 274.3678       | 286.2348       |
| R2 Score          | 0.0387         | -0.0034        |

## **NEW SALES PREDICTION**

| Input           | Predicted Sales |
| --------------- | --------------- |
| Quantity = 5    | 290.42          |
| Discount = 0.20 | 220.16          |

## **KEY OUTCOMES**

- Developed two Linear Regression models.
- Predicted sales values.
- Evaluated model performance.
- Compared both models.
- Created actual vs predicted sales graphs.

## **CONCLUSION**

This project helped to understand Simple Linear Regression and sales prediction using Python. The Quantity model performed slightly better than the Discount model. Both models showed low prediction accuracy, indicating that more features are needed for better sales prediction.
