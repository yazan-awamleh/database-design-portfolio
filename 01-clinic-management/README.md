# Clinic Management Database

## Overview

A relational database for managing clinic operations, including patients, doctors, appointments, medical records, prescriptions, and payments.

## Database Design

The schema consists of 7 tables and 7 relationships.

## Key Design Decisions

- Used a shared `Persons` table to separate common personal information from patient and doctor-specific data.
- Connected patients and doctors through appointments, allowing multiple appointments for each.
- Used one-to-one relationships to associate appointments with medical records and payments.
- Linked prescriptions to medical records through a one-to-one relationship.
- Defined enums for appointment status, gender, and payment method.
- Applied unique constraints and foreign keys to maintain referential integrity.

## Technologies

DBML, dbdiagram.io, SQL Server data types.

## Project Files

- [Database Schema](./schema.dbml)
- [ERD Diagram (PDF)](./erd.pdf)
