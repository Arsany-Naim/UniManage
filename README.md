# University Management System

A console-based University Management System written in Java, built around an MVC-style structure and backed by a MySQL database. Users log in as either staff or students and interact through nested text menus to manage departments, classes, courses, employees, students, and grades.

## Features

### Manager (Management department employee)
- Create / read / update / delete **Departments**, **Classes**, **Courses**, **Employees**, and **Students**
- Change own password

### Professor (other employees)
- View all departments, classes, and courses
- View own assigned courses and the students in each course
- Add, view, update, and delete course grades
- Update a course's maximum grade
- Change own password

### Student
- Register for available courses
- View own profile data
- View available courses
- View own grades
- Change own password

## Tech Stack
- **Language:** Java (JDK 11+ recommended)
- **Database:** MySQL (schema name: `university`)
- **JDBC Driver:** MySQL Connector/J
- **Build:** Eclipse project (`.classpath`, `.project`, `module-info.java`)

## Project Structure
```
src/
├── module-info.java
├── Controller/        # Operation classes (one per menu action)
│   ├── Login.java     # Application entry point
│   ├── Create*.java
│   ├── Read*.java
│   ├── Update*.java
│   └── Delete*.java
└── Model/             # Domain entities and persistence
    ├── Database.java  # JDBC connection wrapper
    ├── Operation.java # Common interface for menu operations
    ├── Employee.java
    ├── Student.java
    ├── Department.java
    ├── Class.java
    ├── Course.java
    └── Grade.java
```

## Database Setup

The application connects to a local MySQL instance using:
```
URL:  jdbc:mysql://localhost/university
User: user
Pass: #1#2#3%1%2%3
```

You will need a MySQL database named `university` containing at least the following tables (inferred from the queries used in the code):

- `employees` (`ID`, `FirstName`, `LastName`, `Email`, `PhoneNumber`, `BirthDate`, `Salary`, `Department`, `Password`)
- `students` (`ID`, `FirstName`, `LastName`, `Email`, `PhoneNumber`, `BirthDate`, `Class`, `Password`)
- `departments`
- `classes`
- `courses`
- One table per course (e.g. `course 1`) holding registered students and grades

A `Management` department must exist; employees in that department get the manager menu, all others get the professor menu.

To use different credentials, edit [src/Model/Database.java](src/Model/Database.java).

## Running

1. Install MySQL and create the `university` database with the tables and seed data described above.
2. Add the **MySQL Connector/J** JAR to the project build path.
3. Open the project in Eclipse (or any IDE that understands `.project` / `.classpath`).
4. Run [src/Controller/Login.java](src/Controller/Login.java) as a Java application.
5. At the prompt, choose `1` for Staff or `2` for Student, then enter your email and password.

## Notes / Limitations

This is an educational OOP project. A few things to be aware of if you intend to extend it:

- SQL is built via string concatenation (no prepared statements) — vulnerable to SQL injection. Not suitable for production as-is.
- Passwords are stored and compared as plain text.
- Database credentials are hardcoded in `Database.java`.
- Input is read with `Scanner.nextInt()` / `next()` and will throw on unexpected input.

## Author
Bichoy Emad