### Meeting 1 ### 

Oct 8, 2019

Our application now opens two files, side by side from the command line. The diff algorithm works, and color codes changes. Including padding which is where dummy lines are added to a file to show the space where lines would be added if a new line from the other file is merged. The algorithm and main window instantiation and layout was a large task but now it is time to implement the functionality that makes this a merge tool.

The buttons/hotkeys/menu items all have the same functionality just in different locations for the user’s convenience.The main window needs other functionality as well to be a rich GUI that users are used to by today’s standards.

**New story**, the user can open the program without files, and open them via an “open file” button or hotkey. The files load as normal. The user can also skip to the lines that need merging with buttons, as well as undo the merges he may have done with the merge buttons in the display table. The user can also open new files and the previously view files will be cleared out.  The user can also save any merges he did to the files. 

**John**:
Undo/Redo buttons, diff skip buttons, file open functionality
**Saular**:
File input is not currently sanitized, implement file sanitization so non supported files do not crash the program. The status bar at the bottom of the window is not currently used, providing feedback to the user will help support a rich client experience. 
**Malcolm**:
File writing is a huge task and will require careful coding to make it run correctly, focus on that task as well as supporting the other team members when they need help working with your table QWidget.
**Henry**:
No dialog is available for us to prompt the user, we have no way to let them know if files are incompatable or other issues arrise. Please provide a general purpose pop up widget so we can send messages to the user when we need to. Also, hashing the input line by line will reduce the line size to compare as well as provide a fixed length input for comparison making the algorithm quicker. Please look into hashing the file input for the algorithm. 


Other possible tasks to take on if we get ahead:
support merging whole blocks of code
support selecting a line or lines and merging them

### Meeting 2 ### 

Oct 29, 2019

Malcolm and Henry meeting again on hash function that Henry implemented. Undo/Redo is hooked up but needs debugging, Malcolm will work on that this weekend. S
Some bugs discussed:
* Next/Prev diff causes erroneous highlighted (selection) of random text rather than selecting just the line it scrolled to
* Table smears when scrolled, Malcolm looking into it (this is a visual glitch, hard to describe)
* Algorithm takes quite a bit of time/file load times
* file saves does not work

Saular is finishing up status bar stuff. The following events need status messages.
* user hits any merge button, display “unsaved changes”, and display “changes saved” when save is executed.
* opening files
* ”’x’ differences found”
* ”file merging” 
* when buttons are hiden, display stattus message for a length of time.

Also, good popup boxes are already added. Maybe a few more
* unsaved changes popup

### Things discussed/accomplished
Malcolm fixed file write bugs, will do a pull soon. John has hide/show buttons done and is ready for pull. Saular has good idea for when user opens the program with no files. The user would get prompted with a custom file browser. Henry and Malcolm discussed hashing lines and the time advantages of possibly converting them to integers for faster comparison.

## For assignment 5
1. John User Views two files side by side. He skips around the files and does some merges via the buttons.
2. Malcolm  User attempts to save any changes with an open session and two valid files. 
3. Henry  User has a terminal open, and invokes the application. 
4. Saular User has session open, user runs “open file” from hotkey, or file dropdown.