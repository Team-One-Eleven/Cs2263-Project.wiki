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