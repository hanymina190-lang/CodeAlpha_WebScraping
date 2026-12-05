# CodeAlpha - Web Scraping & Data Analysis

## Project Overview

This project focuses on extracting book information from the **Books to Scrape** website using Python and performing Exploratory Data Analysis (EDA) to discover useful insights from the collected data.

The project was developed as part of the **CodeAlpha Data Analytics Internship Program**.

## Project Objectives

- Extract book data from a website using Web Scraping.
- Collect and organize book information.
- Clean and transform the extracted data.
- Analyze book prices and ratings.
- Create visualizations to understand data patterns.

## Tools & Technologies

- **Python** – Main programming language.
- **Requests** – Sending HTTP requests to the website.
- **BeautifulSoup** – Parsing HTML and extracting data.
- **Pandas** – Data cleaning and manipulation.
- **Matplotlib** – Data visualization.
- **Google Colab** – Development environment.

## Data Source

Website: [Books to Scrape](https://books.toscrape.com/)

Books to Scrape is a website designed for practicing web scraping techniques.

## Dataset Description

The collected dataset contains the following columns:

| Column | Description |
|---|---|
| Title | Book title |
| Price | Book price in GBP (£) |
| Rating | Book rating from 1 to 5 |
| Availability | Book availability status |

## Project Workflow

### 1. Web Scraping
- Accessing the website using Requests.
- Parsing HTML content using BeautifulSoup.
- Extracting book titles, prices, ratings, and availability.

### 2. Data Collection
- Navigating through multiple website pages.
- Collecting book information.
- Storing the extracted data in a structured format.

### 3. Data Cleaning
- Removing unwanted characters from prices.
- Converting prices into numeric values.
- Converting ratings into numerical values.
- Checking for missing values.

### 4. Exploratory Data Analysis (EDA)
- Calculating average book prices.
- Identifying the most expensive and cheapest books.
- Analyzing rating distributions.
- Comparing average prices across different ratings.

### 5. Data Visualization
Creating charts to better understand the collected data.

## Data Visualizations

### Rating Distribution

![Rating Distribution](rating_distribution.png)

### Price Distribution

![Price Distribution](price_distribution.png)

## Repository Structure

```text
CodeAlpha_WebScraping/
│
├── CodeAlpha_Web_Scraping.ipynb
├── CodeAlpha_Books_Dataset.csv
├── rating_distribution.png
├── price_distribution.png
└── README.md
```

## How to Run the Project

1. Clone or download this repository.
2. Open the Jupyter Notebook using Google Colab or Jupyter Notebook.
3. Install the required libraries if they are not already installed:

```python
!pip install requests beautifulsoup4 pandas matplotlib
```

4. Run the notebook cells sequentially.
5. Explore the dataset and visualizations.

## Key Insights

The analysis explores:

- Average book prices.
- Highest and lowest book prices.
- Distribution of book ratings.
- Average price for each rating.
- Most expensive and cheapest books.

## Author

**Mina Hany**

Computer Engineering & Artificial Intelligence Student  
Data Analytics Intern - CodeAlpha
