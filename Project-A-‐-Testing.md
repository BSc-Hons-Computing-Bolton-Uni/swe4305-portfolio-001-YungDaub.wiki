Here there will be a labelled set of photos of each function call running and being tested for errors, aswell as inputs  following a full video which demonstrates the program running start to finish for each different function

addSong()
The first function to test is adding songs to the already existing list. The main points of care are. 

the song title can contain both strings and integers, 
handling in case of the song which is attempting to be added being the same song which is already in the list
the song is actually successfully added to the list 
multiple songs can be added
the user leaving The input box blank 

**Adding a song to the list**
As we can see we are prompted to add the main 3 attributes to store into the list of songs, when entered the console outputs the song has been stored successfully, now to check the song is actually apparent on the list after being added as the most recent entry, I used this song as it is both strings and integers in the song title and artist name, the console can read it completely okay.

<img width="387" alt="Screenshot 2025-05-16 at 14 10 53" src="https://github.com/user-attachments/assets/b16f8002-ebe0-4e55-8642-6041e79f59ec" />

And here at the bottom of the list we can see the song has been successfully added
<img width="668" alt="Screenshot 2025-05-16 at 14 11 14" src="https://github.com/user-attachments/assets/88e794a0-2a3b-4bbb-adcf-e26c36b161d4" />

Additionally, if we add a couple more songs to test the array list can store up to several entries, they are also correctly recorded 
<img width="518" alt="Screenshot 2025-05-16 at 14 21 17" src="https://github.com/user-attachments/assets/80b308a6-ff5c-4416-a3cf-a16e2bc1e5fa" />



If the input for Song title or Artist are left blank
The console will not accept blank inputs and will take the user back to the beginning of the menu again if a blank input is detected in both the Song title and Artist name options

<img width="389" alt="Screenshot 2025-05-16 at 14 15 59" src="https://github.com/user-attachments/assets/18faeb35-b0e1-4c1e-9a7b-f8b3bbfb7264" />

<img width="393" alt="Screenshot 2025-05-16 at 14 16 28" src="https://github.com/user-attachments/assets/de3ded49-40d0-480a-82f8-7a920ee001f1" />

Duplicate songs

I added this to avoid a song being added twice so nows to check that it will actually check against the songs already named in the list and not allow the same song to be added twice

The user is simply returned to the menu and told the song is already in the list.
<img width="379" alt="Screenshot 2025-05-16 at 14 23 34" src="https://github.com/user-attachments/assets/7489828a-1903-4bab-991c-e10c565af07d" />

If the play count value is invalid. (Negative number/ float)

if a decimal (float) is entered the user will be told it is invalid and sent back to the menu where they can then enter the value correctly 
<img width="362" alt="Screenshot 2025-05-16 at 14 24 59" src="https://github.com/user-attachments/assets/9aa37676-f75d-4d72-9adb-5d2bc89e170b" />

If a negative number is entered the user will be told the value cannot be a negative number 
<img width="267" alt="Screenshot 2025-05-16 at 14 25 31" src="https://github.com/user-attachments/assets/fe51b618-6f8b-48b0-939c-95d4a70658da" />


**Removing Songs**

To test the songs can be removed successfully the main testing points will be 

Checking a song can be removed successfully
There is error handling for if an incorrect song title is entered
Empty input

Song Removal

So all we need for the song removal is the title, this is for simpler time instead of having to remember all 3 attributes, the song is sufficient to remove it from the list

When the name is entered the console will check the name against the songs in the list and when a match is found it will successfully remove the song 

<img width="386" alt="Screenshot 2025-05-16 at 14 33 17" src="https://github.com/user-attachments/assets/a97f9668-f8bc-4930-a5e5-eafba4571c1e" />

And now five degrees is gone from the list

<img width="908" alt="Screenshot 2025-05-16 at 14 40 55" src="https://github.com/user-attachments/assets/da56cb07-0652-47ed-926b-8f6174b730e7" />



Removing a song with a title that doesn't exist.

When the user enters a song title that doesn't exist the console will once again send them back to the menu with the message "song not found"

<img width="440" alt="Screenshot 2025-05-16 at 20 44 12" src="https://github.com/user-attachments/assets/60891e3c-e450-4673-9d52-f741f8624510" />


When the user input is empty

When the user input is empty it is the same as when the add song field is left empty, it loops and tells the user it cannot be empty 
<img width="417" alt="Screenshot 2025-05-16 at 20 47 21" src="https://github.com/user-attachments/assets/d938b269-30e6-4cbc-a9f0-b9ef1bda968c" />



**Listing All Songs**

The key testing on this function are

list songs when the list has songs in it
output message when there is no songs in the list 

List songs when the list has songs in 
as we can see there is a list which has songs in it therefore it is doing what its supposed to 

<img width="692" alt="Screenshot 2025-05-16 at 20 53 05" src="https://github.com/user-attachments/assets/9a7988af-824a-427c-989b-5e982affe2d6" />

When the list is empty 

a simple message is outputted when there are no songs in the list to the user.

<img width="409" alt="Screenshot 2025-05-16 at 20 55 47" src="https://github.com/user-attachments/assets/899bdba7-3bf4-443b-9efa-9fbb96748626" />

**Songs by play count**

Testing filtering songs by their play counts.
The main points of testing are.

Correct filtering by the play count
Error handling for negative play count entries


The following screenshot shows what happens when a valid input is inputted. The songs which meet the criteria are displayed

<img width="595" alt="Screenshot 2025-05-16 at 21 00 59" src="https://github.com/user-attachments/assets/8b1adc26-1d73-4b16-9c92-701069ec6d01" />


When an negative number is inputted, the same error message when adding a song play count, the 
<img width="400" alt="Screenshot 2025-05-16 at 21 02 41" src="https://github.com/user-attachments/assets/749cc235-c218-4833-9139-5307a41819f0" />


I have tried to test all of the cases I can imagine the user may input things into the system. 