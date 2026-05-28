# Zomato Restaurant EDA — Python Analysis
#### Developed by: Eklavya Kumar
##### Tools: Python, Pandas, Matplotlib, Seaborn, 
Google Colab

---

## Why I Built This Project

As someone learning Data Analysis, I wanted to work
on a real-world Indian dataset that reflects actual
business problems. Zomato is something every Indian
uses daily — so I chose this dataset to uncover
patterns in restaurant ratings, cuisines, pricing
and city-wise dining behavior across 13 major
Indian cities.

---

## Dataset I Used

I worked with a Zomato restaurant dataset containing
**123,000+ rows and 12 columns** covering restaurants
across 13 metropolitan cities in India including
Bengaluru, Mumbai, Delhi, Hyderabad, Pune, Chennai,
Kolkata, Jaipur, Lucknow, Ahmedabad, Kochi, Goa
and Raipur.

**Source:** Kaggle — Zomato Restaurants Dataset
for Metropolitan Areas

---

## Columns I Analyzed

| Column | What it represents |
|--------|-------------------|
| Restaurant Name | Name of the restaurant |
| Dining Rating | Customer rating for dine-in |
| Delivery Rating | Customer rating for delivery |
| Dining Votes | Number of dine-in reviews |
| Delivery Votes | Number of delivery reviews |
| Cuisine | Type of food served |
| Place Name | Area/locality name |
| City Name | City where restaurant is located |
| Item Name | Specific dish name |
| Best Seller | Whether item is a bestseller |
| Votes | Votes received for that item |
| Prices | Price of each item |

---

## My EDA Approach

**Step 1 — Data Cleaning**
- Handled missing values across all columns
- Fixed incorrect data types
- Removed duplicate records

**Step 2 — Numerical Analysis**
- Analyzed distribution of ratings and prices
- Compared dining vs delivery ratings
- Explored price ranges across cities

**Step 3 — Categorical Analysis**
- Most popular cuisines across cities
- Best selling items by restaurant
- City-wise restaurant distribution

**Step 4 — Relationship Analysis**
- Does higher price mean better rating?
- Which cities have best delivery ratings?
- Which cuisines dominate which cities?

---

## Key Findings

1. **Bengaluru and Mumbai** have the highest
   restaurant concentration in the dataset
2. **North Indian and Chinese** cuisines are most
   common across all 13 cities
3. **Delivery ratings are consistently lower** than
   dining ratings — suggesting delivery experience
   needs improvement across platforms
4. **Higher price does not guarantee better rating**
   — weak correlation found between price and
   dining rating
5. **Best seller items** have significantly higher
   vote counts confirming popularity drives
   visibility on Zomato

---

## What I Learned

Working on this project helped me understand:
- How to clean and handle large real-world datasets
- How to find meaningful patterns using GroupBy
  and aggregation
- How to build clear visualizations that tell
  a business story
- How restaurant pricing and ratings behave
  differently across Indian cities

---

## Files in This Repository

| File | Description |
|------|-------------|
| Eklavya_Kumar_Zomato_EDA.ipynb | Main notebook |
| zomato_dataset.csv | Raw dataset |
| README.md | Project documentation |

---

## Author
🔹 **Eklavya Kumar**
🔗 LinkedIn: (https://www.linkedin.com/in/eklavya-kumar-110470411/)
📧 eklavyakumar8155@gmail.com