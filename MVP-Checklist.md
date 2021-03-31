Cache, a Remember the Milk clone, is an application that unloads the burden of remembering tasks onto a user-friendly system that automatically shows what tasks are coming up, and provides functionality for further organization.

**1. Hosting on Heroku (04/05/2021)**

**2. New account creation, login, and demo login (04/07/2021, 2 days)**
  * Users can create an account, log in, log out, and delete their own account.
  * Users can use a demo login to try the site
  * Users can't use certain features without logging in (CRUD for tasks and lists).

**3. Tasks (04/07/2021, 2 days)**
  * Users can create tasks by passing in a title. 
  * Users can edit the properties of tasks.
  * Users can delete their own tasks.
  * Users can view all tasks' titles in a neat display.
  * Users can bring up a view of each task's properties by clicking the task. 
  * Users can add task properties using drop-down menus during creation.

**4. Lists (04/09/2021, 2 days)**
  * Users can create lists and edit the titles of their lists while logged in.
  * Creates default lists (Inbox, Today, Tomorrow, This Week, Trash) when the user creates an account.
  * Tasks default to the user's "Inbox" list when no list_id is given.
  * Users can move a task from one list to another.
  * Users can select each list to view the tasks belonging to it.
  * Users can toggle between incomplete and completed tasks for each list.

**5. List summary (04/12/2021, 1 day)**
  * When a list is selected, a summary is displayed, showing the number of tasks, the number of completed tasks, and other relevant info.
  * The display is toggled when the list is selected/unselected.

**6. Search (04/14/2021, 2 days)**
  * User can search for tasks using the following criteria:
    * contains/does not contain a substring
    * is/is not a priority level
    * due date is on/before/after a given due date

**6.5 Polish CSS styling (04/16/2021, 1.5 days)**

**7. Production README (04/16/2021, .5 days)**

## Bonus
**B1. Autocomplete SmartAdd of task properties
  * Form input for task creation parses input for special characters (e.g. !) that correspond to task properties.
  * input of special characters triggers a real-time drop-down menu that can auto-fill the form input.

**B2. Subtasks
  * Subtasks can be CRUD for each task.
