Primary goal: Open the main window, and open the files the user specified in the command line. The user should be able to scroll and view the files side by side. 

Stories to be added: Open Two Files Story

https://github.com/WSU-4110/PyMerge/wiki/Open-Two-Files-Story

Estimated team capacity:
64 hours till end of sprint.

Story tasks:

1 CREATE GUI

1a. Create main window class

1b. Create create menu items (file, edit, view ect)

1c. Create buttons (merge left/right, next/previous change, open file left/right.

1d. Create table to display the files line by line

1e. Finish PyMerge.py, to allow team to invoke the whole program via command line with/without arguments.

1f. Implement fileIO.py to call the correct algorithm object to generate the changeSet objects.

2 IMPLEMENT “longest common subsequence” (LCS) ALGORITHM

2a. Research LCS algorithm

2b. Define the data structure to hold the changes in changeSet class

2c. Define a “compare line” helper function in algorithm class, to compare two lines, it returns “changed” or “differet” enums. 

2d. Implement LCS algorithm or similar, to compare each line, storing the output in changeSet class data structure


NOTES
The changeSet class has been defined, it will be accessed view the “access” method by the GUI team. We will provide a line number, and receive the following: return value: an enum giving us error codes, oChangeType: the enum telling us if it was changed/added, and oData: a string with the code at that line in the code.

The algorithm class has been defined, it will be called by the backend team when we pass them the files and will run the generateChangeSets method. It will receive fileA object, and fileB object. Output will be ochanngeSetA, and ochangeSetB.

Our GUI will display the files side by side in a single table, making them scroll together correctly and be one encapsulated element for ease of use. Merge buttons will do the obvious respectively. 