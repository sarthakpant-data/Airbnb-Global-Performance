@'
# Global Airbnb Performance Dashboard

## Project Overview

The Global Airbnb Performance Dashboard is an interactive Power BI project built with Airbnb listings and review data across 10 major cities. It explores listing and host distribution, pricing, property and room types, ratings, and review activity.

## Project Objective

The dashboard helps explore questions such as:

- Which cities have the most listings?
- How do prices vary by city, property type, and room type?
- How do ratings compare across cities?
- What patterns appear in Airbnb reviews over time?
- How are listings and hosts distributed across the cities?

## Tools and Skills

- Microsoft Power BI
- Power Query
- DAX
- Data modeling
- Data visualization

## Dataset

**Source:** [Maven Analytics Data Playground](https://mavenanalytics.io/data-playground/airbnb-listings-reviews)

The dataset covers Airbnb listings and historical reviews across 10 major cities. The repository includes the CSV files and their data dictionaries in `Airbnb Data/`.

- `Listings.csv` — listing details
- `Reviews.csv` — historical review records
- `Listings_data_dictionary.csv` — listing field descriptions
- `Reviews_data_dictionary.csv` — review field descriptions

The listings and reviews CSVs are stored using Git LFS.

## Dashboard

Open `Airbnb Dashboard.pbix` in Microsoft Power BI Desktop.

The report explores:

- Listing, host, and price summaries
- Property and room type comparisons
- City-level performance
- Ratings and review trends

## Repository Structure

```text
AirBNB/
├── Airbnb Data/
│   ├── Listings.csv
│   ├── Listings_data_dictionary.csv
│   ├── Reviews.csv
│   └── Reviews_data_dictionary.csv
├── Airbnb Logos/
│   └── Dashboard visual assets
├── Airbnb Dashboard.pbix
├── .gitattributes
└── README.md
