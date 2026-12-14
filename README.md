# Academic Activity Management System (C)

A role-based console application written in C for managing academic activities, user accounts, and student enrollments using flat-file persistence.

## Implemented Features
- **Authentication & Registration:** User login and registration (`login.c`, `Assignment2.c`) with auto-generated student IDs.
- **Role-Based Menus:** Separate workflows for **Admin**, **Program Leader** (`leader.c`), **Program Coordinator**, and **Student** (`student.c`).
- **File Persistence:** Reads and writes structured records across `data/*.txt` (row tokenization, module/activity code mapping, and row deletion).

## Repository Structure
``text
├── src/
│   ├── Assignment2.c      # Core system entry point, menus, and role routing
│   ├── login.c            # Authentication logic
│   ├── leader.c           # Program leader operations
│   ├── student.c          # Student role operations
│   └── ...                # Supporting C modules
├── data/
│   ├── Login.txt
│   ├── StudentAccounts.txt
│   ├── accountadmin.txt
│   ├── activitycoord.txt
│   └── student.txt
└── README.md
``

## Build & Run
``bash
gcc src/Assignment2.c -o activity_manager
./activity_manager
``

## Team
Developed with Mohammed Rasheed Yehia Al Haddad and Yehia Rasheed Yehia Al Haddad.
