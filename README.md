# 🎵 Song Genre Classifier

## Overview

This project classifies songs into one of five genres (Country, Rock, Hip-Hop, Pop, and R&B) based purely on their lyrics. Using a dataset of over 62,000 songs, we explore the correlation between lyrical content and musical genre.

The primary goal is to build an effective text classification model. We benchmarked several approaches, including Logistic Regression and various Naïve Bayes models, ultimately identifying **Multinomial Naïve Bayes** with text cleaning as the most accurate classifier.

Beyond classification, the project also includes analysis to generate genre-specific **WordClouds** and identify lyrical trends.

---

## Key Features

* **Genre Prediction:** Classify any given song lyrics into one of five major genres.

* **Model Benchmarking:** Compares the performance of different NLP feature extraction techniques (Count Vectorizer, TF-IDF) and classification models.

* **Data Analysis:** Includes Exploratory Data Analysis (EDA) and a confusion matrix to understand the distribution of genres in the dataset.

* **Lyrical Insights:** Generates genre-specific WordClouds to visualize the most frequent and indicative words for each style of music.

---

## Tech Stack

* **Language:** Python

* **Libraries:**

    * `pandas` for data manipulation

    * `scikit-learn` for machine learning (Logistic Regression, Naïve Bayes, TF-IDF, Count Vectorizer)

    * `NLTK` for natural language processing and text cleaning

    * `matplotlib` & `seaborn` for data visualization

    * `wordcloud` for generating word cloud images

---

## Usage

To get started with this project, follow these steps:

1\.  **Clone the repository:**

    ```bash

    git clone [https://github.com/yojit-6073/lyrics-genre-classifier]

    cd SongGenreClassifiernlp

    ```

2\.  **Install dependencies:**

    It's recommended to create a virtual environment first.

    ```bash

    pip install -r requirements.txt

    ```

    *(Note: You may need to create a `requirements.txt` file if one doesn't exist.)*

3\.  **Run the notebook:**

    Launch Jupyter and open the `SongGenreClassifier.ipynb` notebook to see the full analysis, model training, and results.

    ```bash

    jupyter notebook

    ```
