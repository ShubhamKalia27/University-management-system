🎓 University Management System

A desktop-based University Management System built with Java Swing and MySQL to simplify common university administration tasks such as managing students, faculty, leaves, fees, examinations, and academic results.

💡 This project is designed as a practical Java desktop application demonstrating GUI development, JDBC connectivity, CRUD operations, and database-driven management.

✨ Features

👨‍🎓 Student Management

Add new student records

View student details

Update student information

Search students by roll number

Manage student leave applications

View student leave details

👨‍🏫 Faculty Management

Add new faculty/teacher records

View faculty details

Update faculty information

Search faculty by employee ID

Manage faculty leave applications

View faculty leave details

📝 Examination & Results

Enter student marks

View examination results

Search results using roll number

Display semester-wise academic information

💰 Fee Management

View fee structure

Manage student fee records

Search student fee information

🛠️ Utilities

Integrated Notepad

Calculator

Print options for selected records

Login authentication

Splash screen and graphical interface

🖥️ Application Modules

Module

Purpose

🔐 Login

Secure entry into the application

👨‍🎓 Student

Add, update, search and view students

👨‍🏫 Faculty

Add, update, search and view faculty

📅 Leave

Manage student and faculty leaves

📝 Examination

Enter marks and view results

💵 Fees

Manage fee structure and student fees

🧰 Utility

Notepad and calculator

ℹ️ About

Project information

🧑‍💻 Tech Stack

Frontend / GUI

Java Swing

AWT

Backend

Java

JDBC

Database

MySQL

Libraries

MySQL Connector/J

JCalendar

rs2xml

IDE / Build

NetBeans

Apache Ant

Java Version

Java 17

🏗️ Project Structure

University-Management-System/
│
├── University Management System/
│   ├── src/
│   │   ├── icons/
│   │   └── university/
│   │       └── management/
│   │           └── system/
│   │               ├── Login.java
│   │               ├── Splash.java
│   │               ├── Project.java
│   │               ├── AddStudent.java
│   │               ├── StudentDetails.java
│   │               ├── UpdateStudent.java
│   │               ├── AddTeacher.java
│   │               ├── TeacherDetails.java
│   │               ├── UpdateTeacher.java
│   │               ├── StudentLeave.java
│   │               ├── TeacherLeave.java
│   │               ├── StudentLeaveDetails.java
│   │               ├── TeacherLeaveDetails.java
│   │               ├── EnterMarks.java
│   │               ├── ExaminationDetails.java
│   │               ├── Marks.java
│   │               ├── FeeStructure.java
│   │               ├── StudentFeeForm.java
│   │               ├── Conn.java
│   │               └── About.java
│   │
│   ├── nbproject/
│   ├── build.xml
│   └── manifest.mf
│
└── README.md

⚙️ Requirements

Before running the project, make sure you have:

JDK 17 or compatible Java version

MySQL Server

MySQL Workbench (recommended)

NetBeans IDE

MySQL Connector/J

JCalendar library

rs2xml library

🗄️ Database Setup

The application uses MySQL through JDBC.

1. Create the database

Open MySQL Workbench or the MySQL command line and create:

CREATE DATABASE universitymanagementsystem;

2. Configure database connection

The database connection is handled in:

src/university/management/system/Conn.java

Update the connection details according to your local MySQL setup:

DriverManager.getConnection(
    "jdbc:mysql:///universitymanagementsystem",
    "root",
    "YOUR_PASSWORD"
);

⚠️ Important: Never upload your real database password to GitHub. Store credentials in environment variables or a local configuration file that is excluded through .gitignore.

3. Create the required tables

The source code expects tables for areas such as:

login
student
teacher
studentleave
teacherleave
marks
subject
fee
collegefee

Make sure the database schema matches the SQL queries used by the application.

🚀 How to Run

Option 1 — NetBeans

Clone the repository:

git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git

Open NetBeans.

Select File → Open Project.

Open the University Management System folder.

Configure the required external JAR libraries.

Set up the MySQL database.

Update the database credentials in Conn.java.

Clean and Build the project.

Run the project.

Option 2 — Apache Ant

The project includes a NetBeans/Ant build.xml file.

From the project directory:

ant clean
ant

Then run the generated application according to your NetBeans/Ant configuration.

🔑 Login

The login screen authenticates users using the MySQL login table.

Create your own login credentials in the database rather than committing credentials to the repository.

Example:

INSERT INTO login (username, password)
VALUES ('admin', 'your_password');

Use a stronger authentication approach before using this project in a production environment.

📸 Screenshots

You can add screenshots of the application here to make the repository more attractive.

Recommended screenshots:

Login Screen

Main Dashboard

Add Student

Student Details

Faculty Details

Examination / Results

Fee Management

Example:

![Login Screen](screenshots/login.png)

🎯 Learning Outcomes

This project demonstrates practical experience with:

Object-Oriented Programming in Java

Java Swing GUI development

Event handling

JDBC and MySQL connectivity

CRUD operations

Database-driven applications

Form validation and data entry

JTable and desktop UI components

NetBeans project structure

Apache Ant build system

🔮 Future Improvements

Some improvements that can make the project more production-ready:

🔒 Hash passwords instead of storing plain-text passwords

🧩 Use PreparedStatement instead of building SQL queries directly

🔐 Move database credentials outside the source code

📱 Add a modern web/mobile interface

📊 Add an admin dashboard with statistics

🔎 Improve search and filtering

✅ Add stronger input validation

🧪 Add automated tests

🗃️ Add database migration/schema scripts

🎨 Modernize the Swing UI

👨‍💻 Author

Shubham Kalia

If you found this project useful, feel free to ⭐ the repository!

📄 License

This project is available for educational and learning purposes. Add an appropriate open-source license if you plan to distribute or reuse the project publicly.
