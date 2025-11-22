# Student Result Management System

A simple Java console application that manages student results by collecting student details and marks, validating inputs, calculating averages, and displaying pass/fail results. This project demonstrates exception handling in Java, including custom exceptions and robust input validation.

## Features

- Add student details including roll number, name, and marks for three subjects
- Custom exception `InvalidMarksException` to validate marks within 0-100 range
- Calculate average marks and determine pass/fail with threshold 40
- Display student details by roll number search
- Handle invalid input gracefully using try-catch blocks
- Menu-driven user interface for ease of use


### Running the Program

1. Clone or download this repository.
2. Open a terminal or command prompt and navigate to the project directory.
3. Compile the Java source files:
javac InvalidMarksException.java ,  Student.java,   ResultManager.java
4. Run the program:
java ResultManager
5. Follow the interactive menu to add students, show results, or exit.

## Code Overview

- `InvalidMarksException.java`: Defines a custom checked exception for invalid marks.
- `Student.java`: Contains student details, validation method, average calculation, and result display.
- `ResultManager.java`: Main program handling input/output, managing Student objects and exception handling.

## Sample Interaction

===== Student Result Management System =====

Add Student

Show Student Details

Exit
Enter your choice: 1

Enter Roll Number: 101

Enter Student Name: Alice

Enter marks for subject 1: 85

Enter marks for subject 2: 92

Enter marks for subject 3: 88

Student added successfully. Returning to main menu...

===== Student Result Management System =====

Add Student

Show Student Details

Exit

Enter your choice: 2

Enter Roll Number to search: 101

Roll Number: 101

Student Name: Alice

Marks: 85 92 88

Average: 88.33

Result: Pass

Search completed.


## Exception Handling

- Throws `InvalidMarksException` when marks are out of the 0-100 range.
- Manages invalid input types and runtime errors with try-catch blocks, prompting users appropriately.

## License

This project is open for educational use and modification.

