# Football Match Outcome Prediction

## Project Overview
This project uses machine learning to predict the outcome of football matches using pre-match betting odds.

The dataset contains football match and betting statistics from the five major European leagues, covering the 2014/15 to 2020/21 seasons.

## Dataset
The dataset was obtained from Kaggle:

[Football Database: Football and Betting Statistics of the European Top5 Leagues](https://www.kaggle.com/datasets/technika148/football-database)

The project uses the `games.csv` file. The dataset is available under the CC0: Public Domain licence.

## Features and Target
The model uses three pre-match betting odds as input features:

- `B365H` – Bet365 home win odds.
- `B365D` – Bet365 draw odds.
- `B365A` – Bet365 away win odds.

The target variable is the match result: Home win, Draw or Away win.

## Machine Learning Models
Three models were tested:

1. Dummy Classifier (baseline).
2. Decision Tree Classifier.
3. Logistic Regression.

The data was split chronologically into training (60%), validation (20%) and testing (20%) sets.

## Results
The Decision Tree achieved the best test accuracy of approximately 53.5%, compared with 52.7% for Logistic Regression and 40.8% for the Dummy Classifier.

## Tools and Libraries
- Python
- Google Colab
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

## How to Use
1. Download or open the notebook in this repository.
2. Open it using Google Colab.
3. Download the dataset from the Kaggle link above.
4. Upload the dataset to Colab and run the notebook cells in order.
