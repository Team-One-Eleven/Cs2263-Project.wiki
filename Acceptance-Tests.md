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

