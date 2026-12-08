# Online Store Database

## Overview

A relational database for an e-commerce system covering product management, inventory, customer accounts, orders, payments, shipping, and product reviews.

## Database Design

The schema consists of 9 tables and 9 relationships.

## Key Design Decisions

- Separated product categories and images from the main product catalog.
- Resolved the many-to-many relationship between orders and products using the `OrderItems` junction table with a composite primary key.
- Stored product prices within order items to preserve historical purchase prices.
- Used dedicated tables for payments and shipping information.
- Defined enums for order status, shipping status, and payment methods.
- Used a password hash field instead of storing plaintext passwords.
- Applied unique and check constraints to validate customer accounts, inventory quantities, prices, and product ratings.

## Technologies

DBML, dbdiagram.io, SQL Server data types.

## Project Files

- [Database Schema](./schema.dbml)
- [ERD Diagram (PDF)](./erd.pdf)
