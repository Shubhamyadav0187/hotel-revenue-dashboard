# Hotel Revenue Management Dashboard — Power BI

## Project Overview
Power BI dashboard analyzing 3 months of hotel booking 
data (May–July 2022) for Atliq Grands hotel chain.

## Dashboard Preview

### Page 1: Executive Summary
![Page 1](Screenshots/page1_executive_summary.png)

### Page 2: Property Performance
![Page 2](Screenshots/page2_property_performance.png)

### Page 3: Room & Demand Analysis
![Page 3](Screenshots/page3_room_demand_analysis.png)

### Page 4: Booking Funnel & Platform
![Page 4](Screenshots/page4_booking_funnel.png)

## Key Insights
- Total Revenue: 2Bn | Total Bookings: 135K
- RevPAR: 7.35K
- Cancellation Rate: 24.83% causing 199M revenue loss
- Mumbai top city, Elite rooms highest revenue
- Weekend occupancy 5-9% higher than weekday

## Tools Used
- Power BI Desktop
- DAX (15+ measures)
- Power Query

## Data Model
Star schema with 5 tables:
dim_date, dim_hotels, dim_rooms,
fact_bookings, fact_aggregated_bookings