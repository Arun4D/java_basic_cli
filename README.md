# Java 21 CLI Student Database (H2, No Maven/Gradle)

## Prerequisites
- Java 21 installed and available in PATH
- Download H2 Database JAR from: https://search.maven.org/remotecontent?filepath=com/h2database/h2/2.3.232/h2-2.3.232.jar

  - Download the latest version (e.g., h2-2.3.232.jar)
  - Place the JAR in the project directory

## Compile
```
javac -cp ".;h2-2.3.232.jar" StudentDatabaseApp.java
```

## Run
```
java -cp ".;h2-2.3.232.jar" StudentDatabaseApp
```

## Features
- CLI menu for CRUD operations on Student table
- Student table columns:
  - student_id (INT, PRIMARY KEY, AUTO_INCREMENT)
  - first_name (VARCHAR)
  - last_name (VARCHAR)
  - dob (DATE)
  - department (VARCHAR)
  - student_accadamic_start_year (INT)
  - student_accadamic_end_year (INT)

## Notes
- The database is stored in a file named `studentdb` in the current directory.
- No external build tools required.

## How to View Student Database in Browser

You can use the H2 Database Console to view and manage your student database in a web browser:

1. Open a terminal in your project directory (where the H2 JAR is located).
2. Start the H2 Console:
   ```
   java -jar h2-2.3.232.jar
   ```
3. Open your browser and go to: [http://localhost:8082](http://localhost:8082)
4. On the login page, use these settings:
   - **JDBC URL:** `jdbc:h2:./studentdb`
   - **User Name:** `sa`
   - **Password:** (leave blank)
5. Click "Connect" to view and manage your Student table.
