# Academic Activity Management System (C)

A role-based console application in C for managing academic activities, student enrollments, and user accounts with structured flat-file persistence.

## Key Features
- **Authentication & Registration:** User login and account creation (`src/login.c`, `src/Assignment2.c`) with randomized student ID generation.
- **Role-Based Workflows:** Dedicated menus for **Admin**, **Program Leader** (`src/leader.c`), **Program Coordinator**, and **Student** (`src/student.c`).
- **Flat-File Persistence:** Tokenizes, updates, and deletes structured records across `data/*.txt` (`Login.txt`, `StudentAccounts.txt`, `accountadmin.txt`, `activitycoord.txt`, `student.txt`).

## Repository Structure
``text
├── src/
├── data/
└── README.md
``

## Build & Run
``bash
gcc src/Assignment2.c -o activity_manager
./activity_manager
``

## Tech Stack
- C (Standard Library)