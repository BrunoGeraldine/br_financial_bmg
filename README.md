# br_financial_bmg

Project developed to solve a classification problem.

\<p align="center">   \<img width="800" height="500" src="[https://user-images.githubusercontent.com/87772120/169603813-8f254444-71c4-4fd6-b49a-9796d8cc06b7.png](https://user-images.githubusercontent.com/87772120/169603813-8f254444-71c4-4fd6-b49a-9796d8cc06b7.png)"> \</p>

# APPLICATION OF DATA SCIENCE AND MACHINE LEARNING TECHNIQUES TO A CLASSIFICATION PROBLEM

Classifying customers to identify and predict patterns and behaviors is essential for business decision-making, helping companies make more informed decisions and consistently achieve better results.

This project explored the concepts of data analysis and data science by applying machine learning techniques to classify and understand the behavior of customers from a financial services company. The goal was to provide more accurate insights to support credit approval decisions.

The dataset consists of 11,994 observations and 19 features, including information about customers' existing credit scores. Based on this dataset, the project focused on developing machine learning algorithms to solve a classification problem: predicting whether a customer would meet the payment terms and deadlines established in a financing agreement.

The project covered dataset analysis, exploratory data analysis (EDA), data visualization to understand the variables and prepare them for modeling, and the implementation of Random Forest and Neural Network algorithms to classify customers according to their likelihood of meeting their financial commitments.

Based on the results, the company is advised to pay particular attention to variables related to customers' income and debt-to-income ratio. The analysis revealed that customers with higher incomes tend to be more reliable payers. Similarly, customers who commit up to 25% of their monthly income to financing payments are more likely to meet their payment obligations than those who commit a higher percentage. These insights can help the company identify customers with a higher likelihood of successful repayment.

\<p align="center">   \<img width="700" height="100" src="[https://user-images.githubusercontent.com/87772120/169604513-5479bc30-839e-4a1f-b120-f2ef124bbe4e.png](https://user-images.githubusercontent.com/87772120/169604513-5479bc30-839e-4a1f-b120-f2ef124bbe4e.png)"> \</p>

# Exploratory Data Analysis

## Dataset Dimensions

\<p align="center">
&#x20; \<img width="500" height="100" src="[https://user-images.githubusercontent.com/87772120/169609041-a46b33d1-828d-4ccc-a1ca-b7cb6e9ad0c6.png](https://user-images.githubusercontent.com/87772120/169609041-a46b33d1-828d-4ccc-a1ca-b7cb6e9ad0c6.png)">
\</p>

## Descriptive Statistics

\<p align="center">
&#x20; \<img width="1000" height="500" src="[https://user-images.githubusercontent.com/87772120/169609224-8c4d2676-481d-470a-8ba2-ce0d99dda2c7.png](https://user-images.githubusercontent.com/87772120/169609224-8c4d2676-481d-470a-8ba2-ce0d99dda2c7.png)">
\</p>

## Correlation Between Categorical Variables

\<p align="center">
&#x20; \<img width="1000" height="500" src="[https://user-images.githubusercontent.com/87772120/169609511-57083293-24d7-4740-bed4-72ba77a31926.png](https://user-images.githubusercontent.com/87772120/169609511-57083293-24d7-4740-bed4-72ba77a31926.png)">
\</p>

**The Spearman correlation analysis indicates that there is no statistically significant relationship between the categorical variables.**

## Insights

\<p align="center">
&#x20; \<img width="1000" height="500" src="[https://user-images.githubusercontent.com/87772120/169616382-128fdb5e-62c7-4619-9826-ef167d7197c3.png](https://user-images.githubusercontent.com/87772120/169616382-128fdb5e-62c7-4619-9826-ef167d7197c3.png)">
\</p>

**Regarding numerical variables, the analysis shows that customers with higher monthly incomes are more likely to be reliable payers than those with lower incomes. Furthermore, customers who commit up to 25% of their monthly income to financing payments tend to meet their payment obligations more consistently than those who commit a higher percentage.**

## Analysis Conclusion

In classification problems, data quality is essential. Both the types of variables and the volume of available data play an important role in the performance of machine learning models.

## Proposed Solutions

- Collect additional information about customers.
- Create time-based features.
- Normalize the data.
- Apply data balancing and rescaling techniques.

## Model Evaluation and Performance Metrics

A comprehensive evaluation of classification models should go beyond simply measuring overall accuracy. Different performance metrics provide complementary insights into a model's ability to correctly identify customer payment behavior.

For this type of financial classification problem, the following metrics are particularly relevant:

- **Confusion Matrix:** Provides a detailed breakdown of correct and incorrect predictions, showing True Positives, True Negatives, False Positives, and False Negatives.
- **Precision:** Measures the proportion of customers predicted as reliable payers who actually meet their payment obligations.
- **Recall:** Measures the proportion of actual reliable payers correctly identified by the model.
- **F1-Score:** Combines Precision and Recall into a single metric using their harmonic mean.
- **ROC-AUC:** Evaluates the model's ability to distinguish between the two classes across different classification thresholds.

These metrics are especially important in credit risk analysis, where false positives and false negatives can have different financial consequences for the company.

**Further improvement:** A more detailed comparison of the Random Forest and Neural Network models using these metrics would provide a stronger basis for model selection and help identify the most appropriate approach for the credit approval process.

# Explanation of the MLP Model – Keras

## MLP – Neural Network Models with Keras

The simplest model is defined using the `Sequential` class, which represents a linear stack of layers.

## Model Layers

Different types of layers share some common properties, particularly their weight initialization methods and activation functions.

### Weight Initialization

The initialization method used by a layer is specified through the `init` argument.

Some common weight initialization methods include:

- **uniform:** Weights are initialized with small random values uniformly distributed between 0 and 0.05.

- **normal:** Weights are initialized with small random values drawn from a Gaussian distribution (mean of zero and standard deviation of 0.05).

- **zero:** All weights are initialized to zero.
