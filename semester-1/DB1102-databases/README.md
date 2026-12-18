# DB1102 - Databases

Introduction to relational databases and SQL.

## Assignments

Assignments are graded either A-F or Pass/Fail.

- [Assignment 1](assignments/assignment-1/): Designed a relational database for a game-themed
  project (WoW Forever) and wrote the SQL to create the schema, insert data and query it.
  - **Schema:** Created the tables with primary and foreign keys (`assignment.sql`).
  - **Data:** Filled the tables with sample data.
  - **Queries:** Wrote queries against the database (`assignment-sporringer.sql`).
  - **Report:** PDF report documenting the database design (`wow-forever-database.pdf`).

  **Grade:** Pass

## Exam

- **Final exam:** Individual portfolio exam built on the same game-themed case (WoW Forever).
  Delivered as four videos, SQL files and a PDF case description. No files published.
  - **ER model:** Modelled the database in diagrams.net with crow's foot notation, and added a
    junction table live to resolve a many-to-many relationship.
  - **Database script:** Wrote and ran a script that creates seven tables with primary, foreign
    and composite keys, and fills them with sample data.
  - **SQL queries:** Wrote queries using `INNER JOIN` and `LEFT JOIN`, `GROUP BY`, `HAVING`,
    aggregate functions and a correlated subquery, and live-coded a view.
  - **Normalization:** Explained functional dependencies and determinants, and showed why the
    tables are in third normal form (3NF).

  **Grade:** Pending

## What I learned

- Design a relational database from scratch: ER modelling, keys, and resolving many-to-many
  relationships with junction tables.
- Write SQL to create, fill and query a database, including joins, grouping, aggregates and subqueries.
- Normalize tables to 3NF and explain why, using functional dependencies.
- Understand how applications talk to databases, which is the basis for spotting risks like SQL injection.
