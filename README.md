# Books to Scrape - Web Scraping Project

## Project Overview

This project is a web scraping pipeline built with Python to extract book information from the Books to Scrape website.

The objective was to collect structured data from multiple web pages, handle pagination, clean the extracted information, and save the final dataset as a CSV file.

## Source Website

Website scraped:

https://books.toscrape.com/

## Features

* Scraped book data from multiple pages
* Handled website pagination automatically
* Extracted 1,000 book records
* Collected:

  * Book title
  * Price
  * Stock availability
  * Rating
* Converted rating values from text format into numerical values
* Stored the scraped data in CSV format

## Technologies Used

* Python
* Requests
* BeautifulSoup
* Pandas
* Jupyter Notebook

## Project Workflow

```
Website
   |
   ↓
Requests library
   |
   ↓
BeautifulSoup HTML parsing
   |
   ↓
Extract book information
   |
   ↓
Data cleaning with Pandas
   |
   ↓
Export CSV dataset
```

## Data Extracted

| Column | Description                                 |
| ------ | ------------------------------------------- |
| book   | Title of the book                           |
| price  | Price of the book in GBP                    |
| stock  | Availability status                         |
| rating | Book rating converted into numerical format |

## Project Structure

```
Books-to-Scrape/
│
├── Data/
│   └── books_scraped.csv
│
├── notebook/
│   └── scrap_book.ipynb
│
├── requirements.txt
│
└── README.md
```

## Installation

Clone this repository:

```bash
git clone https://github.com/Rahulsingh1945/books-to-scrape.git
```

Navigate into the project folder:

```bash
cd Books-to-Scrape
```

Install required libraries:

```bash
pip install -r requirements.txt
```

## How to Run

1. Open the Jupyter Notebook:

```
notebook/scrap_book.ipynb
```

2. Run the notebook cells.

3. The scraper will:

   * Request website pages
   * Extract book details
   * Navigate through all pages
   * Store collected data

4. The final dataset will be saved as:

```
Data/books_scraped.csv
```

## Results

The scraper successfully collected:

* Total books scraped: 1,000
* Pages processed: 50

The final dataset is structured and ready for further analysis using Python, Excel, SQL, or visualization tools.

## Future Improvements

Possible improvements:

* Add error handling for failed requests
* Add logging system
* Store data in a database
* Schedule automatic scraping
* Add more extracted fields

GitHub:
https://github.com/Rahulsingh1945