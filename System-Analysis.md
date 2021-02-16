# USE CASES

## Use Case Diagram
![Use Case Diagram]("images/Use Case Diagram.png" "Use Case Diagram")

## Use Case Charts

|   | Rule Number | Rule                                                                                                                                                                                                                                                                                                                     |
|---|:-----------:|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|   | Rule 1      | A task must have: A title, a description, a priority, and list(s) it belongs to. <br>A task can optionally have: A date, label(s), and subtasks.<br>A task can be: Edited, removed, moved to another list or section, duplicated, and completed.                                                                         |
|   | Rule 2      | A task can be complete or overdue, but not both. If overdue, it can be rescheduled.                                                                                                                                                                                                                                      |
|   | Rule 3      | Tasks can have subtasks, but the task must not have a parent task (aka. be itself a subtask).                                                                                                                                                                                                                            |
|   | Rule 4      | The default list is the parent to all lists and has no title or description. <br>All lists must have: A title, and a description.<br>Lists can optionally have: Tasks, sections, and sublists.<br>Lists can be: Archived, moved to another list or the default list, and filtered/sorted by: labels, priority, due date. |
|   | Rule 5      | Completed items are added to a completed list. These are only visible in the completed list. Completed items can be added back to their original list.                                                                                                                                                                   |
|   | Rule 6      | Search results should display: tasks, subtasks, sections, lists, sublists, labels.                                                                                                                                                                                                                                       |
|   | Rule 7      | Task can be scheduled for: A specific date, tomorrow, the coming weekend, next week from today, or have no date.                                                                                                                                                                                                         |
|   | Rule 8      | Tasks can have a priority of: highest, high, medium, or low.      

|   |              New User Creation *RGSTR*             |                                                                                                                                                                                              |
|---|:-------------------------------------------------:|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|   | **New User**                                         | **Program**                                                                                                                                                                                      |
|   | From the Login Screen, the user selects "Register". |                                                                                                                                                                                              |
|   |                                                   | The program displays a prompt, asking for the user's  first name, last name, email, and password.                                                                                             |
|   | The user inputs this information                  |                                                                                                                                                                                              |
|   |                                                   | The program notifies the user if the first name, last name, email and password are incorrectly formatted. If they are, an error message is displayed. If not, the account is created. The user is then logged in and brought to the main page. |


|   |            Existing User Login *LOGIN*          |                                                                                                                                                                            |
|---|:----------------------------------------------:|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|   | **Existing User**                                           | **Program**                                                                                                                                                                    |
|   | From the Login Screen, the user selects "Login". |                                                                                                                                                                            |
|   |                                                | The program displays a prompt, asking for the user's email and password.                                                                                                   |
|   | The user inputs this information.              |                                                                                                                                                                            |
|   |                                                | The program displays an error if the email is not associated with an account or the password is invalid. If not, the user is then logged in and brought to the main page. |

|   |     Creating a New Task *NWTSK*    |                                                                                                                                  |
|---|:--------------------------------:|----------------------------------------------------------------------------------------------------------------------------------|
|   | **Active User**                  | **Program**                                                                                                                      |
|   | The user clicks "New Task".       |                                                                                                                                  |
|   |                                  | The program displays a prompt, asking the user for information regarding the task, following Rule 1, Rule 3, Rule 7, and Rule 8. |
|   | The user inputs this information. |                                                                                                                                  |
|   |                                  | The task is added and the prompt is closed.                                                                                      |

|   |                                Editing a Task *EDTSK*                               |                                                                                                                                                                                                                        |
|---|:---------------------------------------------------------------------------------:|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|   | **Active User**                                                                          | **Program**                                                                                                                                                                                                            |
|   | The user selects a task from the currently active list.                            |                                                                                                                                                                                                                        |
|   |                                                                                   | The program displays a prompt, showing the details of the task.                                                                                                                                                        |
|   | The user selects "Edit".                                                           |                                                                                                                                                                                                                        |
|   |                                                                                   | The Prompt is refreshed, allowing the user to change the details of the task as per Rule 1, Rule 3, Rule 7 and Rule 8.                                                                                                 |
|   | The user, upon completing the necessary edits, selects either "Save" or "Discard". |                                                                                                                                                                                                                        |
|   |                                                                                   | If "Save" is selected, the changed are saved and the user returns to the original prompt of the task. <br>If "Discard" is selected, the changes are discarded and the user returns to the original prompt of the task. |

|   |                 Completing a Task *CPTSK*                |                                                                                                           |
|---|:------------------------------------------------------:|-----------------------------------------------------------------------------------------------------------|
|   | **Active User**                                               | **Program**                                                                                               |
|   | The user selects a task from the currently active list. |                                                                                                           |
|   |                                                        | The program displays a prompt, showing the details of the task.                                           |
|   | The user selects "Complete Task".                       |                                                                                                           |
|   |                                                        | The task is added to the list of completed tasks as per Rule 5, and removed from all other lists. The prompt is closed. |

|   |                  Removing a Task *RMTSK*                 |                                                                                                                                                       |
|---|:------------------------------------------------------:|-------------------------------------------------------------------------------------------------------------------------------------------------------|
|   | **Active User**                                               | **Program**                                                                                                                                           |
|   | The user selects a task from the currently active list.|                                                                                                                                                       |
|   |                                                        | The program displays a prompt, showing the details of the task.                                                                                       |
|   | The user selects "Remove".                              |                                                                                                                                                       |
|   |                                                        | A confirmation dialog appears, ensuring the user wants remove the task.                                                                               |
|   | The user selects "I'm Sure" or "Return".                |                                                                                                                                                       |
|   |                                                        | If "I'm Sure" is selected, the task is removed, and the task dialog box is closed. <br>If "Discard" is selected, the user returns to the task prompt. |

|   |         Creating a New Section *NWSCT*        |                                                                                                                                                                                                                                     |
|---|:-------------------------------------------:|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|   | **Active User**                             | **Program**                                                                                                                                                                                                                         |
|   | The user clicks "New Section".               |                                                                                                                                                                                                                                     |
|   |                                             | The program displays a prompt, asking the user for and optional title and description of the section. If no title is given the section is given a generic name such as "Section n" with n being the number of current sections + 1. |
|   | The user optionally inputs this information |                                                                                                                                                                                                                                     |
|   |                                             | The section is added to the currently active list and the prompt is closed.                                                                                                                                                         |

|   |                         Edit a Section *EDSCT*                         |                                                                                 |
|---|:--------------------------------------------------------------------:|---------------------------------------------------------------------------------|
|   | **Active User**                                                      | **Program**                                                                     |
|   | The user selects a section from the list.                             |                                                                                 |
|   |                                                                      | The program displays a prompt, showing the name and description of the section. |
|   | The user selects the "Edit" button.                                   |                                                                                 |
|   |                                                                      | The prompt refreshes, displaying the details as editable text boxes.            |
|   | The user makes the necessary changes and selects "Save" or "Discard". |                                                                                 |
|   |                                                                      | The program returns to the uneditable details of the section.                   |

|   |          Remove a Section *RMSCT*          |                                                                                                                                                       |
|---|:----------------------------------------:|-------------------------------------------------------------------------------------------------------------------------------------------------------|
|   | **Active User**                          | **Program**                                                                                                                                           |
|   | The user selects a section from the list. |                                                                                                                                                       |
|   |                                          | The program displays a prompt, showing the name and description of the section.                                                                       |
|   | The user selects the "Remove" button.     |                                                                                                                                                       |
|   |                                          | A confirmation prompt is displayed. If confirmed, the section is removed. All tasks within the section<br>become part of the list the section was in. |

|   |      Creating a New List *NWLST*     |                                                                                                                              |
|---|:----------------------------------:|------------------------------------------------------------------------------------------------------------------------------|
|   | **Active User**                    | **Program**                                                                                                                  |
|   | The user clicks "New List".         |                                                                                                                              |
|   |                                    | The program displays a prompt, asking for a title and description.                                                            |
|   | The user inputs the necessary data. |                                                                                                                              |
|   |                                    | The program ensures there is a title and description as per Rule 4. If so, the list is created in the currently active list. |

|   |         Editing a List *EDLST*        |                                                                                                        |
|---|:-----------------------------------:|--------------------------------------------------------------------------------------------------------|
|   | **Active User**                     | **Program**                                                                                            |
|   | The user clicks "Edit Current List". |                                                                                                        |
|   |                                     | The program displays a prompt, the current title and description are displayed and can be edited.      |
|   | The user inputs the necessary data.  |                                                                                                        |
|   |                                     | The program ensures there is a title and description as per Rule 4. If so, the list changes are saved. |

|   |          Removing a List *RMLST*         |                                                                                                                                                                                                                                            |
|---|:-------------------------------------:|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|   | **Active User**                       | **Program**                                                                                                                                                                                                                                |
|   | The user clicks "Remove Current List". |                                                                                                                                                                                                                                            |
|   |                                       | The program displays a prompt, making the user aware that deleting the list will remove all the contents of the list.<br>If the prompt is confirmed, the list is removed and the active list is changed to the parent of the deleted list. |

|   |                Search Items SRCIT                |                                                                                 |
|---|:------------------------------------------------:|---------------------------------------------------------------------------------|
|   | **Active User**                                  | **Program**                                                                     |
|   | The user types something in the search box       |                                                                                 |
|   |                                                  | The program begins filtering the item display to show items matching the search |
|   | The user can select an item or modify the search |                                                                                 |

|   |                    Change System Settings *CGSET*                    |                                                                                                                                                                                                                                                                              |
|---|:------------------------------------------------------------------:|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|   | **Active User**                                                    | **Program**                                                                                                                                                                                                                                                                  |
|   | The user clicks the settings icon.                                  |                                                                                                                                                                                                                                                                              |
|   |                                                                    | The program displays a prompt, showing the current directory of the user information and a button to change the directory.<br>It also displays a togglable button for choosing to log system data. An option for displaying 10, 15, or 20 tasks per page is also displayed.  |
|   | The user changes the settings as necessary, then closes the dialog. |                                                                                                                                                                                                                                                                              |
|   |                                                                    | The program saves the state of the settings upon being closed, and refreshes the UI to reflect the changes if necessary.                                                                                                                                                     |

|   |      Program Exit *PREXIT*      |                                                                                                                               |
|---|:-----------------------------:|-------------------------------------------------------------------------------------------------------------------------------|
|   | **Active User**               | **Program**                                                                                                                   |
|   | The user clicks the exit icon. |                                                                                                                               |
|   |                               | The program displays a prompt, ensuring the user wants to exit. If confirmed, the program logs the user out, and terminates.  |

