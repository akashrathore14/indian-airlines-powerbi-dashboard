# Indian Airlines Analysis Dashboard

An interactive **Power BI dashboard** that analyses about **40,000 flights** across **5 Indian airlines** (2023 to 2026). It covers operations, passengers, revenue, profit, customer ratings, monthly trends and route analysis.

![Indian Airlines Analysis Dashboard](images/dashboard_preview.jpg)

## Project Overview

The goal of this project is to turn airline data into clear business insights. The dashboard compares airlines on flights, passenger traffic, financial performance and customer satisfaction, tracks passenger movement through the year, and shows which airports handle the most departures and arrivals.

**Airlines covered:** Air India, IndiGo, SpiceJet, Akasa Air and Star Air

## Dataset

- **File:** `Indian_Airlines_Dataset.xlsx`
- **Sheets:** `Flight_Data` (40,000 rows x 38 columns, no missing values) and `Aircraft_Images` (airline aircraft picture links used in the report)
- **Period:** 1 January 2023 to 29 October 2026
- **Coverage:** 5 airlines, 20 airports and cities, 380 routes

| Column Group | Columns |
|---|---|
| Flight details | Flight_ID, Flight_Number, Date, Airline, Airline_Code, Aircraft_ID, Aircraft_Model, Aircraft_Type |
| Route and location | Origin / Destination Airport, Airport Name, City and Region, Route, Distance_km |
| Timing | Scheduled_Departure, Actual_Departure, Flight_Duration_Min, Departure and Arrival Delay, On_Time_Flag, Cancelled_Flag |
| Passengers | Seat_Capacity, Passengers, Load_Factor_Pct |
| Financial | Average_Ticket_Fare_INR, Revenue_INR, Operating_Cost_INR_Est, Estimated_Profit_INR |
| Efficiency and environment | Fuel_Used_Litres_Est, Fuel_Efficiency_L_per_100km_Est, CO2_Emissions_Tonnes_Est |
| Customer experience | Customer_Rating, Customer_Complaints, Baggage_Issues |

## Dashboard Pages

1. **Dashboard:** KPI cards, airline comparison charts and the monthly passenger trend
2. **Route & City Analysis:** tables of origin and destination airports and cities with flight counts

### Key Performance Indicators (KPIs)

| KPI | Value | Meaning |
|---|---|---|
| Total Flights | 40K | Total flights operated by all airlines |
| Seat Capacity | 7M | Total passenger seats available |
| Total Passengers | 6M | Total passengers travelled |
| Fuel Efficiency | 2.66 | Fuel efficiency of airline operations |
| Avg Flight Duration | 182.24 min | Average time taken to complete a flight |
| CO2 Per Passenger | 68.43 kg | Average carbon emissions per passenger |

### Visualizations

| Visual | Purpose |
|---|---|
| Donut chart | Flight distribution by airline |
| Bar chart | Average customer rating by airline |
| Clustered column chart | Revenue, operating cost and estimated profit by airline |
| Line chart | Monthly passenger trend |
| Tables | Origin and destination airports and cities with flight counts |

### Interactive Slicers

- **Month:** January to December
- **Year:** 2023, 2024, 2025 and 2026
- **Airline:** compare individual airlines

## Business Questions Answered

1. Which airline dominates overall passenger traffic?
2. How many flights does each airline operate?
3. How do customer ratings vary across airlines?
4. What are the revenue and profit contributions of each airline?
5. How do operating costs compare across airlines?
6. During which months does passenger traffic peak?
7. How efficiently is seat capacity being used?
8. What is the fuel efficiency across airlines?
9. Which airports record the highest departure traffic?
10. Which airports receive the highest arrival traffic?

## Key Findings

| Area | Finding |
|---|---|
| Flights | IndiGo operates the most flights (40.19%), followed by Air India (23.03%), SpiceJet (17.81%), Akasa Air (12.04%) and Star Air (6.94%). |
| Revenue and profit | Air India leads with 15.17 bn INR revenue and 11.70 bn INR estimated profit, about 45% of total revenue. IndiGo earns 10.34 bn INR revenue and 4.46 bn INR profit. Star Air is the only airline with a loss (-0.58 bn INR). |
| Cost | Operating cost is about 23% of revenue for Air India, 57% for IndiGo, 69% for SpiceJet and 55% for Akasa Air. Star Air's cost is about twice its revenue. |
| Customer rating | Air India 4.15, IndiGo 4.07, Akasa Air 3.96, Star Air 3.84, SpiceJet 3.62. |
| Capacity | About 5.6M passengers on 6.9M seats, so about 82% of seats were filled. |
| Seasonality | Passenger traffic peaks in April and May and is lowest in September. |
| Airports | Traffic is spread evenly across 20 airports (about 1,850 to 2,100 departures each). Bagdogra has the most departures (2,115) and Thiruvananthapuram the most arrivals (2,060). |

## Recommendations

- Protect Air India's high rating and profit, and study what drives its revenue per flight.
- Review IndiGo's operating cost per flight, since the largest flight volume brings only moderate profit.
- Improve SpiceJet's service quality (lowest rating) and control its costs.
- Review Star Air's routes and cost base, as it is the only loss-making airline.
- Add capacity in April and May, and use promotions to lift traffic in September.

## Notes

- Revenue, operating cost and profit are **estimates** (in Indian rupees), as the field names indicate.
- The dataset ends on 29 October 2026, so November and December have only three years of data (2023 to 2025). Dashboard monthly totals for those two months are therefore lower than September and October, which have four years of data.

## Tools Used

- Power BI Desktop (dashboard, KPI measures, slicers, charts)
- Microsoft Excel (dataset)

## Project Structure

```
├── Indian_Airlines_Dashboard.pbix                              # Power BI dashboard
├── Indian_Airlines_Dataset.xlsx                                # Dataset (Flight_Data, Aircraft_Images)
├── Indian_Airlines_Dashboard_-_Overall_Conclusion.pdf          # Report with overall conclusion
├── Indian_Airlines_Dashboard_Presentation.pptx                 # Project presentation
├── Images/                                                     # KPI icons and logo used in the dashboard
├── images/
│   └── dashboard_preview.jpg                                   # Dashboard screenshot used in this README
└── README.md
```

## How to Open the Dashboard

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows).
2. Download `Indian_Airlines_Dashboard.pbix` from this repository.
3. Open the file in Power BI Desktop. The data is already loaded in the report.
4. To change or refresh the data source, go to **Transform data > Data source settings** and point it to `Indian_Airlines_Dataset.xlsx`.

## Report

The full summary of findings, insights, recommendations and limitations is in [`Indian_Airlines_Dashboard_-_Overall_Conclusion.pdf`](Indian_Airlines_Dashboard_-_Overall_Conclusion.pdf).

## Author

**Akash Rathore**
[GitHub](https://github.com/akashrathore14) | [LinkedIn](https://www.linkedin.com/in/akash-rathore-945459148)
