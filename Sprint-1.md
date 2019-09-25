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

2 IMPLEMENT “longest common subsequence” (LCS) ALGORITHM

2a. Research LCS algorithm

2b. Define the data structure to hold the changes in changeSet class

2c. Define a “compare line” helper function in algorithm class, to compare two lines, it returns “changed” or “differet” enums. 

2d. Implement LCS algorithm or similar, to compare each line, storing the output in changeSet class data structure