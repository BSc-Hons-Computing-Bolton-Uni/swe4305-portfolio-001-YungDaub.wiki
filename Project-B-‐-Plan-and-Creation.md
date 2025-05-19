
<img width="436" alt="Screenshot 2025-05-19 at 11 36 09" src="https://github.com/user-attachments/assets/6197a3c8-4731-40d6-84c0-a1e4baea77e3" />
For the first part of this project I just started out by making the files for the classes and the main, I did this so that the code is clean and compact and I'm able to get to anywhere I need to within the code easily, it is located next to project B
I defined 4 classes and then the main 

<img width="191" alt="Screenshot 2025-05-18 at 17 18 19" src="https://github.com/user-attachments/assets/62f177fb-65ba-49a4-be67-245ed68064e8" />


I also did this because it makes it a lot simpler to work at any point in the code I want at basically any point I want to, it also makes it easier to start.

For the documentation in this coding process it will likely be laid out class by class, then followed by the main and then a compilation of the final program compiled and ran demonstrating full seamless functionality. 


# **Student**

The class I began with was the student class. The overall goal of this class is to have the program instantiate and store the user information in the system once theyre prompted to enter it by the system. 

<img width="438" alt="Screenshot 2025-05-18 at 17 26 42" src="https://github.com/user-attachments/assets/028caf0d-85f1-48a8-a611-966089dc96c0" />

The first thing I did was declared student as a class. I then included a simple constructor which will recognise the student by their name and their ID and store the attributes entered (ID and Name).

<img width="604" alt="Screenshot 2025-05-18 at 17 33 18" src="https://github.com/user-attachments/assets/769622d3-e5d8-40bf-bbb5-d7eade64de22" />

I included getters and setter methods for the students name to return and set the student name, I used just a getter for the ID as it doesn't need to be set . It also encapsulates studentID to prevent it from being changed in any way.

<img width="495" alt="Screenshot 2025-05-18 at 17 40 35" src="https://github.com/user-attachments/assets/ffb1416e-7d9c-4dd4-bd75-449c81b62443" />

This is followed up by another method toString() this ensures whatever the user enters it will be logged in a readable format (string)

My student class contains 

**Attributes : name,studentID**
**Methods : GetStudentID(), GetName(), SetName(),ToString()**

# **Module**

<img width="222" alt="Screenshot 2025-05-18 at 17 51 49" src="https://github.com/user-attachments/assets/135f1f45-3ca9-4333-aa02-32bbab545152" />

the imports here are the hashing and mapping, this is because I am going to use a map to track the module marks. The hashing ensures the variables that are paired will match up (The marks and the module code)

<img width="532" alt="Screenshot 2025-05-18 at 23 36 31" src="https://github.com/user-attachments/assets/cfa8b548-9525-47ee-a75e-e3e1d288cd9c" />

this snippet are the unique identifiers for the module code and module name.

The lines for the hash command are empty in the screenshot but when the code is added to it'll then be functional to link the Student IDS to the Module marks


<img width="484" alt="Screenshot 2025-05-18 at 23 47 39" src="https://github.com/user-attachments/assets/cd9ca339-cf31-4ec9-9169-1f39896965a7" />

I added in some getters to return the marks based on the student ID
the use case in the module class above will allow for the data to be easily transferred between classes.

<img width="643" alt="Screenshot 2025-05-19 at 00 15 08" src="https://github.com/user-attachments/assets/4e76c057-23bb-4196-8da8-2f1bd0986125" />

I added the toString for better usability.

# **StudentPerformance**


<img width="649" alt="Screenshot 2025-05-19 at 00 28 18" src="https://github.com/user-attachments/assets/6ce015b6-9f3d-4e42-8043-f5dae0edea43" />

The StudentPerformance class is going to act as a manager for all the data 
Private List <Student> acts as a data structure for Student
Private List <Module> acts as a data structure for Module

There are methods for adding Student (addStudent)
and modules (addModule)

findStudent(String student id) will find the student based on their ID
findModule (String moduleCode) will find modules based on their code

The getter methods 
getStudents() and getModules() will allow other classes to find the list of students and modules


<img width="537" alt="Screenshot 2025-05-19 at 09 45 48" src="https://github.com/user-attachments/assets/4990d3bf-0d9d-45e0-821c-9c2ba8e42c88" />

The two getter methods at the end of the class return the full list for students and modules

# **GradeCalculator**

<img width="505" alt="Screenshot 2025-05-19 at 10 23 07" src="https://github.com/user-attachments/assets/3b2b0e3c-b539-4e18-8a79-fc8febaeb41e" />

This class contains logic for the calculator which is going to be used to calculate the grade based on the students module marks
it uses if else statements to classify which marks return which grades and their classificications, this is a relatively small and simple class.

The important part of this class is the error handling ensuring that there validation for every input including invalid inputs, I had to add this in afterwards as I faced a challenge when originally trying to do it as it would not work

it will throw an error at the user that their input is not between 0-100 therefore an invalid mark

<img width="629" alt="Screenshot 2025-05-19 at 11 19 45" src="https://github.com/user-attachments/assets/c5105b7b-df86-467b-8b5f-e3f529d652b8" />

# **Main**

The main class is going to have the code for the entire menu, this is the UI the user is going to see when the program is ran, the classes work behind the scenes through commands and code in the main class.
<img width="889" alt="Screenshot 2025-05-19 at 11 21 08" src="https://github.com/user-attachments/assets/085c5c7b-dde8-4504-9226-fd2f89d812c6" />

I Implemented a the menu as a driven while loop which will only be exited out when the condition of the user inputting  "6" is met. It uses scanner to take the user input to which it will call on different classes depending on which option is entered. 

There is a switch case statement for each menu option linking it back to the corresponding class.
if anything other than numbers are entered they will be met with an invalid option

# **addStudent()**
<img width="436" alt="Screenshot 2025-05-19 at 11 36 09" src="https://github.com/user-attachments/assets/14c5ea2a-f655-4283-9fc6-cc677ebbab2b" />

The first menu option is adding the student, I have created this as a function in main which will use scanner prompt the user to enter their student details which will then be stored in the private student class

# **addModule()**

<img width="413" alt="Screenshot 2025-05-19 at 13 29 03" src="https://github.com/user-attachments/assets/f475b657-75d7-4d76-bc3c-ad836ff111eb" />

The code for Module is more or less the same thing but storing inside of the module class, th module name and the module code are prompted to the user and then stored to the class.

# **enterMark**

<img width="493" alt="Screenshot 2025-05-19 at 13 31 30" src="https://github.com/user-attachments/assets/e33eb46c-861f-484f-b841-faf123f579a6" />

The enterMark() function uses the GradeCalculator class to read the users input through the scanner and uses the getter within the class to take the mark from the user. It also prompts the user for their module code so it knows which module to assign the data to. Once this is entered, the program will tell the user their mark was entered successfully.

# **viewGrades()**
<img width="777" alt="Screenshot 2025-05-19 at 13 47 24" src="https://github.com/user-attachments/assets/d77af485-209a-4da8-a267-7b2f6f1c82f6" />

the viewGrades() function is designed to show all of the student marks across all modules. it loops through all the students looking for the entered one. There is a nested loop to go through each module in the system. If the student has a mark stored in that module the program will proceed and print.

# **viewModuleStats**

this method iterates over all, collecting all the marks and calculates the mean, minimum and maximum marks, and the grade distribution. If there is no marks for the module it will output a message and skip. It adds each mark to the total