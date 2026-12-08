# Karate Club Database

## Overview

A relational database for managing karate club members, instructors, subscription periods, belt ranks, belt tests, and payments.

## Database Design

The schema consists of 8 tables and 12 relationships.

## Key Design Decisions

- Used a shared `Persons` table to avoid duplicating personal information between members and instructors.
- Modeled instructor assignments using a many-to-many relationship and a junction table with a composite primary key.
- Separated subscription periods to maintain each member's subscription history.
- Used a dedicated `BeltRanks` table to manage belt ranks and associated test fees.
- Linked belt tests to members, instructors, and belt ranks.
- Centralized financial records in the `Payments` table.
- Applied foreign keys and check constraints to maintain valid relationships, dates, and financial values.

## Technologies

DBML, dbdiagram.io, SQL Server data types.

## Project Files

- [Database Schema](./schema.dbml)
- [ERD Diagram (PDF)](./erd.pdf)
