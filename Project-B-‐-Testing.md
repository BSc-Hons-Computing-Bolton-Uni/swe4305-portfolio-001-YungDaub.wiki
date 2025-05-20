To test this application there are key features I am looking for in each class and function
# Student class
getStudentID() - returns unique ID entered by the student

getName() - Returns the name entered by the student

setName (String name) - updates student name

# Module Class

addOrUpdateMark(String studentID) - adds or updates the mark tied to the student id

getMark (String studentID) - Retrieves mark based on student ID

getAllMarks() - returns all marks for all students

getModuleCode() - returns the unique module code

getModuleName() - returns module name

# studentPerformance 

addStudent(Student student)

addModule(Module module)

findStudent(String studentID)

findModule(string, moduleCode)

getStudents()

getModules()

# GradeCalculator

calculateGrade(int mark)

# Main Class

main(String[] args) - the main entry point to display the menu to the user

addStudent()  

addModule()

enterMark()

viewGrade()

viewModuleStats()






# Utility
Scanner scanner - used to read user input most commonly with scanner.nextline
StudentPerformance - used to store all student and module data

# Black Box Testing

Testing the program as the user will see it 

<img width="314" alt="Screenshot 2025-05-20 at 00 19 50" src="https://github.com/user-attachments/assets/a40a2a50-c220-4dec-8a81-7381f30a2caf" />

The user will be presented with 6 menu options, upon starting the program. They all say what they do.

<img width="448" alt="Screenshot 2025-05-20 at 00 26 32" src="https://github.com/user-attachments/assets/0ca487c7-4566-4108-9c08-65e531845e02" />

When the first option is selected The user is asked to enter the Student ID and the name 

<img width="334" alt="Screenshot 2025-05-20 at 00 26 51" src="https://github.com/user-attachments/assets/0849c311-9c87-4e29-b5cf-22c3054fd9f0" />

When the second option is selected the user will be prompted to add the name and code of the module

<img width="297" alt="Screenshot 2025-05-20 at 00 27 17" src="https://github.com/user-attachments/assets/fb36c1c7-cbbe-4328-a919-af68da71d213" />

option 3 will ask for the code for both the module and student to assign a mark to the student for that module

<img width="345" alt="Screenshot 2025-05-20 at 00 27 41" src="https://github.com/user-attachments/assets/4c1f1b8e-3c46-47d0-949e-eddb3e5a4b38" />

The 4th option will display the grades of all students in total.

<img width="358" alt="Screenshot 2025-05-20 at 00 28 12" src="https://github.com/user-attachments/assets/c5a46003-65b3-422b-ae62-19364b181678" />

the 5th will display the stats for each module

<img width="328" alt="Screenshot 2025-05-20 at 01 18 15" src="https://github.com/user-attachments/assets/029d0862-2358-4226-8d37-4bcf95ecba6a" />

the 6th option will exit


# Testing empty input

When testing empty user input I realised that it would allow for the student ID to be left blank.
<img width="498" alt="Screenshot 2025-05-20 at 01 31 45" src="https://github.com/user-attachments/assets/4d42cd29-0cd2-402b-937d-c01531d2c664" />
 
The same with the student name therefore I had to edit the addStudent method in the main, I added an if statement to validate this input and display an error message to the user and loop so they have another chance to enter a correct input. 

I did have to add some additional code into the enterMark in order to log invalid inputs, as there's quite a few ways to catch invalid inputs


# Test Table

The quickest and most efficient way to do this is to log each test case into a set of testing table. Below you will find a testing table for each method or class

 ### Boundary Value Testing – `enterMark()`

| Test Case ID | Input Mark | Expected Outcome                          | Actual Outcome | Pass/Fail |
|--------------|------------|-------------------------------------------|----------------|-----------|
| TC01         | -1         | Rejected – "Invalid mark..."             | Rejected       | Pass      |
| TC02         | 0          | Accepted – mark recorded                 | Accepted       | Pass      |
| TC03         | 100        | Accepted – mark recorded                 | Accepted       | Pass      |
| TC04         | 101        | Rejected – "Invalid mark..."             | Rejected       | Pass      |
| TC05         | abc        | Rejected – "Invalid input..."            | Rejected       | Pass      |
| TC06         | 50         | Accepted – mark recorded                 | Accepted       | Pass      |

#### Student Management - `addStudent()`

| Test Case ID | Input Student ID | Input Name     | Expected Outcome                  | Actual Outcome | Pass/Fail |
|--------------|------------------|----------------|-----------------------------------|----------------|-----------|
| TC-S1        | S001             | Alice Smith    | Student added successfully        |                |           |
| TC-S2        | ""               | Alice Smith    | Error: Student ID cannot be empty |                |           |
| TC-S3        | S002             | ""             | Error: Name cannot be empty       |                |           |
| TC-S4        | S001             | Bob Jones      | Error: Duplicate ID not allowed   |                |           |
| TC-S5        | S@#              | Alice Smith    | Error: Invalid characters in ID   |                |           |


#### Module Management - `addModule()`

| Test Case ID | Input Module Code | Input Module Name | Expected Outcome                     | Actual Outcome | Pass/Fail |
|--------------|-------------------|-------------------|--------------------------------------|----------------|-----------|
| TC-M1        | CS101             | Programming       | Module added successfully            |                |           |
| TC-M2        | ""                | Programming       | Error: Module code cannot be empty   |                |           |
| TC-M3        | CS102             | ""                | Error: Module name cannot be empty   |                |           |
| TC-M4        | CS101             | Data Structures   | Error: Duplicate code not allowed    |                |           |
| TC-M5        | @MOD!             | Networks          | Error: Invalid characters in code    |                |           |


#### Entering Marks - `addOrUpdateMark()`

| Test Case ID | Student ID | Module Code | Mark | Expected Outcome                                | Actual Outcome | Pass/Fail |
|--------------|------------|-------------|------|-------------------------------------------------|----------------|-----------|
| TC-E1        | S001       | CS101       | 85   | Mark added successfully                         |                |           |
| TC-E2        | S999       | CS101       | 75   | Error: Student not found                        |                |           |
| TC-E3        | S001       | MOD404      | 60   | Error: Module not found                         |                |           |
| TC-E4        | S001       | CS101       | 101  | Error: Mark out of valid range (0-100)          |                |           |
| TC-E5        | S001       | CS101       | -5   | Error: Negative mark not allowed                |                |           |
| TC-E6        | S001       | CS101       | 90   | Mark updated successfully (existing overwritten)|                |           |


#### Grade Calculation - `GradeCalculator.calculateGrade()`

| Test Case ID | Input Mark | Expected Grade          | Actual Grade | Pass/Fail |
|--------------|------------|--------------------------|---------------|-----------|
| TC-G1        | 85         | A (First Class)          |               |           |
| TC-G2        | 70         | A (First Class)          |               |           |
| TC-G3        | 69         | B (Upper Second Class)   |               |           |
| TC-G4        | 60         | B (Upper Second Class)   |               |           |
| TC-G5        | 50         | C (Lower Second Class)   |               |           |
| TC-G6        | 40         | D (Third Class)          |               |           |
| TC-G7        | 39         | F (Fail)                 |               |           |
| TC-G8        | -10        | Error/Handled gracefully |               |           |
| TC-G9        | 101        | Error/Handled gracefully |               |           |


#### Viewing Student Grades - `viewGrades()`

| Test Case ID | Scenario Description                             | Expected Output                                           | Actual Output | Pass/Fail |
|--------------|--------------------------------------------------|-----------------------------------------------------------|---------------|-----------|
| TC-V1        | Student has marks for all modules                | Display all modules with grades                           |               |           |
| TC-V2        | Student has no marks                             | Only student info, no grades                              |               |           |
| TC-V3        | Multiple students with mixed mark data           | Each student displays only their own marks                |               |           |


#### Module Statistics - `viewModuleStats()`

| Test Case ID | Module | Marks Entered          | Expected Stats Output                              | Actual Output | Pass/Fail |
|--------------|--------|------------------------|----------------------------------------------------|---------------|-----------|
| TC-MS1       | CS101  | 85, 75, 65, 55, 45     | Mean = 65, Min = 45, Max = 85, all grades shown    |               |           |
| TC-MS2       | CS102  | [none]                 | Output: "No marks entered."                        |               |           |
| TC-MS3       | MOD404 | 100, 100, 100          | Mean = 100, Grade A = 3 (100%)                     |               |           |


#### System Navigation and Input Handling

| Test Case ID | User Input      | Expected Behavior                        | Actual Behavior | Pass/Fail |
|--------------|-----------------|------------------------------------------|-----------------|-----------|
| TC-N1        | 1               | Triggers "Add Student"                   |                 |           |
| TC-N2        | 6               | Exits program                            |                 |           |
| TC-N3        | x               | Error: Invalid menu choice               |                 |           |
| TC-N4        | 999             | Error: Out-of-range option               |                 |           |


#### General Input Validation

| Test Case ID | Input Type         | Input Value      | Expected Behavior                      | Actual Behavior | Pass/Fail |
|--------------|--------------------|------------------|----------------------------------------|-----------------|-----------|
| TC-IV1       | Student ID         | "  S001  "       | Trims spaces, accepts                  |                 |           |
| TC-IV2       | Module Code        | "cs101"          | Case-insensitive matching              |                 |           |
| TC-IV3       | Mark Entry         | "abc"            | Error: Non-numeric input                |                 |           |
| TC-IV4       | Name Field         | "@"              | Error: Invalid characters               |                 |           |




