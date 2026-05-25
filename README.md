# Hybrid Recommendation System

A movie recommendation system that combines Content-Based Filtering 
and Collaborative Filtering to give users personalized recommendations.

## Dataset
Synthetic/sample dataset generated within the project 
(30 users, 50 movies, 571 ratings on a 1-5 scale). 
Can be replaced with any real ratings + items CSV.

## What it does
- Content-Based Filtering using TF-IDF + Cosine Similarity on movie features
- Collaborative Filtering using SVD (Matrix Factorization) via the Surprise library
- Combines both into a weighted hybrid score (adjustable alpha)
- Handles the cold-start problem for new users
- Evaluates using RMSE, MAE, and Precision@K

## Results
- Collaborative Filter RMSE: 1.22 | MAE: 0.99
- Generates top-N ranked recommendations per user
- Tested across multiple alpha weights (0.3 to 0.9)

## How to run
Open the notebook in Jupyter/Colab and run all cells.

## Tools
Python, scikit-learn, scikit-surprise, pandas, numpy, matplotlib, seaborn
