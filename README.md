# ✈️ Airline Ticket Price Analysis (Exploratory Data Analysis)

## 📌 Project Overview

This project focuses on analyzing airline ticket prices for the **Hyderabad → Delhi** route using Exploratory Data Analysis (EDA). The objective is to understand price variations and identify key factors such as airline, fare type, baggage allowance, meal availability, flight duration, and departure time that influence ticket pricing.

---

## 🎯 Problem Statement

* Flight prices vary significantly across airlines and fare types.
* Comparing ticket prices is difficult due to differences in services like meals, baggage, and flexibility.
* Travelers lack clear insights into which flight offers the best value for money.

This project uses real flight data to explain pricing behavior and simplify decision-making for passengers.

---

## 📊 Data Collection

* **Source:** Yatra.com (public flight search)
* **Method:** Web scraping using **Selenium (Chrome WebDriver)**
* **Route:** Hyderabad → Delhi
* **Records:** 400+ flights
* **Columns:** 18 features including airline, fare price, duration, baggage, meals, and policies

---

## 🧹 Data Cleaning & Preparation

The following steps were performed to prepare the data for analysis:

* Removed missing and "Not Available" values
* Standardized airline and fare type names
* Converted fare price and duration into numeric format
* Extracted baggage weight and converted it to kilograms
* Simplified meal availability (Chargeable / Complimentary)
* Created additional features for better analysis

---

## 📈 Exploratory Data Analysis

The analysis includes:

* Airline-wise fare comparison
* Fare type vs ticket price analysis
* Meal and baggage impact on pricing
* Fare price distribution and outlier detection
* Departure time vs ticket price trends
* Best value airline identification

---

## 🔍 Key Insights

* **Fare type** is the strongest driver of ticket price
* **Saver and Value fares** offer the lowest prices
* **Premium airlines** generally charge higher fares
* Extra **meals and baggage** increase ticket cost
* **Mid-day flights** are usually cheaper than early morning or late-night flights

---

## 🛠 Tools & Technologies

* Python
* Pandas, NumPy
* Matplotlib, Seaborn
* Selenium
* Jupyter Notebook

---

## 📂 Repository Structure

```
├── EDA_AIRLINES_CODE.ipynb   # Complete EDA and visualizations
├── AIRLINE_ANALYSIS_PROJECT.pdf  # Project presentation
└── README.md                # Project documentation
```

---

## ✅ Conclusion

This project provides a clear, data-driven understanding of airline ticket pricing. The insights help travelers make smarter, cost-effective decisions while booking flights.


⭐ *If you found this project helpful, feel free to star the repository!*
