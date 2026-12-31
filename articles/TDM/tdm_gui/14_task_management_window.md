# Task Management Window

The Task Management window is the home page of the TDM App. It is the central hub for browsing, organizing, and acting on TDM tasks. The window opens when the user clicks **Tasks** in the top navigation bar and selects the **Task Management** tab.

**All TDM users — Admin, Owner, and Tester — can access the Task Management window**. The tasks displayed depend on the user's permission group and the execution permissions set by each task's creator.

![Task Management window](images/task_management_window.png)

## Window Layout

The window title is **Manage Your Tasks**. The header bar is displayed in both views and contains the following:

- **Search** field, including the advanced filters.
- **Card view** and **Table view** icons, which switch between the two views of the tasks.
- **New task** and **New group** actions, displayed for users who are allowed to create tasks.

### Card View and Table View

The tasks can be displayed in either of the following views:

- **Card view** (default) — displays the task groups in the left panel and the tasks of the selected group as cards in the right panel. Only **active** tasks are displayed.
- **Table view** — displays the tasks of all groups in one table, with sorting, filtering, grouping and export options. Both **active** and **inactive** tasks are displayed.

Click the **Card view** or **Table view** icon in the header bar, next to **New task**, to switch views. The selected view is saved in the browser and is used the next time the window opens. An active search is kept when you switch views.

The table below summarizes the differences between the views:

<table>
  <thead>
    <tr>
      <th></th>
      <th>Card view</th>
      <th>Table view</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Displayed tasks</strong></td>
      <td>The tasks of the selected task group</td>
      <td>The tasks of all task groups</td>
    </tr>
    <tr>
      <td><strong>Inactive tasks</strong></td>
      <td>Not displayed</td>
      <td>Displayed after the active tasks</td>
    </tr>
    <tr>
      <td><strong>Open, execute, save as and delete a task</strong></td>
      <td>Yes</td>
      <td>Yes</td>
    </tr>
    <tr>
      <td><strong>Mark favorites, move a task to a group, delete a task from a group</strong></td>
      <td>Yes</td>
      <td>No</td>
    </tr>
    <tr>
      <td><strong>Edit and delete task groups</strong></td>
      <td>Yes</td>
      <td>No</td>
    </tr>
    <tr>
      <td><strong>Sort, filter by column, group by column, export to CSV</strong></td>
      <td>No</td>
      <td>Yes</td>
    </tr>
  </tbody>
</table>

## Task Groups

Tasks are organized into logical groups by domain, team, or use case. Grouping helps task runners find the right task quickly without navigating a flat list.

In the card view, the left panel displays the task groups. Click a group name to display the tasks of that group in the right panel. Select **All groups** to list all the task groups, or **My created tasks** to list only the groups that were created by the logged-in user or that contain tasks created by the logged-in user.

In the table view, the left panel is not displayed. The **Group Name** column shows the group of each task, and the table is grouped by it by default.

Groups marked with a star (★) are pinned to the top of the list as favorites.

### Product Predefined Tasks

The **Product predefined tasks** group contains a set of built-in tasks provided out of the box, covering the standard TDM actions: Extract entities, Extract and Load entities, Load entities, Clone entities, Generate entities, Generate and load entities, Reserve entities, and Delete entities.

These generic tasks are created with an empty Business Entity (BE) and environments. They can be executed as-is when the task runner populates the required information in the task execution window, or edited by a TDM Admin user to better fit the organization's business needs.

### Creating a New Group

Click **New group** in the top-right corner of the window. A **Task Group** dialog opens, where you can enter a group **Name** (required) and an optional **Description**. Click **Save** to create the group.

![New group dialog](images/new_group_dialog.png)

### Managing Groups

In the card view, hovering over a group name in the left panel reveals a **⋯** menu with the following options:

- **Edit Group** — update the group name or description.
- **Delete Group** — remove the group. Tasks assigned to the group are not deleted.

![Group actions menu](images/group_actions_menu.png)

## Card View

Each active task of the selected group is displayed as a card in the right panel. Inactive tasks are not displayed in the card view. The card shows the task name and a task-type icon with the task ID number. Click the task card to open it for execution.

The following actions are available on each card:

- **Edit** (pencil icon) / **View** (eye icon) — opens the task for editing or view. The edit icon is displayed if the user has permission to edit the task (the task creator or an admin user). Users without edit permission can open the task for view by clicking the eye icon.
- **Favorite** (star icon) — marks the task as a favorite. Favorited tasks are pinned to the top of their group.
- **⋯ menu** — opens additional options:
  - **Open task** — opens the task for editing or view, the same as the Edit or View icon.
  - **Save as** — creates a copy of the task as a new task. Available to every user who has permission to create a task.
  - **Move to group** — moves the task to a different group or adds it to an additional group. Available to the task creator or an admin user.
  - **Delete from group** — removes the task from the current group without deleting it. Available to the task creator or an admin user.
  - **Delete task** — deletes the task by setting its status to **Inactive**. The task is removed from the card view and is displayed as an inactive task in the table view. Available to the task creator or an admin user.

A task card can also be dragged from one group to another directly in the left panel, as an alternative to using the **Move to group** option.

![Task card actions menu](images/task_card_actions.png)

## Table View

The table view displays the tasks of all the task groups that the user is permitted to see. A task that is assigned to several groups has a separate row for each group. The number of displayed entries is shown above the table.

Click the task name to open the task for execution. The task name is not clickable if the task is inactive or is disabled for execution.

### Table Columns

Click **Show/Hide** to select the columns to display:

- **Default columns**: Group Name, Task Name, Task ID, Status, Task Type, Processed Data, Business Entity, and Update Date.
- **Optional columns**: Source Env, Target Env, Selection Method, Created By, Replace IDs, Scheduled Task, and Data Version. These columns are hidden by default.

### Sorting, Filtering and Grouping

- **Sort** — click a column header to sort the table by this column.
- **Filter** — click the filter icon in a column header to open a filter field for this column. The filter displays the rows that contain the entered text.
- **Group** — the rows are grouped by **Group Name** by default. Click the grouping icon in a column header to add the column to the grouping or to remove it. Several columns can be combined, creating nested groups. Click a group row to collapse or expand it.
- Click the **Grouped** button above the table to clear the grouping. Click **Group by task group** to group the rows by task group again.

The selected columns and grouping are saved in the browser.

### Export

Click **Export** to export the tasks to a CSV file (**tdm-tasks.csv**). The file contains the displayed columns and is limited to the results of the Search bar, if a search is active. The column filters are not applied to the exported file.

### Task Actions

Click the **⋯** menu on the left of a row to open the task's actions:

- **Open task** / **View task** — opens the task for editing, or for view only if the user has no permission to edit the task or if the task is inactive.
- **Open task execution** — opens the task for execution. Not available for inactive tasks or for tasks that are disabled for execution.
- **View previous executions** — opens the [Execution Dashboard](28_task_execution_dashboard.md) filtered by the selected task.
- **Save as** — creates a copy of the task as a new task. Available to every user who has permission to create a task.
- **Delete task** — deletes the task by setting its status to **Inactive**. Available to the task creator or an admin user. Not available for inactive tasks.

### Inactive Tasks

Inactive tasks are displayed **only in the table view**. A task is inactive when it has been deleted, or when it is an older version of a task that was replaced by a new version (when the **CREATE_NEW_TASK_VERSION_ON_UPDATE** [general parameter](/articles/TDM/tdm_configuration/02_tdmdb_general_parameters.md) is set to true).

The **Status** column displays whether each task is **Active** or **Inactive**. The inactive tasks are displayed after the active tasks (within each group, when the table is grouped), and their rows are dimmed.

Inactive tasks are read-only and cannot be executed. The following actions are available for an inactive task:

- **View task**
- **View previous executions**
- **Save as**, for users who have permission to create a task

To focus on the inactive tasks, group the table by the **Status** column, or enter **Inactive** in the filter of this column. Note that the Search bar returns active tasks only, so use the column filters to find an inactive task.

## Search and Filtering

The Search bar at the top of the window is available in both the card view and the table view. It supports both quick text search and structured filtering, and returns active tasks only.

- **Keyword search** — type any keyword to search the task name and description, and the task group name and description. A number also returns the tasks whose ID starts with this number.
- **Advanced filters** — click the filter icon (≡) next to the search field to open the advanced filter panel.

### Advanced Filter Panel

The advanced filter panel provides the following filter fields:

<table>
  <thead>
    <tr>
      <th>Filter</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Keywords</strong></td>
      <td>Free-text search across the names and descriptions of the tasks and the task groups, and the task IDs</td>
    </tr>
    <tr>
      <td><strong>Task ID</strong></td>
      <td>Filter by one or more task IDs</td>
    </tr>
    <tr>
      <td><strong>Task type</strong></td>
      <td>Filter by task action type, such as Extract &amp; load, Load, or Clone entities</td>
    </tr>
    <tr>
      <td><strong>Processed data</strong></td>
      <td>Filter by the type of data the task processes: Entities/Tables/Entities & Tables</td>
    </tr>
    <tr>
      <td><strong>Business entity</strong></td>
      <td>Filter by business entity, such as Customer</td>
    </tr>
    <tr>
      <td><strong>Entity selection method</strong></td>
      <td>Filter by the entity selection method, such as Business parameters</td>
    </tr>
    <tr>
      <td><strong>Source environment</strong></td>
      <td>Filter by the task's source environment. The Synthetic and AI environments are not listed</td>
    </tr>
    <tr>
      <td><strong>Target environment</strong></td>
      <td>Filter by the task's target environment. The Synthetic and AI environments are not listed</td>
    </tr>
    <tr>
      <td><strong>Creator</strong></td>
      <td>Filter by the user who created the task</td>
    </tr>
    <tr>
      <td><strong>Scheduling</strong></td>
      <td>Filter by scheduling configuration</td>
    </tr>
  </tbody>
</table>

Click **Search** to apply the selected filters. Click **✕** in the search bar to clear active filters and return to the full task list.

![Advanced filter panel](images/task_search_filter.png)

The search returns matching tasks across all task groups. In the card view, the matching cards are displayed under the name of each group. In the table view, the table is filtered to display the matching tasks.



## AI Helper – AI-Assisted Task Search

The **TDM Agent** is available in the **TDM App**. It makes it easier to find and prepare TDM tasks using natural language. Instead of browsing or filtering through the task list and then manually provision them, testers can simply describe what they want to do. The TDM Agent identifies the most appropriate task, opens it, and **pre-fills its editable execution attributes based on the user's request**. When needed and allowed, it also adds new attributes. The tester can then review the suggested values, make any necessary changes, and execute the task.

Click [here](/articles/TDM/tdm_agent/01_tdm_agent_overview.md) for more information about the TDM agent.



## Creating a New Task

Click **New task** in the top-right corner of the window to open the task creation flow. See [Task Components](14_task_components.md) for details on creating and configuring tasks.

[![Previous](/articles/images/Previous.png)](14_task_overview.md)[<img align="right" width="60" height="54" src="/articles/images/Next.png">](14_task_components.md)
