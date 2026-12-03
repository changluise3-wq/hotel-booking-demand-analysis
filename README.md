# Hotel Booking Demand Analysis

This project analyses hotel booking demand data using Python, Pandas, Matplotlib, and Seaborn. The objective is to identify cancellation risks, booking demand patterns, pricing performance, and customer behaviour to support evidence-based decision-making in the hotel industry. The project includes data preprocessing, exploratory data analysis (EDA), and data visualisation to transform raw booking records into actionable business insights.

---

## Business Problem

Hotels face challenges related to booking cancellations, fluctuating demand, pricing optimisation, and revenue management.

This project investigates:

- Which customer segments are most likely to cancel bookings
- How booking lead time influences cancellation behaviour
- Which booking channels generate the highest demand
- How hotel types differ in pricing performance
- Whether customer behaviour can be explained through relationships between numerical variables

The goal is to help hotel managers better understand booking behaviour, reduce cancellation risk, and improve operational and revenue management decisions.

---

## Dataset

**Hotel Booking Demand Dataset**

The dataset contains booking information for City Hotels and Resort Hotels, including:

- Hotel type
- Lead time
- Arrival date
- Customer type
- Market segment
- Booking status
- Average Daily Rate (ADR)
- Special requests
- Previous booking history

Source:

- Kaggle: Hotel Booking Demand Dataset

---

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## Data Preprocessing

Several preprocessing techniques were applied to improve data quality and analytical reliability:

### Missing Value Treatment

- Replaced missing values in `children` with 0
- Replaced missing values in `country` with "Unknown"
- Replaced missing values in `agent` with 0
- Removed the `company` variable due to excessive missing data

### Data Type Correction

- Converted the `children` variable from float to integer format

### Outlier Detection

- Applied the Interquartile Range (IQR) method to detect ADR outliers
- Removed 3,793 extreme ADR observations
- Reduced the impact of extreme pricing values while preserving the majority of bookings

---

## Key Visualisations

### Cancellation Rate by Customer Type

![](assets/Q1_Cancellation_Rate_by_Customer_Type.png)

### Monthly Demand by Hotel Type

![](assets/Q5_Monthly_Demand_by_Hotel_Type.png)

### ADR Distribution by Hotel Type

![](assets/Q4_ADR_by_Hotel_Type.png)

### Correlation Heatmap

![](assets/Q8_Correlation_Heatmap.png)

---

## Analysis Areas

### 1. Cancellation Behaviour

- Analysed cancellation rates across customer segments
- Investigated the relationship between lead time and cancellations
- Examined the impact of special requests on booking completion

### 2. Booking Sources and Demand Patterns

- Evaluated booking distribution across market segments
- Identified dominant booking channels
- Investigated seasonal demand fluctuations

### 3. Pricing Performance

- Compared Average Daily Rate (ADR) between City Hotels and Resort Hotels
- Evaluated hotel pricing differences and revenue implications

### 4. Correlation Analysis

- Analysed relationships between numerical variables
- Investigated booking behaviour through heatmaps and pair plots
- Evaluated predictors of cancellation behaviour

---

## Key Findings

- Transient customers recorded the highest cancellation rate (40.7%), while Group customers had the lowest cancellation rate (9.7%).
- Longer lead times were associated with higher cancellation risk.
- Online Travel Agencies (OTAs) accounted for approximately 46.5% of all bookings.
- City Hotels achieved higher ADR values than Resort Hotels.
- Booking demand peaked during August and showed clear seasonal patterns.
- Customers who submitted more special requests were less likely to cancel bookings.
- Correlation analysis revealed generally weak relationships among numerical variables, suggesting that booking behaviour is influenced by multiple interacting factors.

---

## Business Recommendations

Based on the analysis:

- Develop targeted retention strategies for high-risk customer groups.
- Send reminder and confirmation emails for bookings made far in advance.
- Strengthen direct booking channels to reduce dependence on OTAs.
- Apply dynamic pricing strategies during peak-demand periods.
- Consider multiple customer and behavioural factors when assessing cancellation risk.

---

## Repository Structure

```text
hotel-booking-demand-analysis
│
├── assets/
│   ├── Q1_Cancellation_Rate_by_Customer_Type.png
│   ├── Q2_Lead_Time_by_Cancellation_Status.png
│   ├── Q3_Booking_Distribution_by_Market_Segment.png
│   ├── Q4_ADR_by_Hotel_Type.png
│   ├── Q5_Monthly_Demand_by_Hotel_Type.png
│   ├── Q6_Special_Requests_by_Cancellation_Status.png
│   ├── Q7_Previous_Cancellations_and_Lead_Time.png
│   ├── Q8_Correlation_Heatmap.png
│   └── Q8_Pairplot.png
│
├── hotel_booking.csv
├── hotel_booking_analysis.ipynb
├── hotel_booking_report.pdf
└── README.md
```

---

## Author

**Luise Chang**

Master of Information Technology (Data Analytics)

University of Technology Sydney (UTS)

---

## Project Report

For detailed methodology, analysis, discussion, and conclusions, please refer to:

**hotel_booking_report.pdf**
