# Hospital Appointment Booking System

A Java Swing + MySQL desktop application for a student Java project. Patients can create an account, log in, view doctors, book appointments, view their bookings, and cancel appointments.

## Features

- Patient registration and login
- Password hashing (SHA-256 demo implementation)
- List of active doctors and their specializations
- Appointment booking with date/time validation
- View personal appointments
- Cancel a booked appointment
- SQL prepared statements for database operations

## Tech stack

- Java 17+
- Java Swing (GUI)
- MySQL 8+
- JDBC / MySQL Connector/J
- Maven

## Project structure

```text
Hospital-Appointment-Booking-System/
├── database/hospital.sql
├── src/main/java/com/hospital/
│   ├── Main.java
│   ├── DB.java
│   ├── Ui.java
│   ├── PasswordUtil.java
│   ├── LoginFrame.java
│   ├── RegisterFrame.java
│   ├── DashboardFrame.java
│   ├── DoctorsFrame.java
│   ├── AppointmentFrame.java
│   └── MyAppointmentsFrame.java
├── pom.xml
├── README.md
└── .gitignore
```

## Requirements

1. JDK 17 or newer
2. MySQL Server 8 or newer
3. Maven 3.8+
4. An IDE such as IntelliJ IDEA, Eclipse, or NetBeans (optional)

## Setup

### 1. Create the database

Open MySQL Workbench or the MySQL command line and execute:

```sql
SOURCE /full/path/to/Hospital-Appointment-Booking-System/database/hospital.sql;
```

Alternatively, open `database/hospital.sql` in MySQL Workbench and run the script. It creates the `hospital_booking` database, tables, and three sample doctors.

### 2. Configure database credentials

The default connection is:

- URL: `jdbc:mysql://localhost:3306/hospital_booking?useSSL=false&serverTimezone=UTC`
- Username: `root`
- Password: empty

For a different setup, set environment variables before starting the app:

**Windows PowerShell**
```powershell
$env:HOSPITAL_DB_URL="jdbc:mysql://localhost:3306/hospital_booking?useSSL=false&serverTimezone=UTC"
$env:HOSPITAL_DB_USER="root"
$env:HOSPITAL_DB_PASSWORD="your_mysql_password"
```

**macOS / Linux**
```bash
export HOSPITAL_DB_URL="jdbc:mysql://localhost:3306/hospital_booking?useSSL=false&serverTimezone=UTC"
export HOSPITAL_DB_USER="root"
export HOSPITAL_DB_PASSWORD="your_mysql_password"
```

Do not commit real database passwords to GitHub.

### 3. Run the application

From the project root:

```bash
mvn clean compile
mvn exec:java -Dexec.mainClass="com.hospital.Main"
```

If your Maven setup does not have the exec plugin configured, add this command to `pom.xml` inside `<build><plugins>`:

```xml
<plugin>
  <groupId>org.codehaus.mojo</groupId>
  <artifactId>exec-maven-plugin</artifactId>
  <version>3.5.0</version>
</plugin>
```

Or open the project in your IDE and run `com.hospital.Main`.

## How to use

1. Start the app and choose **Create account**.
2. Register with your name, email, phone, and a password (minimum 6 characters).
3. Log in with the same email and password.
4. Select **View Doctors** to see available doctors.
5. Select **Book Appointment**, choose a doctor, enter date and time, and confirm.
6. Select **My Appointments** to view or cancel a booking.

## Upload to GitHub

Create a new empty repository on GitHub, then run these commands in the project folder:

```bash
git init
git add .
git commit -m "Initial Hospital Appointment Booking System"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/Hospital-Appointment-Booking-System.git
git push -u origin main
```

Replace `YOUR-USERNAME` with your GitHub username.

## Notes and limitations

- This is an educational/demo project, not a production hospital system.
- The sample password hashing uses SHA-256 without a per-user salt to keep the project dependency-light. For real applications, use a password-hashing algorithm such as BCrypt or Argon2 with unique salts.
- The database schema includes a doctor/time index, but does not yet enforce prevention of overlapping bookings. A production version should add transaction-safe slot validation and role-based administration.
- There is no admin dashboard in this starter version; doctors are added through SQL.
- Never use real patient information when testing or publishing screenshots.
