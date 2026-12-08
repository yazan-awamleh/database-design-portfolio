# Car Rental Database

## Overview

A relational database for managing vehicle rentals, customer information, rental bookings, vehicle returns, maintenance records, and financial transactions.

## Database Design

The schema consists of 8 tables and 7 relationships.

## Key Design Decisions

- Separated vehicle categories and fuel types into dedicated lookup tables.
- Maintained vehicle maintenance history independently from rental operations.
- Separated rental bookings from vehicle returns to distinguish planned rental details from actual rental outcomes.
- Preserved the rental price at the time of booking to maintain historical pricing information.
- Used a nullable return reference to support ongoing rentals.
- Tracked initial payments, remaining amounts, additional charges, and refunds.
- Applied unique constraints to vehicle plate numbers and customer driving license numbers.
- Used check constraints to validate rental dates, mileage, and financial values.

## Technologies

DBML, dbdiagram.io, SQL Server data types.

## Project Files

- [Database Schema](./schema.dbml)
- [ERD Diagram (PDF)](./erd.pdf)
