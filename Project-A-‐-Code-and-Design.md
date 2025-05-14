Code and design of project A - Music Streaming App
<img width="198" alt="Screenshot 2025-04-28 at 11 13 48" src="https://github.com/user-attachments/assets/badc79bd-1c36-42b9-85e3-2620cd2736d1" />

Firstly I defined a class for song, as we know songs will have to be added, removed, and there also will be a base amount of songs with the attributes of play count, artist, and title.

These are all defined within the Song class

<img width="477" alt="Screenshot 2025-04-28 at 11 25 26" src="https://github.com/user-attachments/assets/7ac8f7c5-d1e5-477f-b4d9-b726132f4956" />

this refers to the object song and defines it with its attributes 

<img width="487" alt="Screenshot 2025-05-12 at 09 47 16" src="https://github.com/user-attachments/assets/45e37916-ffb2-475f-b0b8-dcdded281da6" />

Here there are getters and setters for the song a play count, I did previously add one in for artists however later functions override it therefore I removed it for cleaner and more efficient code. Essentially this will take the users inputs and store them as strings/integers in the system 

<img width="90" alt="Screenshot 2025-05-12 at 09 54 37" src="https://github.com/user-attachments/assets/6d986777-2377-45d3-8655-ac55b6e5401b" />

the purpose of adding an override here is as mentioned it was placed in for getting the songs artists and title, it overrides the parent class to take the users input 

<img width="779" alt="Screenshot 2025-05-12 at 10 03 34" src="https://github.com/user-attachments/assets/866b293c-bdad-4294-91e8-7f165a19c453" />

This will return the user input to the system and store them within the system setup 

<img width="635" alt="Screenshot 2025-05-12 at 10 24 53" src="https://github.com/user-attachments/assets/ff721b59-9064-4419-a8f6-4538e9086ac3" />

Ive created a class called MusicApp. This contains an array which will contain the default songs which the program will be launched with, it will then allow for the user to add remove or view songs.


<img width="765" alt="Screenshot 2025-05-12 at 10 32 42" src="https://github.com/user-attachments/assets/1b383cfc-a76c-4630-9d99-0af8dc2f1b0a" />

Songlist.add is used to add the default songs of rhone the program launches, as it is within the array I will now just paste the song name, the artists,  and play counts (in that order) and it will store each of them, they're static therefore they won't change

<img width="868" alt="Screenshot 2025-05-13 at 13 38 11" src="https://github.com/user-attachments/assets/9ac64ed7-99da-4266-93ba-f893773972ea" />

this is a do while loop which will present users with all 5 menu options. It will continue to loop as long as the option selected is not 5, option 5 will exit the menu as it is checked and as long s the condition is not equal to 5 it won't exit.  I've chosen to use this as it is easier to navigate rather than having to go back to the main menu every time you want to navigate. There is a case statement within the do while loop linking to each of the options on the menu

The each of these options will call on the corresponding functions created for each menu option. I have done it in this format to make it easier to test each of the menu options and diagnose any problems if they arise.  
(included further into this section)

1. Add song
<img width="420" alt="Screenshot 2025-05-13 at 13 56 14" src="https://github.com/user-attachments/assets/cb2478a7-b56d-4601-8d96-57c7bf81f4c1" />

The first function defined is addSong, once this user types "1" the console will ask the user the name of the song, it will then ask the name of the artist, and the play count. When entered it will add the name, artist, and play count into the array so when it displays all the songs the users entry will be there too.

2. Remove song
<img width="502" alt="Screenshot 2025-05-13 at 14 09 17" src="https://github.com/user-attachments/assets/a2d18175-6f66-4403-87da-f058374a5a8d" />

The second function is removeSong. The user will be prompted similarly to enter the name of the song they wish to remove. it uses the scanner to read the user input as a string, if no match is found then a message will be outputted to the user telling them that their song can't be found 

I've used an iterator so that songs can be safely removed without actually affecting the code in the next instance that its ran. 

it will loop through the song list to find a match and then output to the user that their song had been removed successfully and it will not show up next time the list of songs is viewed through the third function 


3.listSongs

<img width="521" alt="Screenshot 2025-05-13 at 14 46 38" src="https://github.com/user-attachments/assets/d6dd4e14-c357-4421-8e4a-6b5ba31c5087" />

the third function will use an if else statement to validate whether there are songs in the list to display, if not the if will catch this and print "no songs in the list". Otherwise, the for loop will go through the songs displaying each one.

4. listSongsOverPlays
<img width="642" alt="Screenshot 2025-05-13 at 14 52 01" src="https://github.com/user-attachments/assets/9d374d17-36ff-41b4-8214-1441551f5d50" />

The console will prompt the user to enter the songs which they want to see based on play count, when the number is entered the scanner will take the integer, the play count is stored as an integer.

then through a for loop the console will check the getter for play count will put the user input and loop through only the songs where the minimum play count is more than the stored integer.

5. Exit

<img width="194" alt="Screenshot 2025-05-14 at 13 24 51" src="https://github.com/user-attachments/assets/57e5b6de-52f6-4bf5-af85-1f2c111fc633" />

Exit is not a function however it is the fifth option of the menu. Exit is the condition that the do while loop will look for to end the program. The line in question is in the screenshot, if the user input is read as "5" the program will end. If not it will continue to loop to allow for the user to navigate the menu

Error Handling

I had to revisit sections of this code as I noticed I hadn't added correct error handling for each section and menu option. The following will be a section explaining how the program will handle inputs that are not expected or valid.

Try Catch for menu inputs 
<img width="626" alt="Screenshot 2025-05-14 at 13 34 07" src="https://github.com/user-attachments/assets/8c5b2e07-e05d-4c12-b7e4-7e7e85371280" />

This try catch is placed to handle non integer inputs to the menu. Previously the error handling within this section could handle strictly integers but this try catch enables it to catch any input that isn't an integer and therefore output an error message whilst still looping the program 

Try Catch for addSong() and removeSong()
<img width="624" alt="Screenshot 2025-05-14 at 13 32 37" src="https://github.com/user-attachments/assets/bc5976b4-fdf2-4f0f-9925-b67f5981c3d3" />

here the try catch will ensure the play count entered is above 0, if it is not it will output the message the play count can't be negative, I left 0 as a valid input in the off chance that a song has no plays yet. This is also featured in removeSong()
the second part will make sure the play count it actually an integer as it can't be a string/float 

Artist and Song name being left empty 
<img width="624" alt="Screenshot 2025-05-14 at 13 51 41" src="https://github.com/user-attachments/assets/8d083461-22ae-4370-9390-0f7a41f0fa0c" />

The if statement included within the loop in addSong() utilises the isEmpty command to return the message that the input cannot be left blank. As it is inside the loop it will prompt the user again to enter the name of the song/artist, I did them both in one section as it was easy to see and debug if needs be. 


Avoiding duplication 
<img width="565" alt="Screenshot 2025-05-14 at 14 04 55" src="https://github.com/user-attachments/assets/460e314b-d4cb-432b-99eb-75b34fc8bede" />

This avoids duplication of the same song being added twice in addSong()





