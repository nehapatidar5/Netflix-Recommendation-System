# Netflix Recommendation System

### Project Overview

This project builds a personalized movie recommendation system using Collaborative Filtering and Singular Value Decomposition (SVD). It analyzes Netflix user ratings and predicts ratings for movies based on user preferences.

### Dataset

The project uses two datasets:

- "combined_data_1.txt.zip( https://drive.google.com/file/d/1wChIGE_v4Zh4DG_goly9oIRaNmDb_3Ou/view?usp=sharing )" – Contains customer IDs and movie ratings.
- "movie_titles.csv( https://drive.google.com/file/d/1K8lzRXj6W5WhsfIzJ24fE6JLjrwUv6o5/view?usp=sharing )" – Contains movie IDs, release years, and movie names.

### Dataset Information:

- Total records: 24,058,263
- Total movies: 4,499
- Total unique customers: 470,758
- Records after removing missing ratings: 24,053,764

### Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-Surprise
- Singular Value Decomposition (SVD)
- Google Colab

### Project Workflow

1. Data Loading and Exploration: Loaded the Netflix ratings dataset and explored its structure, dimensions, and rating distribution.

2. Data Preprocessing: Identified movie IDs from the dataset, removed missing rating rows, and converted customer IDs into integer format.

3. Exploratory Data Analysis: Calculated the total number of movies, unique customers, and distribution of ratings from 1 to 5 stars.

4. Pre-filtering: Applied the 60th percentile benchmark to filter out movies with fewer than 908 ratings and customers who rated fewer than 36 movies.

5. Model Building: Used the Scikit-Surprise library and SVD algorithm to build the recommendation model. The model was trained and evaluated using a sample of 100,000 ratings.

6. Model Evaluation: Applied 3-fold cross-validation using RMSE as the evaluation metric.

7. Movie Recommendations: Predicted movie ratings for a selected customer (Customer ID: 1331154), sorted the movies by estimated ratings, and displayed the top 10 recommendations.

### Model Performance

The SVD model achieved the following RMSE values across three cross-validation folds:

- Fold 1: 1.0172
- Fold 2: 1.0236
- Fold 3: 1.0200

**Average RMSE: Approximately 1.0203**

### Conclusion

In this project, I developed a Netflix Recommendation System using Collaborative Filtering and the SVD algorithm. I performed data preprocessing, exploratory data analysis, and pre-filtering to retain meaningful user and movie ratings. I evaluated the model using 3-fold cross-validation and generated personalized movie recommendations based on predicted ratings.

The project demonstrates how collaborative filtering can be used to identify user preferences and recommend movies.
