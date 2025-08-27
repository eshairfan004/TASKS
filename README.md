📝 **Table of Contents**



Task 1: EDA \& Visualization

Task 2: Sentiment Analysis

Task 3: Fraud Detection 

Task 4: Predicting House Prices



🔹 **Task 1: EDA \& Visualization**



Dataset: Titanic Dataset (CSV file with passenger details).

Objective: Perform exploratory data analysis and visualize trends.



**Steps Performed**



Loaded dataset using Pandas.

Handled missing values (Age filled with median, Embarked filled with mode).

Removed duplicates.

Created basic visualizations:

Bar Chart: Passenger count by Gender.

Histogram: Distribution of Age.

Heatmap: Correlation between numerical features.



**Key Insights**



Most passengers were young adults 

Most passengers were in 3rd class.

Females and children had higher survival rates compared to men.

Fare is positively correlated with survival probability.



📂 **File:** "C:\\Users\\SR Laptop\\Desktop\\INTERNSHIP TASKS\\EDA and Visualization\\Analysis-1.ipynb"



🔹 **Task 2: Sentiment Analysis**



Dataset: IMDB Reviews (1000 samples – labeled as Positive or Negative).

Objective: Build a model to classify reviews into positive/negative sentiment.



**Steps Performed**



**Preprocessed the text:**

Converted to lowercase.

Removed special characters.

Removed stopwords.

**Feature Engineering**:

Converted text into numerical format using CountVectorizer.

**Model Training:**

Trained a Logistic Regression model.

**Model Evaluation:**

Achieved an accuracy of XX% on test data.



**Example Prediction**



Input: "The movie was absolutely amazing and emotional."

Output: Positive



📂 **File:** "C:\\Users\\SR Laptop\\Desktop\\INTERNSHIP TASKS\\Sentiment Analysis\\Analysis-2.ipynb"



🔹 **Task 3: Fraud Detection** 



Dataset: Credit Card Fraud Dataset (imbalanced data).

Objective: Detect fraudulent transactions.



**Steps Performed**



Handled imbalanced data using undersampling.

Split dataset into training and testing sets.

**Model Training:**

Used Random Forest Classifier.

**Model Evaluation:**

Achieved accuracy of 0.9166666666666666



**📂 File:** "C:\\Users\\SR Laptop\\Desktop\\INTERNSHIP TASKS\\Fraud Detection\\Analysis-3.ipynb"





🔹 **Task 4: Predicting House Prices**



Dataset: Boston Housing Dataset.

Objective: Predict house prices using regression.



**Steps Performed**



Normalized all numerical features.

Split dataset into train/test.

**Model Training:**

Used Linear Regression model.

**Model Evaluation:**

RMSE (Root Mean Squared Error) = 4.928602182665336

📂 **File:** "C:\\Users\\SR Laptop\\Desktop\\INTERNSHIP TASKS\\Predicting House Prices"



