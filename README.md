# Advanced Analysis and Reporting of Language Trends Using NLP

## Project Overview

This project focuses on analyzing language patterns and topic trends in news headlines using Natural Language Processing (NLP) techniques. The main goal is to identify frequently used words, discover hidden topics, analyze common phrases, and understand how news topics change over time.

The project uses the publicly available **HuffPost News Category Dataset** and applies various NLP and machine learning techniques to extract meaningful insights from textual data.

## Objectives

- Collect and explore a publicly available news dataset.
- Clean and preprocess textual data.
- Perform tokenization and stopword removal.
- Identify frequently occurring words and phrases.
- Apply TF-IDF vectorization.
- Perform topic modeling using Latent Dirichlet Allocation (LDA).
- Analyze topic distribution and yearly trends.
- Visualize language patterns and topic trends.

## Dataset Information

**Dataset:** HuffPost News Category Dataset

- Initial Records: 209,527
- Columns: 6
- Unique Categories: 42
- Date Range: January 2012 – September 2022

### Dataset Columns
- `link` – News article URL
- `headline` – News headline
- `category` – News category
- `short_description` – Article description
- `authors` – Author name
- `date` – Publication date

## Technologies and Libraries Used

- Python
- Google Colab
- Pandas
- NumPy
- NLTK
- Scikit-learn
- Matplotlib
- Seaborn
- WordCloud

## Project Workflow

### 1. Data Collection and Exploration
Loaded the HuffPost News Category Dataset and explored its structure, columns, data types, missing values, duplicate records, and publication dates.

### 2. Data Cleaning and Preprocessing
- Removed duplicate records.
- Converted dates into datetime format.
- Converted text into lowercase.
- Removed URLs, HTML tags, special characters, and extra spaces.
- Combined headlines and short descriptions.
- Extracted year and month features.

### 3. Text Processing
- Tokenization using NLTK.
- English stopword removal.
- Word frequency analysis.
- Bigram extraction.

### 4. TF-IDF Analysis
Applied TF-IDF vectorization to convert textual data into numerical features and identify important words and phrases.

### 5. Topic Modeling
Applied Latent Dirichlet Allocation (LDA) with 8 topics to discover hidden themes within the news articles.

### 6. Trend Analysis
Performed:
- Topic distribution analysis.
- Yearly topic trend analysis.
- Yearly topic percentage analysis.
- News category trend analysis.

### 7. Data Visualization
Generated visualizations to understand the results:
- Top 20 Words Frequency Chart.
- WordCloud.
- Topic Distribution Chart.
- Yearly Topic Trends.
- Topic Heatmap.
- Category Trends Chart.

## Key Observations

- Politics was the most frequently represented category in the dataset.
- The dataset contained 42 unique news categories.
- Word frequency analysis helped identify commonly used vocabulary.
- Bigram analysis identified frequently occurring two-word expressions.
- LDA was used to discover eight hidden topics.
- Yearly analysis provided insights into changes in topic representation over time.

## Project Deliverables

- Cleaned News Dataset (CSV)
- Final Processed Dataset (CSV)
- Word Frequency Analysis (CSV)
- Bigram Analysis (CSV)
- LDA Topic Analysis (CSV)
- Yearly Topic Trends (CSV)
- Category Trends (CSV)
- LDA Evaluation Results (CSV)
- Six Visualization Images
- Complete Project Results (ZIP)
- Google Colab Notebook

## Learning Outcomes

Through this project, I gained practical experience in:
- Working with large textual datasets.
- Text cleaning and preprocessing.
- Applying NLP techniques.
- Feature extraction using TF-IDF.
- Topic modeling using LDA.
- Analyzing language and topic trends.
- Creating meaningful data visualizations.
- Interpreting machine learning results.

## Conclusion

This project demonstrates how Natural Language Processing and machine learning techniques can be used to analyze large collections of news articles, identify hidden topics, and understand language patterns over time.

It strengthened my practical knowledge of Python, NLP, data preprocessing, topic modeling, and data visualization.

## Author

**Shreyansh Mishra**

**Domain:** Data Science | Natural Language Processing

**Tools:** Python, NLP, Machine Learning, Data Visualization
