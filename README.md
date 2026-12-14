# What Makes a Music Artist Successful?

Group project for Programming for Data Science (NOVA IMS, 2026/2027) · Group 13

**Group members:** José Jesus (20251389), Lara Barradas (20251397), Lara Manso (20251364), Zahra Ahamed (20251382)

## About the project

This project analyses a dataset of the 500 most-streamed artists on a music streaming platform to find what their success is associated with. The dataset is cleaned and explored, each artist's birthplace and its coordinates are scraped from Wikipedia (starting from the Main Page) to build interactive maps, and the artists are compared in an interactive "Battle of the Stars".

## Notebooks

The notebooks must be run in this order, because each one uses a file created by a previous one.

| Notebook | Sections | Reads | Creates |
|---|---|---|---|
| Group13_PDS_2627_1_Data_Wrangling.ipynb | 1. Introduction · 2.1 Data cleaning (Q1) · 2.2 Exploratory analysis (Q2) · 2.3 Data updates (Q3) | artist_streams.csv | artist_streams_cleaned.csv |
| Group13_PDS_2627_2_Analysis.ipynb | 2.4 Career length and collaborations (Q4) · 2.5 Additional insights (Q5) | artist_streams_cleaned.csv | – |
| Group13_PDS_2627_3_Web_Scraping.ipynb | 3.1 Web scraping of birthplaces and coordinates | artist_streams_cleaned.csv | artist_streams_with_locations.csv |
| Group13_PDS_2627_4_Maps_and_DSA.ipynb | 3.2 Interactive maps · 4. Battle of the Stars · 5. Conclusions | artist_streams_with_locations.csv | – |

## Data files

| File | Description |
|---|---|
| artist_streams.csv | Original dataset (511 rows) |
| artist_streams_cleaned.csv | Cleaned dataset (500 artists) |
| artist_streams_with_locations.csv | Cleaned dataset with the scraped birthplace, coordinates and scraping status of each artist |
| scrape_progress.csv | Saved scraping results; notebook 3 resumes from this file instead of scraping again |
| scrape_test.csv | Results of the scraping test on 5 artists |

## How to run

1. Install the packages: `pip install pandas matplotlib seaborn plotly ipywidgets requests beautifulsoup4 selenium`
2. Keep all files in the same folder and run the notebooks in the order above.
3. Notebook 3 needs an internet connection to open the Wikipedia Main Page. The Selenium check needs Google Chrome; if it is not available, the cell prints a message and the notebook continues. To scrape everything again, delete `scrape_progress.csv` (this takes a long time).

The scraping was run on 10 November 2026. Since Wikipedia pages change over time, scraping again on another date may give slightly different results.

## Main results

- Birthplace and coordinates found for 454 of the 500 artists (90.8%), with every uncertain match checked by hand.
- Drake, Taylor Swift and Bad Bunny are far ahead in total streams; Bad Bunny leads in streams per career year.
- Artists who balance solo and collaborative work, debuted in the streaming era and work in genres with a global audience (Hip-Hop, EDM, R&B, Reggaeton) tend to have more streams.
- A Career Score (popularity, momentum, guest reach and longevity) and a similar-artist recommender complete the Battle of the Stars.

## Package versions

Python 3.13.15 · pandas 3.0.6 · matplotlib 3.11.2 · seaborn 0.13.2 · plotly 7.1.0 · ipywidgets 8.1.9 · requests 2.34.2 · beautifulsoup4 4.15.0 · selenium 4.47.0
