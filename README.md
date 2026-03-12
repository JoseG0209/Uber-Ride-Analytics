# Uber Power BI Dashboard

## Overview
This project is an interactive Power BI dashboard built to analyze Uber ride data from multiple business perspectives, including bookings, revenue, customers, vehicles, locations, and ride behavior.

The report was developed as a guided learning project to strengthen practical skills in Power BI, data modeling, DAX, and dashboard design.

## Project Objectives

### General Objective
Develop an interactive multi-page Power BI dashboard to analyze Uber operational data and generate insights related to bookings, revenue, customer behavior, vehicle performance, and location activity.

### Specific Objectives
- Build a structured data model using multiple related tables.
- Create DAX measures to calculate key business KPIs.
- Analyze completed and lost bookings across different time periods.
- Evaluate revenue by vehicle type, customer, and payment method.
- Identify top pickup and drop locations based on booking count.
- Explore rider behavior, including cancellation reasons and rider categories.
- Analyze total distance, busy time slots, and high-demand areas.
- Design a clean and interactive report with filters and navigation elements.

## Dataset
The project uses an Excel dataset containing Uber ride-related information.  
The model also includes supporting tables for calendar/date analysis and vehicle image mapping.

## Data Model
The report is built using 3 tables:
- **Uber**: main transactional table
- **Calendar**: date table for monthly and quarterly analysis
- **Vehicle Image table**: used to map vehicle types with icons/images

## Dashboard Pages

### 1. Overview Page
Main KPIs and general operational summary:
- Completed Bookings
- Lost Bookings
- Revenue
- Total Distance
- Average Distance
- Vehicle filter
- Monthly analysis
- Quarter analysis
- Revenue by Vehicle Type
- Top pickup and drop locations
- Average rider ratings
- Average driver ratings

### 2. Vehicle Page
Detailed vehicle-level analysis:
- Booking count by vehicle
- Revenue by vehicle
- Contribution by vehicle

### 3. Revenue Page
Revenue analysis from different perspectives:
- Revenue by customer
- Revenue by vehicle
- Revenue by payment method
- Monthly and quarterly revenue trends

### 4. Rider Page
Customer behavior and ride cancellation insights:
- Cancelled rides by reason
- Payment method analysis
- Monthly and quarterly rider analysis
- Detailed rider table
- First rider
- Return rider
- Regular rider

### 5. Location Page
Geographic and time-based ride analysis:
- Monthly total distance
- Total distance by vehicle
- Busy time slots
- Busy areas

### 6. Filter / Interaction Features
- Hide and show filter panel
- Multiple report filters for better interactivity

## Tools Used
- Power BI
- Excel
- DAX
- Data Modeling
- GitHub

## Key Skills Practiced
- KPI design
- Interactive dashboard development
- Multi-page report design
- DAX measures
- Calculated columns
- Data modeling
- Time-based analysis
- Business requirement translation into visuals

## Files Included
- `UberPowerBI` → Power BI report
- `Dataset` → Source dataset
- `Docs` → Business requirements reference
- `Dashboard` → Dashboard images

## Author
Jose Antonio Guillen Masis