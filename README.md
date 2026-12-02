**Project Overview**

Built an end-to-end relational database in MySQL to track smart meter readings, monitor energy consumption, manage monthly billing, and automatically flag usage anomalies across residential and commercial zones.

**SQL Techniques Used**

• Database Design (DDL): Created 5 normalized tables (Customers, Smart_Meters, Consumption, Billing, Alerts) using Primary/Foreign Keys and Check Constraints.
• Joins & Aggregations: Combined multi-table data using INNER/LEFT JOIN, GROUP BY, and HAVING to calculate zone-wise consumption and revenue.
• CTEs & Subqueries: Used WITH clauses and CASE WHEN to segment customers by usage tiers and detect abnormal billing spikes.
• Window Functions: Applied DENSE_RANK(), LAG(), and running totals to rank top-consuming zones and track month-over-month usage growth.
• Automation & Optimization: Built Views for management reporting, Triggers to auto-log high-usage/overdue alerts, and Indexes to speed up queries.  
