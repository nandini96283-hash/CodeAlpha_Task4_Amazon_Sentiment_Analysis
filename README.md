# Amazon Reviews Sentiment Analysis - CodeAlpha Task 4

## Project Overview

This project focuses on analyzing customer reviews from Amazon and classifying them into Positive, Negative, and Neutral sentiments using Natural Language Processing (NLP) techniques.

The project uses the VADER Sentiment Analyzer from NLTK to determine the sentiment of customer reviews and uses visualization techniques to understand overall customer opinions and emotions.

## Objective

The main objectives of this project are:

- Analyze Amazon customer reviews.
- Clean and prepare the review dataset.
- Classify reviews into Positive, Negative, and Neutral sentiments.
- Analyze the percentage distribution of different sentiments.
- Identify frequently occurring words in positive and negative reviews.
- Perform emotion analysis on customer reviews.
- Visualize customer sentiment and emotion patterns.
- Generate an analyzed CSV file for further use.

## Technologies Used

- Python
- Pandas
- NumPy
- NLTK
- Matplotlib
- Seaborn
- WordCloud

## Dataset

The project uses the `amazon.csv` dataset containing Amazon customer review information.

The analysis mainly uses the following columns:

- `reviews.text` - Customer review text
- `reviews.rating` - Customer rating

## Data Preprocessing

The following preprocessing steps were performed:

1. Loaded the Amazon reviews dataset using Pandas.
2. Checked the dataset shape and information.
3. Checked for missing values.
4. Selected the required review text and rating columns.
5. Removed rows containing missing values.

## Sentiment Analysis

The VADER Sentiment Analyzer from NLTK was used to classify customer reviews.

Reviews were classified based on their compound sentiment score:

- Compound score >= 0.05 → Positive
- Compound score <= -0.05 → Negative
- Otherwise → Neutral

A new `Sentiment` column was created containing the sentiment classification for each review.

## Visualizations

### 1. Sentiment Distribution

A count plot was created to compare the number of Positive, Negative, and Neutral reviews.

### 2. Sentiment Percentage

A pie chart was created to show the percentage distribution of each sentiment category.

### 3. Positive Reviews Word Cloud

A word cloud was generated from positive reviews to identify frequently occurring words and common themes related to customer satisfaction, product quality, and usefulness.

### 4. Negative Reviews Word Cloud

A word cloud was generated from negative reviews to identify commonly occurring words and potential customer concerns.

### 5. Emotion Analysis

Customer reviews were further categorized into four emotion groups:

- Very Happy
- Happy
- Neutral
- Unhappy

A count plot was used to visualize the distribution of these emotions.

## Output

The processed dataset containing sentiment and emotion classifications is saved as:

`Amazon_Sentiment_Analysis.csv`

The output file contains the analyzed customer reviews along with their sentiment and emotion categories.

## Key Insights

- The majority of customer reviews are Positive.
- Positive reviews significantly outnumber Negative reviews.
- Word clouds reveal common themes in customer feedback.
- Emotion analysis shows that customers are generally satisfied.
- Negative feedback can help identify areas that require improvement.
- Sentiment analysis can support product development, marketing, and customer experience decisions.

## How to Run the Project

1. Clone this repository.
2. Make sure Python is installed.
3. Install the required libraries.
4. Open the Jupyter Notebook.
5. Keep `amazon.csv` in the same folder as the notebook.
6. Run the notebook cells sequentially.
7. The processed results will be saved as `Amazon_Sentiment_Analysis.csv`.

## Project Structure

CodeAlpha_Task4_Amazon_Sentiment_Analysis/
│
├── CodeAlpha_Task4_Amazon_Sentiment_Analysis.ipynb
├── amazon.csv
├── Amazon_Sentiment_Analysis.csv
└── README.md

## Conclusion

This project demonstrates the use of Natural Language Processing and sentiment analysis to understand customer opinions from Amazon reviews.

The VADER Sentiment Analyzer was used to classify reviews into Positive, Negative, and Neutral categories. Bar charts, pie charts, and word clouds were used to visualize sentiment patterns and common themes in customer feedback.

Overall, the analysis shows how sentiment analysis can help businesses understand customer satisfaction, identify areas for improvement, and support data-driven marketing and product development decisions.
