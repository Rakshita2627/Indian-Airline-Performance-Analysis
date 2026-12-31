Indian Airline Analytics | Tableau Dashboard
Project Overview
Indian Airline Analytics is a Tableau-based data analytics project that explores domestic Indian airline flight performance using a simulated educational dataset for 2025.
The project focuses on understanding flight volumes, punctuality, delays, cancellations, travel patterns and airline performance through interactive dashboards.
The objective is to transform flight-level data into meaningful visual insights that can support performance monitoring and operational analysis.

Note:This project uses synthetic/simulated educational data. The findings are not official airline statistics.

 Project Objectives
- Analyse airline flight performance and flight status.
- Compare departure and arrival delays across airlines.
- Identify monthly flight volume trends.
- Explore weather conditions and their relationship with flight delays.
- Analyse travel class and ticket fare patterns.
- Build interactive Tableau dashboards.

Dataset Overview
- Records: 2,500
- Columns: 12
- Period: 2025
- Scope: Domestic India
- Data type: Simulated educational dataset

 Important Dataset Fields
- Flight_Date
- Airline
- Departure_Delay_Min
- Arrival_Delay_Min
- Weather_Condition
- Flight_Status
- Ticket_Fare_INR
- Travel_Class

Tools & Technologies
- Tableau
- Microsoft Excel / CSV
- Data Visualization
- Data Analysis

Methodology
1. Connected the CSV dataset to Tableau.
2. Reviewed dataset fields and data types.
3. Created KPI calculations and aggregations.
4. Developed individual worksheets and visualizations.
5. Combined visualizations into interactive dashboards.
6. Added and tested dashboard filters.

Key Performance Indicators

| KPI | Value |
|---|---:|
| Total Flights | 2,500 |
| On-Time Flights | 1,216 |
| Delayed Flights | 1,243 |
| Cancelled Flights | 41 |
| On-Time Percentage | 48.64% |

Flight Status Distribution
- On Time: 48.64%
- Delayed: 49.72%
- Cancelled: 1.64%

Dashboard Overview
Dashboard 1 – Airline Performance Overview
Explores:
- Key flight performance indicators.
- Flight status distribution.
- Airline-wise flight volumes.
- Monthly flight trends.
- Travel class analysis.

Dashboard 2 – Flight Delays & Route Analysis
Explores:
- Airline-wise departure and arrival delays.
- Weather and time-based delay patterns.
- Ticket fare and delay relationship through scatter plot analysis.

Dashboard Preview
Airline Performance Overview
![Airline Dashboard 1](airline_dashboard1.png)

Flight Delays & Route Analysis
![Airline Dashboard 2](airline_dashboard2.png)

Key Findings & Business Recommendations
1. Flight Status Analysis
- 1,243 flights (49.72%) were delayed.
- 1,216 flights (48.64%) were on time.
Recommendation: Monitor on-time performance and cancellation rates regularly using consistent KPI definitions.

2. Airline Delay Performance
- SpiceJet recorded the highest average departure delay of 24.6 minutes and arrival delay of 21.2 minutes.
- Alliance Air recorded the second-highest average departure delay of 22.3 minutes and arrival delay of 18.4 minutes.
Recommendation: Prioritise delay-cause reviews for airlines with higher average delays and validate findings using operational data.

3. Weather and Time Analysis
- The Thunderstorm + Night combination recorded the highest average departure delay of 32.2 minutes.
Recommendation:Review contingency planning for thunderstorm and night-time operations. This pattern indicates an area for further investigation, not proof of causation.

4. Monthly Flight Trends
- March recorded the highest monthly flight volume with 272 records.
Recommendation: Use monthly flight volume trends to support staffing and capacity planning.

5. Future Analysis
- Additional verified real-world data and fields such as delay reasons, routes, airports and seasons could provide deeper insights.

Conclusion
This project demonstrates how Tableau can transform flight-level data into interactive visual dashboards.
The two dashboards provide complementary views of airline performance, flight status and delay patterns. Interactive filters allow users to explore the data by airline and weather condition.

Project Files
- [Tableau Dashboard](Indian_Airline_Analytics.twbx)
- [Dataset](Indian_Airline_Data.csv)
- [Dashboard 1](airline_dashboard1.png)
- [Dashboard 2](airline_dashboard2.png)
- [Project Presentation](Indian_Airline_Presentation.pptx)

Future Scope

- Add route-level drill-down analysis.
- Include actual flight delay reasons.
- Analyse airport-level performance.
- Incorporate verified real-world airline datasets.

---

**Project by:** Rakshita Tapase

**Project Type:** Data Analytics | Tableau
