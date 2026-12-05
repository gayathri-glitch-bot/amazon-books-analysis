\# Amazon Best-Selling Books Analysis



\## Overview

Exploratory data analysis of Amazon's top 50 best-selling books for each year from 2009 to 2019. The project cleans the data and explores prices, ratings, reviews, genres, authors and trends over time, using Python, Pandas and Matplotlib.



\## Dataset

\- Source: "Amazon Top 50 Bestselling Books 2009 - 2019" on Kaggle (CC0 licence, free to use). Credit: \[author name shown on the Kaggle page]

\- 550 rows (one per best-seller entry per year), covering 351 unique books

\- Columns: Name, Author, User Rating, Reviews, Price, Year, Genre



\## Tools Used

Python, Pandas, NumPy, Matplotlib, Jupyter Notebook, Git and GitHub



\## What I Did

\- Loaded and inspected the data (shape, data types, summary statistics)

\- Checked for missing values and duplicate rows (none found)

\- Found 12 books with a price of 0 and excluded them from price analysis only, keeping the original data unchanged

\- Noticed that many books appear in several years, so I counted unique titles when counting books or authors

\- Compared prices, ratings and reviews across genres and years

\- Built 5 charts with Matplotlib and saved them as images



\## Key Findings

\- Non Fiction books are more expensive than Fiction: about $14.89 on average, against about $11.37.

\- Most best-sellers cost between $5 and $20. A few outliers, such as a $105 psychiatry reference book, pull the average above the median.

\- Ratings are very high and tightly bunched: the average is 4.62, the most common rating is 4.8, and almost every book is rated 4.3 or above.

\- Price and rating have only a weak relationship (correlation of about -0.12), and the number of reviews has almost no relationship with rating (about -0.003).

\- Average price fell from roughly $15 (2009 to 2014) to roughly $10 by 2019.

\- Children's and young-adult authors lead the list: Jeff Kinney (12 books), Rick Riordan (10) and Stephenie Meyer (7).



\## Charts

!\[Price distribution](images/price\_histogram.png)

!\[Average price by genre](images/avg\_price\_by\_genre.png)

!\[Top authors](images/top\_authors.png)

!\[Average price by year](images/price\_by\_year.png)

!\[Reviews vs rating](images/reviews\_vs\_rating.png)



\## Limitations

\- The Genre column has only two values (Fiction and Non Fiction), so genre analysis is simple.

\- Correlation does not show cause. A weak correlation only means the two columns do not move together in a straight line.

\- The data does not explain why prices fell after 2014.



\## How to Run

1\. Install the libraries: `pip install pandas numpy matplotlib jupyter`

2\. Start Jupyter: `jupyter notebook`

3\. Open `notebooks/01\_data\_exploration.ipynb` and choose Kernel, then Restart \& Run All



\## Project Structure

\- `data/`: the CSV dataset

\- `notebooks/`: the analysis notebook

\- `images/`: saved charts

