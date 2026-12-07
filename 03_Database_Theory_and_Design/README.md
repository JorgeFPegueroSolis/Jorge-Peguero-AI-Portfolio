# Database Theory and Design (ITSE 1346)

## About the course

This course teaches how to design a database from the business problem down to working SQL. You learn to turn requirements into a data model, draw it as an entity-relationship diagram (ERD), convert it into a relational design, normalize it, and then build and query it in Oracle. The last module connects database architecture to the AI world.

## What I learned

- **Database foundations:** what a database is, database models, and the pros and cons of relational vs. other types.
- **Business requirements:** how to gather them and turn them into a design.
- **Conceptual and physical data models:** entities, attributes and unique identifiers.
- **Relationships:** one-to-one, one-to-many, many-to-many, and more complex relationships.
- **Tracking data changes, normalization and business rules.**
- **Data modeling and mapping:** converting a logical model into a relational model, and mapping entities, attributes, and primary and foreign keys, using Oracle SQL Developer Data Modeler.
- **SQL in Oracle Application Express:** Data Definition Language (DDL), Data Manipulation Language (DML), Transaction Control Language (TCL), and queries with `SELECT`, `WHERE`, `ORDER BY` and `JOIN`.
- **Database architecture in the AI world.**

## Assignments

### Projects

Folder: [Projects/](Projects/)

| Project | What it is |
|---|---|
| Project 1: Hospital Management System | An ERD for a hospital (patients, employees, bills and more) and a written explanation of how the design meets 1NF, 2NF and 3NF: [report (PDF)](Projects/Project1_JorgePeguero_ITSE1346.pdf) and the [ERD (image)](Projects/Project1_JorgePeguero_ERD_ITSE1346.png) |
| Project 2: Logical ERD to physical model | Translating the logical ERD into a physical Oracle model: data types, `NOT NULL`, `UNIQUE` and `CHECK` constraints, parent-to-child table creation order, and test queries: [report (PDF)](Projects/Project2_JorgePeguero_ITSE1346.pdf) |

### Module assignments

Folder: [Module_Assignments/](Module_Assignments/)

| Module | Topic | Files |
|---|---|---|
| 0 | Introduction to database architecture | [docx](Module_Assignments/Intro_to_DB_Architecture.docx) |
| 2 | Relational databases, conceptual and physical models, entities and attributes | [pdf](Module_Assignments/Module2_JorgePeguero_ITSE1346.pdf) |
| 3 | Unique identifiers | [pdf](Module_Assignments/Module3_Jorge_Peguero_ITSE1346.pdf) |
| 4 | Relationships | [pdf](Module_Assignments/Module4_JorgePeguero_ITSE1346.pdf) |
| 5 | More with relationships | [pdf](Module_Assignments/Module5_JorgePeguero_ITSE1346.pdf) |
| 6 | Tracking data changes, normalization and business rules | [6A](Module_Assignments/Module6A_JorgePeguero_ITSE1346.pdf) · [6B](Module_Assignments/Module6B_JorgePeguero_ITSE1346.pdf) |
| 7 | Data modeling terminology and mapping | [pdf](Module_Assignments/Module7_JorgePeguero_ITSE1346.pdf) |
| 8 | Logical to relational model | [8A](Module_Assignments/Module8A_JorgePeguero_ITSE1346.pdf) · [8B](Module_Assignments/Module8B_JorgePeguero_ITSE1346.pdf) |
| 9 | Introduction to SQL and Oracle APEX (DDL) | [pdf](Module_Assignments/Module9_JorgePeguero_ITSE1346.pdf) · [sample data](Module_Assignments/Module9_obl_Sports_data.zip) |
| 10 | DML and TCL | [10A](Module_Assignments/Module10A_JorgePeguero_ITSE1346.pdf) · [10B](Module_Assignments/Module10B_JorgePeguero_ITSE1346.pdf) |
| 11 | `SELECT`, `WHERE`, `ORDER BY`, `JOIN` | [11A](Module_Assignments/Module11A_JorgePeguero_ITSE1346.pdf) · [11B](Module_Assignments/Module11B_JorgePeguero_ITSE1346.pdf) · [11C](Module_Assignments/Module11C_JorgePeguero_ITSE1346.pdf) · [11D](Module_Assignments/Module11D_JorgePeguero_ITSE1346.pdf) |
| 12 | Database architecture in the AI world | [Part 1](Module_Assignments/Introduction_to_Database_Architecture_in_the_AI_World_-_Part_1.docx) · [Part 2](Module_Assignments/Introduction_to_Database_Architecture_in_the_AI_World_-_Part_2.docx) |

## How to run

The assignments are documents with screenshots, diagrams and SQL. There is no code to install. To reproduce the SQL work, use an Oracle Application Express (APEX) workspace and load the module 9 sample data.
