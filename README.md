# Sunshine Tours Database and Operations Analysis

## Project Overview
This project involves designing and implementing a relational database from scratch for Sunshine Tours, a boutique tour company offering guided cultural experiences in Miami. The goal is to build a structured system that organizes supplier schedules, tracks guide assignments, prevents booking overcapacity, and provides actionable business insights to optimize day-to-day operations and protect company revenue.

## Data Set
The analysis and database architecture are built upon a relational schema comprising five core operational tables:

- **Booking**: The central table that records and holds transactional data only when a customer places an official reservation.
- **Customer**: The dataset containing all customer profiles, contact records, and primary location details.
- **Tour**: The master list of the 6 core tours currently available for booking, detailing names, categories, and baseline pricing.
- **Guide**: The staff registry documenting active guides, their individual hire dates, and their specialized guide types for walking or biking experiences.
- **Tour Date**: The schedule of available tours for specific calendar days, displaying exact time blocks and tracking the designated guides in charge of those specific tours.

The project uses SQL to build the database, enforce foreign key constraints, populate data, and perform operational audits. 

## Introduction
As tour operators scale, managing manual scheduling and fragmented supplier data can lead to overbookings, lost revenue, and communication gaps. This project designs a robust backend database structure tailored to the tour and activity sector. By establishing clear relationship rules and automated queries, the system ensures smooth logistical coordination between customers, schedules, and tour guides.

## Project Objectives
1. **Design a relational database schema** that enforces data integrity and reflects real-world tour operator business rules.
2. **Build complex SQL queries** to monitor operational efficiency, evaluate supplier utilization, and track financial performance.
3. **Isolate customer booking trends and cancellation patterns** to support strategic decision-making and protect the bottom line.

## Methodology 
1. **Requirements Gathering and Business Interview**:
    - Interviewed stakeholder leadership to understand core business challenges, manual scheduling pain points, and specific operational goals.
    - Extracted critical business rules, tracking priorities, and reporting needs to ensure the database would accurately mirror daily tour operations.
    - Defined key analytical requirements during stakeholder discussions, mapping out necessary queries to monitor cancellation rates and staff utilization.

2. **Database Design and Architecture**:
    - Map out entity relationships to ensure a booking cannot exist without a valid customer and scheduled tour date.
    - Establish strict capacity limits to guarantee that group sizes never exceed a maximum of 10 guests per tour.
    - Implement business logic constraints to ensure walking guides and biking guides are only assigned to tours matching their expertise.
  
3. **Operational and Revenue Analysis**:
    - Use SQL aggregation functions to isolate canceled bookings and calculate exact amounts of lost revenue.
    - Leverage multi-table inner joins to connect customer details, scheduling blocks, and tour descriptions to evaluate guide workloads.
    - Apply window functions to analyze customer booking behaviors by measuring the exact number of days in advance reservations are placed.
  
## Visual Representations

### Canceled Bookings and Lost Revenue 
This query filters the database to locate all canceled reservations, pulling relevant customer and pricing details to help track financial leakage.

<img alt="Screenshot 2026-06-21 at 10 51 39 PM" src="https://github.com/user-attachments/assets/8b9e19f7-2d46-43fa-b24a-25f824854308" width="600" alt="image" />

### Tour Scheduling and Demand Frequency
This query joins the tour details and scheduled dates tables to count how often each specific tour is run, identifying high-priority operational offerings.

<img alt="Screenshot 2026-06-21 at 11 36 57 PM" src="https://github.com/user-attachments/assets/46f84541-2f81-43c2-a954-ec2720e3b492" width="600" alt="image" />


### Large Group Booking and Capacity Analysis
This query identifies high-capacity reservations to assist leadership with future staffing needs, safety compliance, and group management rules.

<img alt="Screenshot 2026-06-21 at 11 19 29 PM" src="https://github.com/user-attachments/assets/41fc7e79-6ace-40eb-91ab-1a756efa8e5a" width="600" alt="image" />

### Top Revenue-Generating Experiences
This query combines booking and tour data, excludes canceled transactions, and sums total revenue to highlight which tour categories drive the most business growth.

<img alt="Screenshot 2026-06-21 at 11 20 32 PM" src="https://github.com/user-attachments/assets/d8238d74-6111-42fc-b55e-bd7ea60b581a" width="600" alt="image" />

### Schedule Balance and Tour Distribution
This query calculates the total number of individual tours led by each guide to help management audit schedule equality and balance staff workloads.

<img alt="Screenshot 2026-06-21 at 11 22 02 PM" src="https://github.com/user-attachments/assets/4baa1c6e-75a0-4c91-ad66-62fc0ab4f4c9" width="600" alt="image" />

### Guide Workload and Utilization Audits
This query aggregates total operational hours led by each guide, allowing management to balance schedules and prevent staff burnout.

<img alt="Screenshot 2026-06-21 at 11 23 19 PM" src="https://github.com/user-attachments/assets/66159361-0af0-4847-a883-3ef505244a58" width="600" alt="image" />

### Customer Loyalty and Repeat Booking Behavior
This query utilizes a HAVING clause to isolate profiles of customers who have booked multiple experiences, supporting retention marketing strategies.

<img alt="Screenshot 2026-06-21 at 11 24 43 PM" src="https://github.com/user-attachments/assets/85ccab18-7af1-476c-8d4d-f50ea5be80ca" width="600" alt="image" />

### Group Size Analysis by Tour Category
This query aggregates booking metrics across walking and biking categories to identify differences in average passenger group sizes.

<img alt="Screenshot 2026-06-21 at 11 25 51 PM" src="https://github.com/user-attachments/assets/4e2056a3-c95a-4a15-a607-1fe25fe5a17b" width="600" alt="image" />

### Guide Tenure and Experience Tracking
This query measures staff longevity by calculating the exact number of years elapsed since each guide's official date of hire.

<img alt="Screenshot 2026-06-21 at 11 26 55 PM" src="https://github.com/user-attachments/assets/1b09f2de-e353-4b1d-9171-276768b506dd" width="600" alt="image" />

### Advance Booking Window Analysis
This query applies date differentiation functions to measure the time gap between a user booking a tour and the actual date of the experience.

<img alt="Screenshot 2026-06-21 at 11 29 20 PM" src="https://github.com/user-attachments/assets/6e6044f2-68b6-4d7d-9b63-65c6df76acf6" width="600" alt="image" />

### Outlier Group Size Window Analysis
This analytical query leverages partition windows to evaluate individual group sizes relative to the statistical average for that specific tour type.

<img alt="Screenshot 2026-06-21 at 11 30 25 PM" src="https://github.com/user-attachments/assets/b64f6c45-ef98-4221-ad77-facb2c0e6448" width="600" alt="image" />


## Key Findings
1. **Scheduling Demand**: Specific cultural tours see much higher scheduling frequencies, signaling where to allocate inventory resources.
2. **Staff Utilization**: Hours spent leading tours vary among guides, highlighting an opportunity to better balance seasonal schedules.
3. **Group Dynamics**: Biking and walking tours exhibit different average group sizes, which helps in optimizing guide assignments and capacity planning.

## Conclusion
The relational structure successfully organizes messy scheduling data into clean, manageable records. By establishing automated data validation, the database effectively eliminates scheduling conflicts and capacity errors. The analytical insights prove that monitoring operational metrics like cancellation rates and guide hours directly impacts profitability and service quality.

## Recommendations for Improvement
- **Automate Status Tracking**: Expand the database architecture to support real-time inventory updates and automated schedule alerts for guides.
- **Integrate Pricing Tiers**: Implement seasonal pricing metrics into the schema to allow flexible tour rates during peak tourist months.
- **Refine Customer Profiles**: Add demographic and review-tracking fields to connect booking behaviors directly with customer satisfaction scores.

## Future Directions
- **Dynamic Capacity Modeling**: Explore automated triggers that suggest adding new tour times when current slots reach maximum capacity.
- **Workflow Automation**: Utilize Python alongside SQL to build automated scripts that email daily schedule sheets directly to assigned tour guides.
- **Interactive Operations Dashboards**: Connect the MySQL database to Tableau or Power BI to build visual tracking tools for leadership teams.
