# Spring Core IoC - Skill 4: Constructor & Setter Injection

## Overview
This project demonstrates Spring Dependency Injection using:
- **Constructor Injection** for `studentId`, `name`, `year` (Student) and `courseName`, `duration` (Course)
- **Setter Injection** for `course`, `email`, `phoneNumber` (Student)
- XML-based Spring configuration via `applicationContext.xml`

## Technologies
- Java 11
- Spring Framework 5.3.30
- Maven

## Project Structure
```
springcore-student/
├── pom.xml
├── .gitignore
├── README.md
└── src/main/
    ├── java/com/klu/
    │   ├── Course.java      ← Constructor Injection
    │   ├── Student.java     ← Constructor + Setter Injection
    │   └── App.java         ← Loads Spring context, calls display()
    └── resources/
        └── applicationContext.xml  ← Bean definitions
```

## How to Run
1. Import into Spring Tool Suite: **File → Import → Maven → Existing Maven Projects**
2. Right-click `App.java` → **Run As → Java Application**

## Expected Output
```
Student ID   : 101
Student Name : ram
Academic Year: 2026
Email        : ram@klu.edu
Phone Number : 9876543210
Course       : Spring Framework (6 months)
```

## Author
[Your Name]
