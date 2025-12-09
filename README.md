# Expendo Client Data Analysis

This README provides a clear, non‑technical explanation of how data was
loaded, cleaned, and analyzed from the Expendo database using Python.

## Overview

The goal of this analysis was to: - Connect Python to the Expendo SQL
Server database\
- Load and inspect tables such as **tb_Corporate** and **tb_Client**\
- Clean and prepare the data for analysis\
- Analyze client creation patterns\
- Summarize client payment schedules, plans, and status distributions\
- Help non‑technical team members understand client growth and behavior

------------------------------------------------------------------------

## 1. Connecting to the Database

We used a tool called **pyodbc**, which lets Python talk to SQL Server.

### What This Step Achieves

-   Opens a connection to the database\
-   Allows Python to load tables like Excel sheets

------------------------------------------------------------------------

## 2. Loading the Main Tables

Two key tables were used:

### **tb_Corporate**

Contains corporate information such as names, location, contact details,
and registration dates.

### **tb_Client**

Contains client records including: - Plan type\
- Payment schedule\
- Status (Active, Defaulted, Frozen, etc.)\
- Registration dates

------------------------------------------------------------------------

## 3. Preparing the Data

To make analysis easier: - The **CreatedOn** date was converted into
proper date format\
- New columns **Year** and **Month** were created\
- This allowed grouping clients by the month they registered

------------------------------------------------------------------------

## 4. Client Creation by Month (2025)

  Month   Clients Added
  ------- ---------------
  Jan     24
  Feb     17
  Mar     21
  Apr     16
  May     13
  Jun     10
  Jul     24
  Aug     20
  Sep     3
  Oct     3
  Nov     5
  Dec     1

### Insights

-   Strongest growth in **January and July**\
-   Slowest growth in **September -- December**\
-   Clear seasonal pattern

------------------------------------------------------------------------

## 5. Client Payment Schedule Distribution (2025)

  Payment Schedule   Count
  ------------------ -------
  WEEKLY             127
  weekly             11
  Weekly             1
  MONTHLY            13
  ANNUAL             2
  (Blank)            3

### Insights

-   Most clients use **weekly** payment\
-   Data entry inconsistencies exist (WEEKLY vs weekly vs Weekly)\
-   A few clients have missing payment schedule

------------------------------------------------------------------------

## 6. Plan Distribution (2025)

  PlanID   Clients
  -------- ---------
  1        88
  2        69

### Insights

-   **Plan 1** is slightly more popular

------------------------------------------------------------------------

## 7. Client Status Distribution (2025)

  Status      Count
  ----------- -------
  DEFAULTED   78
  ACTIVE      61
  FROZEN      11
  ARCHIVED    4
  PENDING     3

### Insights

-   Over **50% of clients defaulted**\
-   Active clients represent a healthy portion\
-   Frozen, archived, and pending clients are minimal

------------------------------------------------------------------------

## 8. Status vs Plan

  PlanID   ACTIVE   DEFAULTED   FROZEN   ARCHIVED   PENDING
  -------- -------- ----------- -------- ---------- ---------
  1        34       41          7        3          3
  2        27       37          4        1          0

### Insights

-   Both plans have a high default rate\
-   Plan 1 has slightly more active clients

------------------------------------------------------------------------

## 9. Status vs Payment Schedule

  PaymentSchedule   ACTIVE   DEFAULTED   FROZEN   ARCHIVED   PENDING
  ----------------- -------- ----------- -------- ---------- ---------
  WEEKLY            47       66          10       2          2
  weekly            4        6           1        0          0
  Weekly            0        1           0        0          0
  MONTHLY           9        3           0        1          0
  ANNUAL            1        0           0        0          1
  (Blank)           1        0           0        2          0

### Insights

-   Weekly schedules have the highest default rate\
-   Monthly and annual plans show better stability

------------------------------------------------------------------------

## Summary

This analysis provides clear insights into: - Monthly client growth\
- Most common payment schedules\
- Most popular plans\
- Status distribution\
- Risks such as high default rates

These findings help guide: - Marketing efforts\
- Client follow‑up strategy\
- Product planning\
- Data‑cleanup priorities

------------------------------------------------------------------------

For questions or improvements, feel free to update this README.
