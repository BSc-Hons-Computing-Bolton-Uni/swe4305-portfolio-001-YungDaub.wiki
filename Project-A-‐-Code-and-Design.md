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

The each of these options will call on the corresponding functions created for each menu option. 

