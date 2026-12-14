
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0F172A,50:164E63,100:2563EB&height=180&section=header&text=EVENT%20MANAGEMENT%20SYSTEM&fontSize=38&fontColor=FFFFFF&fontAlignY=50&animation=fadeIn&stroke=36CFC9&strokeWidth=3" width="100%" alt="Event Management System"/>

<br/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=32&duration=3000&pause=1000&color=2563EB&center=true&vCenter=true&width=600&lines=SQL+PROJECT" alt="SQL Project"/>

<br/><br/>

<img src="https://img.shields.io/badge/MYSQL-164E63?style=for-the-badge&logo=mysql&logoColor=white" />
<img src="https://img.shields.io/badge/DATABASE-2563EB?style=for-the-badge" />
<img src="https://img.shields.io/badge/SQL_QUERIES-0F172A?style=for-the-badge" />

</div>

<hr/>

</div><hr/>📚 Table of Contents

- "🌟 Project Overview" (#-project-overview)
- "✨ Features" (#-features)
- "🧰 Concepts Used" (#-concepts-used)
- "🔄 Program Flowchart" (#-program-flowchart)
- "🏗️ Method Structure" (#️-method-structure)
- "🧠 Explanation" (#-explanation)
- "📸 Screenshot" (#-screenshot)
- "📁 Project Structure" (#-project-structure)
- "👩‍💻 Author" (#-author)

---

🌟 Project Overview

The Event Management System is a database project developed using MySQL to manage and organize event-related information efficiently.

The project maintains records of venues, organizers, events, attendees, ticket bookings, and payments through a relational database structure.

It uses SQL queries to perform data management, establish relationships between tables, retrieve information, and analyze event bookings and payment records.

The main objective of this project is to understand and implement important SQL concepts through a practical database management system.

---

✨ Features

- Database Management: Creates and manages a relational database using MySQL.
- Venue Management: Stores venue names, locations, and seating capacities.
- Organizer Management: Maintains organizer details and contact information.
- Event Management: Stores event names, dates, ticket prices, and seat availability.
- Attendee Management: Maintains attendee information.
- Ticket Booking: Records event bookings and booking statuses.
- Payment Management: Stores payment amounts, statuses, and dates.
- Data Operations: Performs INSERT, UPDATE, SELECT, and DELETE operations.
- Relationship Management: Connects related tables using Primary Keys and Foreign Keys.
- Data Analysis: Uses SQL functions and queries to analyze event revenue, bookings, and demand.

---

🧰 Concepts Used

SQL Concept| Implementation
Database & Table Creation| "CREATE DATABASE", "CREATE TABLE"
Data Manipulation| "INSERT", "UPDATE", "DELETE"
Data Retrieval| "SELECT", "WHERE"
Constraints| "PRIMARY KEY", "FOREIGN KEY", "UNIQUE", "NOT NULL"
SQL Clauses| "WHERE", "GROUP BY", "HAVING", "ORDER BY", "LIMIT"
SQL Operators| "AND", "OR", "NOT", "BETWEEN"
Joins| "INNER JOIN", "LEFT JOIN", "RIGHT JOIN", "UNION"
Subqueries| Nested queries and correlated subqueries
Aggregate Functions| "SUM()", "AVG()", "MAX()", "MIN()", "COUNT()"
Date & Time Functions| "MONTH()", "DATEDIFF()", "DATE_FORMAT()"
String Functions| "UPPER()", "TRIM()", "COALESCE()"
Window Functions| "RANK()", "SUM() OVER()", "COUNT() OVER()"
Conditional Expressions| "CASE"


## 🗄️ Database Schema

| Table Name | Primary Key | Foreign Key |
|---|---|---|
| Venues | `venue_id` | — |
| Organizers | `organizer_id` | — |
| Events | `event_id` | `venue_id`, `organizer_id` |
| Attendees | `attendee_id` | — |
| Tickets | `ticket_id` | `event_id`, `attendee_id` |
| Payments | `payment_id` | `ticket_id` |


## ⚡ Quick Navigation

- [🌟 Project Overview](#-project-overview)
- [✨ Features](#-features)
- [🧰 Concepts Used](#-concepts-used)
- [🗄️ Database Schema](#️-database-schema)
- [🔄 Program Flowchart](#-program-flowchart)
- [🏗️ Method Structure](#️-method-structure)
- [🧠 Explanation](#-explanation)
- [📸 Screenshot](#-screenshot)
- [📁 Project Structure](#-project-structure)
- [👩‍💻 Author](#-author)


## 🔄 Database Relationship Diagram

```mermaid
erDiagram
    VENUES ||--o{ EVENTS : hosts
    ORGANIZERS ||--o{ EVENTS : manages
    EVENTS ||--o{ TICKETS : has
    ATTENDEES ||--o{ TICKETS : books
    TICKETS ||--o{ PAYMENTS : receives

    VENUES {
        int venue_id PK
        varchar venue_name
        varchar location
        int capacity
    }

    ORGANIZERS {
        int organizer_id PK
        varchar organizer_name
        varchar contact_email
        varchar phone_number
    }

    EVENTS {
        int event_id PK
        date event_date
        int venue_id FK
        int organizer_id FK
        decimal ticket_price
        int total_seats
        int available_seats
    }

    ATTENDEES {
        int attendee_id PK
        varchar name
        varchar email
        varchar phone_number
    }

    TICKETS {
        int ticket_id PK
        int event_id FK
        int attendee_id FK
        date booking_date
        enum status
    }

    PAYMENTS {
        int payment_id PK
        int ticket_id FK
        decimal amount_paid
        enum payment_status
        datetime payment_date
    }

## 🔄 Database Relationship Diagram


```mermaid
erDiagram
    VENUES ||--o{ EVENTS : hosts
    ORGANIZERS ||--o{ EVENTS : manages
    EVENTS ||--o{ TICKETS : has
    ATTENDEES ||--o{ TICKETS : books
    TICKETS ||--o{ PAYMENTS : receives

    VENUES {
        int venue_id PK
        varchar venue_name
        varchar location
        int capacity
    }

    ORGANIZERS {
        int organizer_id PK
        varchar organizer_name
        varchar contact_email
        varchar phone_number
    }

    EVENTS {
        int event_id PK
        date event_date
        int venue_id FK
        int organizer_id FK
        decimal ticket_price
        int total_seats
        int available_seats
    }

    ATTENDEES {
        int attendee_id PK
        varchar name
        varchar email
        varchar phone_number
    }

    TICKETS {
        int ticket_id PK
        int event_id FK
        int attendee_id FK
        date booking_date
        enum status
    }

    PAYMENTS {
        int payment_id PK
        int ticket_id FK
        decimal amount_paid
        enum payment_status
        datetime payment_date
    }
