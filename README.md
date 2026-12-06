# Zomato Restaurant Analysis

Exploratory data analysis of 9,551 Zomato restaurants across 15 countries, focused on India (8,652 restaurants).

## Objective
Understand which cuisines, cities, price ranges and services are linked to restaurant ratings.

## Tools Used
Python, Pandas, NumPy, Matplotlib, Seaborn, Google Colab

## Dataset
Kaggle: "Zomato Restaurants Data" by shrutimehta (`zomato.csv` + `Country-Code.xlsx`), merged on Country Code.

## Data Cleaning
- Merged restaurant data with country names (no unmatched rows)
- Fixed the country spelling "Phillipines" to "Philippines"
- Filled 9 missing cuisine values with "Unknown"
- Checked for duplicates (none found)
- Excluded 2,148 restaurants with a rating of 0 (not yet rated) from rating analysis, leaving 6,513 rated Indian restaurants

## Key Insights
1. India has 8,652 of 9,551 restaurants (90.6%), and 91.6% of Indian listings are in Delhi NCR cities (New Delhi, Gurgaon, Noida, Faridabad).
2. North Indian (3,946), Chinese (2,690) and Fast Food (1,963) are the most common cuisines.
3. The average rating is 3.35. 56.5% of rated restaurants are "Average"; only 1.8% are "Excellent".
4. Ratings rise with price range: 3.20 (range 1), 3.31 (range 2), 3.68 (range 3), 3.73 (range 4).
5. Delhi NCR averages 3.28 vs 3.94 for other cities (each of which has only about 20 restaurants).
6. Restaurants with table booking average 3.55 vs 3.31 without.
7. Online delivery has almost no effect on rating (3.37 vs 3.34).
8. Votes and ratings have a moderate correlation of 0.40.
9. The most-voted restaurant is Toit, Bangalore (10,934 votes, 4.8 rating); Bangalore has 5 of the top 10 most-voted restaurants.
10. Median cost for two is ₹450, while the mean is ₹623, so a few expensive restaurants pull the average up.

## Charts
## Charts

### Top 10 Indian Cities by Number of Restaurants
![Top Cities](https://raw.githubusercontent.com/Prasad8020/zomato-restaurant-analysis/main/images/01_top_cities.png)

### Top 10 Cuisines in India
![Top Cuisines](https://raw.githubusercontent.com/Prasad8020/zomato-restaurant-analysis/main/images/02_top_cuisines.png)

### Rating Distribution
![Rating Distribution](https://raw.githubusercontent.com/Prasad8020/zomato-restaurant-analysis/main/images/03_rating_distribution.png)

### Average Rating by Price Range
![Price vs Rating](https://raw.githubusercontent.com/Prasad8020/zomato-restaurant-analysis/main/images/04_price_vs_rating.png)

### Online Delivery and Table Booking vs Rating
![Delivery and Booking](https://raw.githubusercontent.com/Prasad8020/zomato-restaurant-analysis/main/images/05_delivery_booking.png)

### Delhi NCR vs Other Cities
![Region Rating](https://raw.githubusercontent.com/Prasad8020/zomato-restaurant-analysis/main/images/06_region_rating.png)


## Limitations
- The data is a snapshot and shows association, not cause.
- About 92% of Indian restaurants are in Delhi NCR, so results mainly describe Delhi NCR, not all of India.
- Cities outside Delhi NCR have only about 20 restaurants each, so city comparisons are not reliable.
- Cost analysis uses India only because other countries use different currencies.
- Ratings of 0 mean "not rated" and were excluded.
- The "Currency" column in the source data has errors, so it was not used.

## How to Run
Open the notebook in Google Colab, upload `zomato.csv` and `Country-Code.xlsx`, and run all cells.
