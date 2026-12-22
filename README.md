# Hotel Booking Cancellation Analysis

An analysis of 119,208 hotel bookings to find out what is linked to cancellations and how management could reduce lost revenue. The data covers a city hotel and a resort hotel in Portugal from 2015 to 2017.

**[View the full analysis notebook](hotel-cancellations-analysis.ipynb)**

## Key Findings

- **Lead time:** Bookings made more than 120 days ahead were canceled 52.2% of the time, compared with 37.1% overall.
- **Hotel type:** The city hotel had a significantly higher cancellation rate than the resort hotel (41.8% vs. 27.8%, p < 0.001).
- **Guest loyalty:** First-time guests canceled about 2.5 times as often as returning guests (37.8% vs. 14.7%).

## Recommendations

1. Require deposits on bookings made more than 120 days ahead.
2. Apply stricter cancellation policies at the city hotel.
3. Overbook cautiously by hotel and season, with a backup plan for displaced guests.
4. Build a loyalty program to turn first-time guests into returning ones.

## Tools and Methods

- **Tools:** Python, pandas, seaborn, Matplotlib, statsmodels, Jupyter Notebook
- **Methods:** Data cleaning, descriptive statistics, conditional probability, two-proportion z-test, linear regression, data visualization

## Data Source

[Hotel booking dataset on Kaggle](https://www.kaggle.com/datasets/mojtaba142/hotel-booking), based on Antonio, Almeida & Nunes (2019), *Hotel booking demand datasets.*

The raw data has 119,390 bookings and 36 columns, including hotel type, lead time, arrival date, nightly rate, guest history, and cancellation status. After cleaning, 119,208 bookings were analyzed.

## How to Run

1. Download the dataset from the Kaggle link above.
2. Install the libraries: `pip install pandas seaborn matplotlib statsmodels notebook`
3. Update the file path in the first code cell to point to your copy of `hotel_booking.csv`.
4. Run the notebook from top to bottom.

## Limitations

The data predates COVID-19 and covers only two hotels. The results show associations, not proof of cause.
