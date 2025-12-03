## Data Analysis on Athens' Airbnb Rentals

This project focuses on the analysis, processing, and modeling of Airbnb datasets across multiple years. It is split into two main components: exploratory data mining techniques (Part 1) and sentiment analysis with similarity modeling (Part 2).

Through a combination of classical data mining approaches, NLP techniques, geospatial mapping, and machine learning models, this study explores key patterns in Airbnb listings and reviews, answers a series of research questions, and implements practical recommendation and sentiment-classification systems.

*This project was developed as part of the Data Mining Techniques course at NKUA*

### Team members
- Gerasimos Bekos ([LinkedIn](https://linkedin.com/in/gerasimos-bekos))
- Dimitrios Stefanos Porichis ([LinkedIn](https://www.linkedin.com/in/dimitrios-stefanos-porichis/))


## Contents

This project includes two Jupyter Notebook implementations:

- Part 1: Exploratory Analysis & Recommendation System
- Part 2: Sentiment Analysis & Similarity Modeling

`WIP: English Translation of notebooks is coming soon`

## Part 1: Data Mining Techniques (Exploration & Recommendations)

Notebook can be found under `/Data_Mining_Part_1.ipynb`

Part 1 focuses on understanding the structure of the Airbnb dataset, identifying trends, and building simple recommendation and text-mining components.

### Main Features

- **Data Cleaning**
    - Duplicate handling
    - Missing-value treatment
    - Dataset alignment across multiple years
- **Exploratory Data Analysis**
    - Price distributions and temporal patterns
    - Listing frequency per neighbourhood
    - Room-type trends and comparisons
    - Neighborhood-level price normalization
- **Geospatial Visualization**
    - Folium-based interactive maps of listings
- **Text Mining**
    - Word cloud generation for key listing fields
    - Amenity classification and frequency analysis
- **Recommendation System**
    - TF-IDF vectorization of descriptions
    - Cosine similarity search
    - Function for retrieving top similar listings
    - Collocation detection using NLP methods

## Part 2: Data Mining Techniques (Sentiment & Similarity)

Notebook can be found under `/Data_Mining_Part_2.ipynb`

Part 2 focuses on natural-language sentiment classification, evaluation of multiple machine-learning models, and similarity metrics across review datasets.

### Main Features

- **Data Cleaning**
    - English-language filtering
    - Timestamp and review-content processing
- **Sentiment Analysis**
    - Hugging Face model inference
    - Label post-processing and filtering
    - Sentiment trends across time windows
- **Machine Learning Classifiers**
    - SVM
    - Random Forest
    - K-Nearest Neighbors
    - Preprocessing pipeline (tokenization, vectorization)
- **Similarity Metrics**
    - Jaccard similarity
    - Cosine similarity
    - Semantic neighbourhood exploration

## Dataset Notes

- Datasets include Airbnb listings and review files from multiple years.
- Most operations assume CSV format with consistent field names.
- For geospatial tasks, latitude and longitude fields must be present.

