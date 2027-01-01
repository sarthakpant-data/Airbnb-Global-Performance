# Global Airbnb Performance Dashboard

An interactive Power BI dashboard exploring Airbnb listings, pricing, ratings, and review activity across 10 cities.

## Overview

This project analyzes the Airbnb Listings & Reviews dataset from Maven Analytics. The dashboard brings listing, host, pricing, rating, and review data together to help explore marketplace patterns across cities and room types.

It includes **279,712 listings**, **182,024 hosts**, **144 property types**, and **5.37 million reviews** across **10 cities**.

## Dashboard Preview

![Dashboard overview](Images/Dashboard_Overview.PNG)

## Dashboard Pages

### Overview

Summarizes listing, city, host, property type, and review counts. The page also explores listing growth over time and compares listing activity across room types.

### Market Share and Ratings

Compares listing distribution and host status by city, shows average prices by room type, and summarizes overall guest ratings.

![Market share and overall ratings](Images/Overall_Rating.PNG)

### Detailed Ratings

Compares guest scores for accuracy, cleanliness, communication, location, and value across cities.

![Detailed ratings by city](Images/Detailed_Rating.PNG)

### Reviews, Seasonality, and Trust

Explores review frequency and monthly review patterns, alongside host identity verification and profile photo indicators.

![Reviews, seasonality, and trust](Images/Reviews.PNG)

## Selected Insights

- Paris, New York, and Sydney together account for about 48% of listings.
- Hotel rooms have the highest average price among the room types shown; private rooms have the lowest.
- Mexico City and Rio de Janeiro have the highest overall ratings in the dashboard comparison, while Hong Kong and Istanbul are among the lowest.
- Most reviewers left only one review; the dashboard shows 98.8% left three reviews or fewer.
- The dashboard’s trust view shows 66.9% of hosts as both identity verified and having a profile picture.

These figures are based on the dashboard’s current filters and calculations.

## Tools and Skills

- Microsoft Power BI
- Power Query
- DAX
- Data modeling
- Data visualization and dashboard design

## Dataset

**Source:** [Maven Analytics Data Playground — Airbnb Listings & Reviews](https://mavenanalytics.io/data-playground/airbnb-listings-reviews)

The repository’s `Airbnb Data/` folder contains the listing and review CSVs, plus their data dictionaries. The large CSV files and Power BI report are tracked with Git LFS.

## Open the Report

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/).
2. Clone the repository with Git LFS installed.
3. Open `Airbnb Dashboard.pbix` in Power BI Desktop.

## Repository Structure

```text
AirBNB/
├── Airbnb Data/
│   ├── Listings.csv
│   ├── Listings_data_dictionary.csv
│   ├── Reviews.csv
│   └── Reviews_data_dictionary.csv
├── Airbnb Logos/
├── Images/
├── Airbnb Dashboard.pbix
├── .gitattributes
└── README.md
```

## Acknowledgements

Thanks to Maven Analytics for providing the Airbnb Listings & Reviews dataset.\


Add this project on the top
