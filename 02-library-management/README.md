# Library Management Database

## Overview

A relational database for managing a library's book catalog, physical copies, users, borrowing records, reservations, and fines.

## Database Design

The schema consists of 9 tables and 8 relationships.

## Key Design Decisions

- Separated book information from physical copies to support multiple copies of the same book.
- Resolved the many-to-many relationship between books and authors using the `BookAuthors` junction table with a composite primary key.
- Used borrowing records to maintain borrowing and return history for individual book copies.
- Linked fines to borrowing records through a one-to-one relationship.
- Used enums to manage copy availability, fine status, and fine reasons.
- Centralized borrowing rules and default fine rates in a dedicated `Settings` table.
- Applied unique and check constraints to protect data integrity.

## Technologies

DBML, dbdiagram.io, SQL Server data types.

## Project Files

- [Database Schema](./schema.dbml)
- [ERD Diagram (PDF)](./erd.pdf)
