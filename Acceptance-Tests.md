# New User Creation *RGSTR*

**GIVEN:** The program is started and no user is logged in
<br>**WHEN:** The user selects "New User"
<br>**THEN:** The program asks for the information of the new user

**GIVEN:** The user has input their registration information correctly (meeting standards for first name, last name, email and password)
<br>**WHEN:** The user selects "Register Account"
<br>**THEN:** The program registers the account and logs in the user

**GIVEN:** The user has input their registration information incorrectly
<br>**WHEN:** The user selects "Register Account"
<br>**THEN:** The program displays the appropriate error (Ints in name, invalid email format, password requirements not met, etc)

# Existing User Login *LOGIN*

**GIVEN:** The program is started and no user is logged in
<br>**WHEN:** The user inputs their email and password, and it is associated with an account
<br>**THEN:** The user is logged in and brought to the main page

**GIVEN:** The program is started and no user is logged in
<br>**WHEN:** The user inputs their email and password, and it is NOT associated with an account, or the login credentials are invalid.
<br>**THEN:** The user is given an error, stating invalid email and/or password

# Creating a New Task *NWTSK*

**GIVEN:** The user is logged in
<br>**WHEN:** The user selects "New Task"
<br>**THEN:** The program displays a prompt, asking for task information

**GIVEN:** A user has selected "New Task" and the prompt is open
<br>**WHEN:** The user puts in information which is formatted correctly (Contains a title and description)
<br>**THEN:** It is added to the tasks list

**GIVEN:** A user has selected "New Task" and the prompt is open
<br>**WHEN:** The user puts in information which is NOT formatted correctly (doesn't contain a title and description)
<br>**THEN:** An error is displayed, and the user can continue editing the task to fix the issue

# Editing a Task *EDTSK*

**GIVEN:** There is a task selected to edit
<br>**WHEN:** The user selects "Edit" on a task
<br>**THEN:** The program displays a prompt, allowing the user to change the task information

**GIVEN:** There is a task currently being edited
<br>**WHEN:** The user selects "Save", and the task formatting is correct
<br>**THEN:** The program saves the task and exits the prompt

**GIVEN:** There is a task currently being edited
<br>**WHEN:** The user selects "Save", and the task formatting is NOT correct
<br>**THEN:** The program displays an error, and allows the user to continue editing to fix the issue

**GIVEN:** There is a task currently being edited
<br>**WHEN:** The user selects "Discard"
<br>**THEN:** The changes (if any) are discarded and the user is returned to the main menu

# Completing a Task *CPTSK*

**GIVEN:** There is a task that is not currently completed
<br>**WHEN:** The user selects "Complete Task"
<br>**THEN:** The task is removed from all lists and added to the completed list

# Removing a Task *RMTSK*

**GIVEN:** There is a task to be removed, that is owned by the currently active user
<br>**WHEN:** The user selects the task, selects "Remove", and selects "I'm Sure".
<br>**THEN:** The task is removed from all lists

**GIVEN:** There is a task to be removed, that is owned by the currently active user
<br>**WHEN:** The user selects the task, selects "Remove", and selects "Return".
<br>**THEN:** The task remains unchanged and the user is returned to the task menu

# Creating a New Section *NWSCT*

**GIVEN:** There is a list selected
<br>**WHEN:** The user selects "New Section", and inputs the optional information correctly
<br>**THEN:** A new section is created with the given information

**GIVEN:** There is a list selected
<br>**WHEN:** The user selects "New Section", and does NOT input the optional information correctly
<br>**THEN:** An error is displayed (Title too long/invalid, description too long/invalid), and the user is allowed to continue changing the details or cancel

**GIVEN:** There is a list selected
<br>**WHEN:** The user selects "New Section", and inputs no additional information
<br>**THEN:** A new section is created, titled "Section n" with n being the number of current sections + 1.

# Edit a Section *EDSCT*

**GIVEN:** There is a section selected
<br>**WHEN:** The user modifies the section with valid information and selects "Save"
<br>**THEN:** The section is updated with the given information

**GIVEN:** There is a section selected
<br>**WHEN:** The user does NOT modify the section with valid information and selects "Save"
<br>**THEN:** An error is displayed (Title too long/invalid, description too long/invalid), and the user is allowed to continue changing the details or cancel

# Remove a Section *RMSCT*

**GIVEN:** There is a section selected
<br>**WHEN:** The user selects "Remove"
<br>**THEN:** The section is removed and all items in the section become part of that section's list

# Creating a New List *NWLST*

**GIVEN:** The user is within a list
<br>**WHEN:** The user selects "New List", and inputs a title and description which is correctly formatted
<br>**THEN:** The new list is added to the current list and the user is placed inside it

**GIVEN:** The user is within a list
<br>**WHEN:** The user selects "New List", and inputs a title and description which is NOT correctly formatted
<br>**THEN:** An error is displayed (Title too long/invalid, description too long/invalid), and the user is allowed to continue changing the details or cancel

# Editing a List *EDLST*

**GIVEN:** The user is within a list
<br>**WHEN:** The user selects "Edit Current List", and inputs a title and description which is correctly formatted
<br>**THEN:** The list is updated with the new information

**GIVEN:** The user is within a list
<br>**WHEN:** The user selects "Edit Current List", and inputs a title and description which is NOT correctly formatted
<br>**THEN:** An error is displayed (Title too long/invalid, description too long/invalid), and the user is allowed to continue changing the details or cancel

# Removing a List *RMLST*

**GIVEN:** The user is within a list
<br>**WHEN:** The user selects "Remove List"
<br>**THEN:** The list is removed and all items in the list move up to the parent list

# Search Items *SRCIT*

**GIVEN:** The user is logged in
<br>**WHEN:** The user types something in the search box
<br>**THEN:** The list view updates with relevant items that can be selected

**GIVEN:** The user is logged in
<br>**WHEN:** The user types something in the search box which contains invalid characters (non A-Z0-9, etc)
<br>**THEN:** The search fails and no items are displayed

# Change System Settings *CGSET*

**GIVEN:** The user is logged in
<br>**WHEN:** The user enters the settings menu, modifies a setting, and clicks save
<br>**THEN:** The settings are saved

**GIVEN:** The user is in the settings menu
<br>**WHEN:** The user modifes the data directory
<br>**THEN:** The modified directory is saved

**GIVEN:** The user is in the settings menu
<br>**WHEN:** The user modifes the data directory but the path is invalid
<br>**THEN:** An error message is displayed indicating an invalid directory has been input



# Program Exit *PREXIT*

**GIVEN:** The program is running
<br>**WHEN:** The user clicks the exit icon
<br>**THEN:** The program confirms the exit to the user and exits, if its not confirmed, the program remains running