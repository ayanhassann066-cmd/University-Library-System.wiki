University Library Management System

Project Overview

The University Library Management System is a Python-based application developed for COM5013 Algorithms and Data Structures coursework. It manages library books, student borrowing, returns, overdue fines and waiting lists.

Development Summary

The following development stages are documented retrospectively:

1. Created Book, Student and Loan classes using object-oriented programming.
2. Implemented book registration, searching and display functionality.
3. Developed borrowing and returning operations.
4. Implemented a maximum borrowing limit of two books per student.
5. Introduced a 21-day loan period and overdue fines of £0.50 per day.
6. Implemented Bubble Sort for alphabetical book ordering.
7. Developed FIFO waiting-list management.
8. Conducted functional testing and debugging.
9. Uploaded the source code and README documentation to GitHub.

Data Structures and Algorithms

- Dictionaries: Efficient retrieval of books and students using unique identifiers.
- Lists: Storage of loan records and borrowed books.
- FIFO Queue: Management of student waiting-list priority.
- Bubble Sort: Alphabetical ordering of library books.

Testing and Validation

Functional testing covered book searching, alphabetical sorting, borrowing restrictions, successful borrowing and returning, overdue fine calculations and waiting-list functionality.

Testing evidence is included in the coursework report.

Project Management

GitHub Issues contains retrospective records of completed development and testing activities. Git commit history records the application upload and project documentation.

Running the Application

Open the project folder in Visual Studio Code and execute:

 py main.py

Limitations and Future Improvements

- Permanent database storage.
- Graphical user interface.
- Student registration and authentication.
- More efficient sorting algorithms for larger datasets.