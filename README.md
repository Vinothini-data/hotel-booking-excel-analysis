# Hotel Booking Analytics

## Project Overview

This project is about analyzing hotel booking data to understand booking patterns, cancellations, guest behavior, room demand, and stay duration.

The analysis was done using Microsoft Excel, Power Query, Power Pivot, DAX, PivotTables, PivotCharts, and an Excel dashboard.

The main purpose of this project is to take raw hotel booking data, clean it, analyze it, and turn the results into simple business insights.

---

## Dataset

**Dataset:** Hotel Booking Demand

**Domain:** Hospitality / Hotel Operations

**Total Records:** 119,390

**Total Columns:** 36

The dataset contains booking information for City Hotel and Resort Hotel.

It includes information about:

- Hotel type
- Booking dates
- Guest details
- Stay duration
- Room types
- Market segments
- Distribution channels
- Customer types
- Cancellation status
- Deposit types
- ADR
- Previous booking history
- Special requests

---

## Tools Used

- Microsoft Excel
- Power Query
- Power Pivot
- DAX
- PivotTables
- PivotCharts
- Excel Dashboard

---

## Data Cleaning

The dataset was checked and cleaned before starting the analysis.

The main cleaning steps included:

- Checked for duplicate records
- Removed personal information columns such as Name, Email, Phone Number, and Credit Card
- Checked missing values
- Replaced missing children values with 0
- Replaced missing country values with "Unknown"
- Reviewed missing Agent and Company values
- Replaced undefined category values where required
- Checked zero guest records
- Checked ADR values including zero and negative values
- Checked numerical columns for unusual values
- Applied Trim and Clean to text columns
- Checked and corrected data types
- Reviewed categorical values for consistency

After the cleaning process, the cleaned dataset was used for further analysis.

---

## Data Analysis

The analysis focused on the following areas:

### Booking Analysis

- Total bookings
- Monthly booking trends
- Booking volume by market segment
- Booking volume by distribution channel
- Year-over-year booking growth
- Month-over-month booking growth

### Cancellation Analysis

- Overall cancellation rate
- Cancellation rate by hotel type
- Cancellation rate by customer type
- Cancellation rate by distribution channel
- Cancellation rate by market segment
- Cancellation analysis by deposit type

### Guest Analysis

- Total guests
- Adults, children, and babies
- Guest volume by country
- Guest volume by hotel type
- Guest volume by customer type
- Guest volume by room type

### Stay and ADR Analysis

- ADR
- Monthly ADR trend
- Weekend night stay percentage
- Weekday night stay percentage
- Average stay nights by hotel type
- Average stay nights by customer type

### Booking History

- Previous cancellations
- Previous non-cancelled bookings
- Customer type-wise booking history

---

## Key KPIs

The dashboard includes the following KPIs:

- Total Bookings
- Total Guests
- Total Adults
- Total Children
- Total Babies
- Total Special Requests
- ADR
- Cancellation Rate %
- Previous Cancellation Rate %
- Previous Non-Cancelled Booking Rate %
- Weekend Night Stay %
- Weekday Night Stay %
- YoY Booking Growth %
- MoM Booking Growth %
- Average Stay Nights

---

## Dashboard

The final dashboard contains six main charts:

1. **Monthly Booking & Cancellation Trends**
2. **Monthly ADR Trend**
3. **Booking Volume by Market Segment**
4. **Cancellation Rate by Hotel Type**
5. **Guest Volume by Reserved Room Type**
6. **Average Stay Nights by Hotel Type**

The dashboard also includes KPI cards and slicers to make the analysis easier to explore.

### Dashboard Filters

- Year
- Month
- Hotel
- Customer Type

---

## Key Findings

Some of the main findings from the analysis are:

- August had the highest booking volume.
- August also had the highest cancellation volume.
- City Hotel had a higher cancellation rate than Resort Hotel.
- Transient customers had the highest cancellation rate.
- Online TA had the highest booking volume among the market segments.
- Room A had the highest guest volume.
- Resort Hotel had a higher average stay duration than City Hotel.
- ADR increased from January to August and then decreased toward December.
- Weekday nights made up most of the total stay nights.

---

## Business Recommendations

Based on the analysis, the hotel can:

- Review the reasons for higher cancellations at City Hotel.
- Monitor cancellation behavior among Transient customers.
- Review group booking and cancellation conditions.
- Closely monitor major booking channels such as TA/TO.
- Monitor demand for high-volume room types.
- Review pricing patterns during high and low ADR periods.
- Consider suitable strategies for periods with lower booking activity.
- Use previous booking behavior when reviewing customer segments.

---

## Conclusion

This project helped me understand the complete data analysis process, starting from raw data cleaning and data validation to DAX calculations, business analysis, and dashboard creation.

The final dashboard provides a simple view of hotel booking trends, cancellations, market segments, room demand, ADR, and stay duration.