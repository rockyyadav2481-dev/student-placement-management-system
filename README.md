# Student Placement Management System

A beginner-friendly Student Placement Management System made using the C programming language.

## Features

### Student
- Student registration with a unique Student ID
- Student login using Student ID and password
- View student profile
- Update name, CGPA and skills
- Change student password
- Check company eligibility according to CGPA
- Apply for available company placements

### Admin
- Admin login
- Add and delete student records
- View all student records
- Add and view companies
- Update student placement status
- View placement report
- Change admin password

## Requirements
- GCC compiler (or another C compiler)
- Windows, Linux or macOS

## How to Run

### Windows (GCC)

Open Command Prompt or Git Bash in the project folder and run:

```bash
gcc Student_Placement_Management_System.c -o placement
./placement
```

On Windows Command Prompt, run the program with:

```bash
placement.exe
```

### Linux / macOS

```bash
gcc Student_Placement_Management_System.c -o placement
./placement
```

## Default Admin Login

On the first run, use:

- Username: `admin`
- Password: `admin123`

After logging in, use **Change Admin Password** from the Admin Dashboard.

Student accounts are created through **Student Registration** or by the admin. Student passwords must contain at least 6 characters.

## Data Files

The program creates these files in the same folder when it runs:

- `placement.dat` — stores student and company records
- `admin.dat` — stores admin login details

Keep these files in the same folder as the program if you want to retain saved records and login details. Do not upload files containing real student information or passwords to a public GitHub repository.

## Important Security Note

This is an educational mini project. Passwords are stored in local data files in readable form, so this version is not suitable for real student or institutional data. Do not use real passwords or sensitive personal information. A production system should use secure password hashing, access controls and protected storage.

## Project Purpose

This project demonstrates basic C programming concepts such as:
- Structures
- Functions
- Arrays
- Conditional statements and loops
- File handling
- Student and admin login
- Basic record management

## Author

Created as a C language mini project for learning and practice.
