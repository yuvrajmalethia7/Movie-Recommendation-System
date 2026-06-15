# Movie Recommendation System

A movie recommendation system built using the MovieLens dataset that combines Collaborative Filtering, Content-Based Filtering, and a Hybrid Recommendation approach.

The system analyzes user ratings and movie genres to generate personalized movie recommendations. A hybrid model was developed by combining SVD-based predictions with movie popularity scores, improving recommendation accuracy over standalone collaborative filtering.

## Features

- Collaborative Filtering using Singular Value Decomposition (SVD)
- Content-Based Filtering using genre similarity and cosine similarity
- Hybrid Recommendation Model (SVD + popularity-based scoring)
- Data preprocessing and feature engineering
- Exploratory Data Analysis (EDA)
- Model evaluation using regression metrics

## Dataset

The project uses the MovieLens dataset containing:

- movies.csv
- ratings.csv
- tags.csv

Dataset source:
https://grouplens.org/datasets/movielens/

## Data Preprocessing

- Removed missing values
- Extracted release years from movie titles using regular expressions
- Merged movie and rating datasets
- One-hot encoded movie genres using MultiLabelBinarizer
- Filtered movies with fewer than 30 ratings

## Exploratory Data Analysis

EDA was performed to understand:

- Genre distribution
- Rating distribution
- Popular movies
- User rating behavior

Key observations:

- Drama and Comedy were the most common genres
- Most ratings were concentrated between 3.0 and 4.0
- Popular movies generally received more stable ratings

## Recommendation Models

### Collaborative Filtering (SVD)

- Created a User × Movie rating matrix
- Applied Singular Value Decomposition (SVD)
- Predicted ratings for unrated movies
- Restricted predictions to the valid rating range (0.5–5.0)

### Content-Based Filtering

- Used movie genres as features
- Applied one-hot encoding on genres
- Computed cosine similarity between movies
- Recommended movies with similar genre profiles

### Hybrid Model

The hybrid model combines:

Prediction = 0.5 × SVD Prediction + 0.5 × Popularity Score

This improves prediction stability, especially for movies with fewer ratings.

## Results

| Metric |   SVD  | Hybrid |
|--------|--------|--------|
|   MSE  | 2.0893 | 0.6042 |
|   MAE  | 1.1606 | 0.6288 |

The hybrid model significantly improved prediction accuracy by reducing the impact of sparse ratings.

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

## Project Structure

```text
Movie-Recommendation-System/
│
├── Movie_Recommendation_System.ipynb
├── movies.csv
├── ratings.csv
├── tags.csv
├── README.md
└── requirements.txt
```

## Installation

Clone the repository:

```bash
git clone https://github.com/your-username/movie-recommendation-system.git
cd movie-recommendation-system
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the notebook:

```bash
jupyter notebook
```

## Future Improvements

- Neural Collaborative Filtering
- Streamlit or Flask web application
- Temporal recommendation analysis
- Deep learning-based recommendation models
- REST API deployment

## Author

Yuvraj Malethia

B.E. Computer Science & Engineering  
Thapar Institute of Engineering & Technology