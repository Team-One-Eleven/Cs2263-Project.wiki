# System Description
ToDo List Manager.
Required to have the following capabilities.

## The System
The system tracks TASKS a user wishes to complete.

### TASK
#### Each TASK has:
* Priority (highest, high, medium, low (default))
* Title
* Description
* Due Date (default = today, set = optional)
* Set of labels
* Status: (default = incomplete) can be complete or overdue, but not both.
* List of optional subtasks, but subtasks are not allowed to have any subtask.
* Tasks are organized into LIST. 
* May belong to more than one LIST. 

#### For any task users should be able to:
* Add/remove a label from the task
* Add a subtask (if not already a subtask)
* If Overdue, it can be rescheduled
* Move to another list
* duplicate
* Mark as completed

Schedule the task for:
* a specific date
* the following day (tomorrow)
* the coming weekend
* one week later (from today)
* Remove the date completely

Set the priority to be one of the following:
* Highest
* High
* Medium
* Low


Completed tasks from a specific list are not normally shown but can be if requested by the user.
For tasks in the completed lists:
* Users should be able to move them back to their original list

For the overdue task list Users should be given the option to reschedule all tasks for:
* Today
* Tomorrow
* This weekend
* Next week
* A specific date
* No Date




### LIST
Each LIST has
* Title
* Description 
* Can have sublists, thus forming a tree structure.
* Further subdivided into sections.
* All lists come with a default section (which has no title)
* Items within a list can be moved between sections at the user's will.

A list can also be archived, and thus does not normally appear unless requested by the user.

### SECTION
Each additional section (beyond default) can have:
* Title
* Short description

When displaying lists, search results, overdue items, or today's items, completed items should not appear
List management should allow users to:
Add or remove a list except:
* Today
* Overdue
* Upcoming
* Completed

Select a list for display
Add a sublist or move a sublist from one list to another or to have no parent list


### USER
Lists belong to Users. 
Users have:
* A unique identifier
* First and last name
* Picture
* Short bio
* Email address (used for login)
* Password 
* Add comments to their list (e.g., as a reminder)


* Before using the system, users need to login. 
* For now, user information should be stored in a file called "./config/users.json". 
* special user called "admin" who has the capability to see a list of all users and to reset their password, but cannot see their individual lists.
* Additionally, the admin user does not have any lists of their own.

### SEARCH 
Users should be able to search for items in the application, the results should show items matching:
* tasks, subtasks, etc.
* sections of a list
* lists/projects, sublists/projects
* labels

Users should also be able to filter or sort a list by:
* labels (user-created tags associated with items)
* priority
* due date

### SETTINGS
The system should maintain a number of settings including the following:
* Base directory name for user information (i.e., "./data") relative to program directories. 
* Whether to log system information or not
* where to store that information
* Default number of items to show per page of a list display

When the program starts:
* Splash screen showing the logo with copyright information should be shown for 3-5 seconds before the main application screen is loaded
* The main screen should show the login or register screen

When the User logs out of the system:
* Their data is saved and the list manager is emptied and the screen returns to login/register

When the application is closed:
* If a user is logged in, they are first logged out
* The application exits

Whenever a list or task is changed:
* AUTOSAVE the information in the JSON data file for that user.
* User data saved in a folder called "./data" in a file called "<user_id>.json" where `<user_id>` is the user's identifier

Whenever a system setting is changed:
* AUTO SAVE the information in the JSON settings file
* System settings should be stored in "./config/config.json"





### Design Patterns:
Each implementation of the system will require (at a minimum) the following design patterns.

* Singleton: for the main class of your UI
* Command: for each command in your UI
* State: to maintain and control the state of your UI
* Visitor: to find labeled items during search
* MVC: for your UI
* Others: As you see fit during the design and implementation of your system
* Required Tools:
* The following is a list of tools that will be needed in order to implement your system, and which will be utilized throughout this project.

### Required Tools
* A Good Java IDE
* Java - as the language for implementation (JDK 13+)
* GitHub - for project management
* Git - Source Code Management
* GitFlow - repository management
* Gradle - Build and Dependency Management
* JavaFX - UI
* Gson - for JSON data serialization
* Checkstyle - to check your project's code style
* PMD - to check for coding issues
* SpotBugs - to check for coding issues
* Travis CI - to automate building in a fresh environment
* JUnit - for unit testing
* JPackage and JLink (part of JDK) - to construct installable components
* LucidCharts - for designing your system
* GitHub Wiki - for project design and documentation
* GitHub Pages - for the project page