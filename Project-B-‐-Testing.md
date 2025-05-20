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





 ### Boundary Value Testing – `enterMark()`

I did have to add some additional code into the enterMark in order to log invalid inputs, as there's quite a few ways to catch invalid inputs

The quickest way to do this is to log it into a testing table

| Test Case ID | Input Mark | Expected Outcome                          | Actual Outcome | Pass/Fail |
|--------------|------------|-------------------------------------------|----------------|-----------|
| TC01         | -1         | Rejected – "Invalid mark..."             | Rejected       | Pass      |
| TC02         | 0          | Accepted – mark recorded                 | Accepted       | Pass      |
| TC03         | 100        | Accepted – mark recorded                 | Accepted       | Pass      |
| TC04         | 101        | Rejected – "Invalid mark..."             | Rejected       | Pass      |
| TC05         | abc        | Rejected – "Invalid input..."            | Rejected       | Pass      |
| TC06         | 50         | Accepted – mark recorded                 | Accepted       | Pass      |



<img width="1037" alt="Screenshot 2025-05-20 at 02 45 39" src="https://github.com/user-attachments/assets/bc055d90-149d-4ad2-82ac-c4841e7d97bb" />

When studentMarks is left blank it will display solely the module/student, the marks don't need to be entered for the program to function


