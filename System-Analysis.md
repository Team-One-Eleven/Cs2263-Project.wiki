# USE CASES

## Use Case Diagram
![test image](images/test.png "Test Image")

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
|   | From the Login Screen, the user selects register. |                                                                                                                                                                                              |
|   |                                                   | The program displays a prompt, asking for the user's  first name, last name, email, and password.                                                                                             |
|   | The user inputs this information                  |                                                                                                                                                                                              |
|   |                                                   | The program notifies the user if the first name, last name, email and password are incorrectly formatted. If they are, an error message is displayed. If not, the account is created. The user is then logged in and brought to the main page. |


|   |            Existing User Login *LOGIN*          |                                                                                                                                                                            |
|---|:----------------------------------------------:|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|   | **Existing User**                                           | **Program**                                                                                                                                                                    |
|   | From the Login Screen, the user selects login. |                                                                                                                                                                            |
|   |                                                | The program displays a prompt, asking for the user's email and password.                                                                                                   |
|   | The user inputs this information.              |                                                                                                                                                                            |
|   |                                                | The program displays an error if the email is not associated with an account or the password is invalid. If not, the user is then logged in and brought to the main page. |

|   |     Creating a New Task *NWTSK*    |                                                                                                                                  |
|---|:--------------------------------:|----------------------------------------------------------------------------------------------------------------------------------|
|   | **Active User**                  | **Program**                                                                                                                      |
|   | The user clicks "New Task"       |                                                                                                                                  |
|   |                                  | The program displays a prompt, asking the user for information regarding the task, following Rule 1, Rule 3, Rule 7, and Rule 8. |
|   | The user inputs this information |                                                                                                                                  |
|   |                                  | The task is added and the prompt is closed.                                                                                      |

|   |                                Editing a Task *EDTSK*                               |                                                                                                                                                                                                                        |
|---|:---------------------------------------------------------------------------------:|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|   | **User**                                                                          | **Program**                                                                                                                                                                                                            |
|   | The user selects a task from the currently active list                            |                                                                                                                                                                                                                        |
|   |                                                                                   | The program displays a prompt, showing the details of the task.                                                                                                                                                        |
|   | The user selects "Edit"                                                           |                                                                                                                                                                                                                        |
|   |                                                                                   | The Prompt is refreshed, allowing the user to change the details of the task as per Rule 1, Rule 3, Rule 7 and Rule 8.                                                                                                 |
|   | The user, upon completing the necessary edits, selects either "Save" or "Discard" |                                                                                                                                                                                                                        |
|   |                                                                                   | If "Save" is selected, the changed are saved and the user returns to the original prompt of the task. <br>If "Discard" is selected, the changes are discarded and the user returns to the original prompt of the task. |

|   |                 Completing a Task *CPTSK*                |                                                                                                           |
|---|:------------------------------------------------------:|-----------------------------------------------------------------------------------------------------------|
|   | **User**                                               | **Program**                                                                                               |
|   | The user selects a task from the currently active list |                                                                                                           |
|   |                                                        | The program displays a prompt, showing the details of the task.                                           |
|   | The user selects "Complete Task"                       |                                                                                                           |
|   |                                                        | The task is added to the list of completed tasks, and removed from all other lists. The prompt is closed. |

|   |                  Removing a Task *RMTSK*                 |                                                                                                                                                       |
|---|:------------------------------------------------------:|-------------------------------------------------------------------------------------------------------------------------------------------------------|
|   | **User**                                               | **Program**                                                                                                                                           |
|   | The user selects a task from the currently active list |                                                                                                                                                       |
|   |                                                        | The program displays a prompt, showing the details of the task.                                                                                       |
|   | The user selects "Remove"                              |                                                                                                                                                       |
|   |                                                        | A confirmation dialog appears, ensuring the user wants remove the task.                                                                               |
|   | The user selects "I'm Sure" or "Return"                |                                                                                                                                                       |
|   |                                                        | If "I'm Sure" is selected, the task is removed, and the task dialog box is closed. <br>If "Discard" is selected, the user returns to the task prompt. |

|   |         Creating a New Section *NWSCT*        |                                                                                                                                                                                                                                     |
|---|:-------------------------------------------:|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|   | **Active User**                             | **Program**                                                                                                                                                                                                                         |
|   | The user clicks "New Section"               |                                                                                                                                                                                                                                     |
|   |                                             | The program displays a prompt, asking the user for and optional title and description of the section. If no title is given the section is given a generic name such as "Section n" with n being the number of current sections + 1. |
|   | The user optionally inputs this information |                                                                                                                                                                                                                                     |
|   |                                             | The section is added to the currently active list and the prompt is closed.                                                                                                                                                         |

