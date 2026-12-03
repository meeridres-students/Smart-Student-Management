# Smart Student Management System

A beginner-level C++ console application developed as a first-semester university project at **Sukkur IBA University**.

The Smart Student Management System helps users manage basic student academic records, search for students, calculate results, and save information for future use.

## Project Overview

This project demonstrates the practical use of fundamental C++ programming concepts through a simple menu-driven application.

Each student record contains:
- Student Name
- Roll Number
- Marks

The program can store up to **50 student records**.

## Features

- Add a new student
- Display all student records
- Search for a student using roll number
- Calculate percentage and grade
- Display Pass/Fail status
- Prevent duplicate roll numbers
- Validate positive roll numbers
- Validate marks between 0 and 100
- Save records in a text file
- Automatically load previously saved records
- Save records when exiting the application

## Technologies Used

| Technology | Purpose |
|---|---|
| C++ | Programming language |
| Dev-C++ | Development environment |
| iostream | Input and output |
| string | Student names |
| fstream | File handling |
| Arrays | Store student records |

## C++ Concepts Demonstrated

- Variables and data types
- One-dimensional arrays
- Strings
- If-else statements
- Switch statements
- For loops
- While loops
- Do-while loops
- Break and continue
- Input validation
- File handling (`ifstream` and `ofstream`)

## Result Calculation

The system calculates the percentage using marks out of 100.

| Percentage | Grade | Status |
|---|---|---|
| 90–100 | A | Pass |
| 80–89 | B | Pass |
| 70–79 | C | Pass |
| 60–69 | D | Pass |
| Below 60 | F | Fail |

## How to Run

1. Download or clone this repository.
2. Open `main.cpp` in Dev-C++ or another C++ IDE.
3. Compile the source code.
4. Run the program.
5. Select an option from the main menu.

### Compile Using g++

```bash
g++ main.cpp -o student_management
```

### Run

```bash
./student_management
```

On Windows:

```bash
student_management.exe
```

## File Storage

The application uses a text file named:

`student_records.txt`

Student information is saved in this file and loaded when the program starts.

Each student record is stored using the following order:

1. Student name
2. Roll number
3. Marks

## Project Structure

```text
Smart-Student-Management/
│
├── main.cpp
├── README.md
└── student_records.txt
```

`student_records.txt` is generated when records are saved; it does not need to be committed with real student information.

## Limitations

- Maximum capacity of 50 students.
- Console-based interface.
- No database integration.
- No editing or deleting of existing records.
- Designed for basic single-user record management.

## Future Improvements

- Add student record editing and deletion.
- Add sorting by marks.
- Generate student performance summaries.
- Improve the user interface.
- Introduce database storage in a future version.

## Academic Information

**Project:** Smart Student Management System  
**Developed by:** Muhammad Idrees  
**Department:** Computer Systems Engineering  
**University:** Sukkur IBA University  
**Semester:** First Semester  
**Course:** CSE-122 – Computer Programming

## Author

**Muhammad Idrees**

GitHub: [meeridres-students](https://github.com/meeridres-students)

---

*Developed as an academic project to practice fundamental C++ programming and problem-solving skills.*
