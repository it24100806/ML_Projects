# 🎬 Movie Recommendation System

### Content-Based Movie Recommendation Using TF-IDF and Cosine Similarity

## 📌 Project Overview

This project was developed as part of my **Syntecxhub Machine Learning Internship**.

The Movie Recommendation System is designed to recommend movies based on their content, including genres and user-generated tags. It uses a Content-Based Filtering approach to identify movies with similar characteristics.

The system applies **TF-IDF (Term Frequency-Inverse Document Frequency)** to convert movie information into numerical feature vectors and **Cosine Similarity** to measure the similarity between movies.

The project was implemented using Python in Google Colab with the MovieLens Latest Small dataset.

## 🎯 Project Objectives

- Understand and explore the MovieLens dataset.
- Perform data cleaning and preprocessing.
- Analyse movie genres, ratings and tags through Exploratory Data Analysis (EDA).
- Apply feature engineering by combining movie genres and tags.
- Build a content-based recommendation model using TF-IDF.
- Calculate movie similarity using Cosine Similarity.
- Generate relevant movie recommendations based on a selected movie.
- Evaluate recommendation results using available user ratings.

## 📂 Dataset Information

This project uses the official **MovieLens Latest Small Dataset** provided by GroupLens.

Dataset source: https://grouplens.org/datasets/movielens/latest/

The dataset contains four CSV files:

| Dataset | Records | Description |
|---|---:|---|
| movies.csv | 9,742 | Movie IDs, titles and genres |
| ratings.csv | 100,836 | User ratings for movies |
| tags.csv | 3,683 | User-generated movie tags |
| links.csv | 9,742 | External movie identifiers |

**Dataset overview:**
- 9,742 movies
- 100,836 ratings
- 610 users
- 3,683 tag records

## 🛠️ Technologies and Libraries

**Programming Language**
- Python

**Development Environment**
- Google Colab

**Libraries and Tools**
- Pandas – Data manipulation and preprocessing
- NumPy – Numerical operations
- Matplotlib – Data visualization
- Scikit-learn – Machine learning and feature extraction

**Machine Learning Techniques**
- Content-Based Filtering
- TF-IDF Vectorization
- Cosine Similarity

## ⚙️ Project Workflow

The project was completed through the following stages:

### 1. Data Understanding

Loaded the four CSV files and explored their dimensions, columns, data types and sample records to understand the dataset structure.

### 2. Data Cleaning and Preprocessing

- Checked missing values and duplicate records.
- Inspected repeated movie titles and used `movieId` as the unique movie identifier.
- Handled movies without listed genres.
- Removed the non-content tag `In Netflix queue` from recommendation features.
- Checked relationships between movies, ratings and tags.

### 3. Feature Engineering

Combined movie genres and user-generated tags into a single feature column called `content_features`.

The combined information was used to represent the content of each movie.

### 4. Exploratory Data Analysis (EDA)

Performed analysis to understand:
- Movie rating distribution.
- Most popular movie genres.
- Most-rated movies.
- Ratings per user.
- Tags per movie.
- Average rating versus number of ratings.

### 5. TF-IDF Vectorization

Applied TF-IDF to convert movie genres and tags into numerical feature vectors.

The resulting TF-IDF matrix contains **9,742 movies and 1,674 features**.

### 6. Cosine Similarity

Used Cosine Similarity to calculate how similar movies are based on their numerical feature vectors.

Movies with higher similarity scores are considered more similar according to the available content features.

### 7. Movie Recommendations

Developed a Python recommendation function that:
- Accepts a movie title.
- Finds the selected movie.
- Calculates similarity scores against other movies.
- Excludes the selected movie itself and movies without usable content features.
- Sorts movies by similarity.
- Returns the top recommended movies.

### 8. Model Evaluation

Conducted exploratory evaluation using available user ratings.

Two movies were selected for testing:
- Toy Story (1995)
- Jumanji (1995)

Compared the average ratings of recommended movies against a baseline of other ratings from users who rated the selected movie at least 4.0.

## 📊 Recommendation Results

### Toy Story (1995)

| Recommended Movie | Similarity Score |
|---|---:|
| A Bug's Life, A (1998) | 0.862225 |
| Toy Story 2 (1999) | 0.644038 |
| Guardians of the Galaxy 2 (2017) | 0.367650 |
| Tale of Despereaux, The (2008) | 0.357912 |
| Antz (1998) | 0.357912 |

### Jumanji (1995)

| Recommended Movie | Similarity Score |
|---|---:|
| Tomb Raider (2018) | 0.356156 |
| Night at the Museum (2006) | 0.353553 |
| Alice Through the Looking Glass (2016) | 0.302565 |
| Water Horse: Legend of the Deep, The (2007) | 0.302565 |
| Gulliver's Travels (1996) | 0.302565 |

### Exploratory Evaluation Results

| Original Movie | Recommended Average Rating | Baseline Average Rating | Difference |
|---|---:|---:|---:|
| Toy Story | 3.887 | 3.512 | +0.375 |
| Jumanji | 3.469 | 3.661 | -0.192 |

**Evaluation note:** These results represent an exploratory comparison, not a formal recommendation accuracy test. The number of ratings available for recommended movies was limited and differed from the baseline. Missing ratings do not indicate negative user feedback.

## 📈 Project Visualizations

The project includes visualizations to understand the dataset and recommendation results.

The main graphs include:

1. Movie Rating Distribution
2. Most Popular Movie Genres
3. Top 10 Most-Rated Movies
4. Toy Story Recommendation Similarity Scores
5. Jumanji Recommendation Similarity Scores
6. Recommended Movies vs Baseline Average Ratings
7. Recommendation Rating Coverage
8. Ratings per User Distribution
9. Tags per Movie Distribution
10. Average Rating vs Number of Ratings
11. Cosine Similarity Score Distribution

## 🚀 How to Run the Project

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY_NAME.git
```

### Step 2: Open Google Colab

Visit https://colab.research.google.com/

### Step 3: Upload the Notebook

Open the project `.ipynb` notebook in Google Colab.

### Step 4: Download the Dataset

Download the MovieLens Latest Small dataset from:

https://grouplens.org/datasets/movielens/latest/

Extract the ZIP file and load the four CSV files into the notebook.

### Step 5: Install Required Libraries

```python
!pip install pandas numpy matplotlib scikit-learn
```

### Step 6: Run the Notebook

Execute the notebook cells in order, from data loading and preprocessing through recommendation generation and evaluation.

## ⚠️ Limitations

- User-generated tags are available for only a small portion of the movie catalogue.
- Some movies do not have usable content features.
- Recommendations are based on genres and tags rather than individual user preferences.
- Movies with similar genres may not always match a user's interests.
- The evaluation is exploratory and does not establish formal recommendation accuracy.

## 🔮 Future Improvements

- Implement a hybrid recommendation system.
- Integrate collaborative filtering.
- Include additional movie metadata.
- Develop personalised recommendations.
- Build a web application using Flask or FastAPI.
- Perform more comprehensive recommendation evaluation.

## 📚 References

1. GroupLens Research – MovieLens Dataset: https://grouplens.org/datasets/movielens/latest/
2. Scikit-learn – TF-IDF Vectorizer: https://scikit-learn.org/stable/modules/generated/sklearn.feature_extraction.text.TfidfVectorizer.html
3. Scikit-learn – Cosine Similarity: https://scikit-learn.org/stable/modules/generated/sklearn.metrics.pairwise.cosine_similarity.html

## 👨‍💻 Author

**Software Engineering & Data Science Undergraduate**

Developed as part of the **Syntecxhub Machine Learning Internship**.

---

⭐ Thank you for visiting this project! Feel free to explore the repository and learn more about content-based movie recommendation systems.