# Task Execution — Monitor

The **Execution Summary & Monitor** window displays the real-time progress and statistics of a task execution. The window title includes the execution ID (e.g., *Exec ID 294 - Execution Summary & Monitor*). While the execution is running, the window is refreshed automatically every 2 seconds.

The monitor window can be opened in the following ways:

- Automatically, when a task is executed from the TDM Portal.
- From the [Execution Dashboard](28_task_execution_dashboard.md), by clicking the **Exec ID** of an execution, or by clicking **Execution monitor** in the execution's details panel.

## Header Information

The header section displays key details about the execution. Click a value to copy it. Click the arrow on the left to collapse or expand the header section, including the progress indicators.

- **Task name** and **Task type** (e.g., Extract & Load, Extract & Delete & Load)
- **Task start time** and **Task end time** (populated when the execution ends)
- **Business entity** — populated for entity-based tasks; empty for table-based tasks
- **Source env** and **Target env**
- **Executed by** — the user who triggered the execution
- **Version exp date** — the expiration date of the data version, if applicable
- **Execution note** — a free-text note added at execution time, if populated

## Progress Indicators

The circles on the right of the header display the progress of each execution phase. A circle is displayed only if the phase is included in the execution:

- **Pre Execution** — progress of the pre-execution processes.
- **Logical Units** — progress of the LUs. If the task has only one LU, the circle displays the LU name.
- **Tables** — progress of the tables. Displayed for table-based tasks and for tasks that process both entities and tables.
- **Post Execution** — progress of the post-execution processes.

Each circle shows a completion percentage while the phase is running, and an icon when it ends:

<table>
  <thead>
    <tr>
      <th>Phase result</th>
      <th>Circle</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Completed</td>
      <td>A checkmark. The circle is teal for Pre Execution, blue for Logical Units and Tables, and purple for Post Execution</td>
    </tr>
    <tr>
      <td>Completed with errors</td>
      <td>Orange, with a warning icon</td>
    </tr>
    <tr>
      <td>Failed</td>
      <td>Red, with an X icon</td>
    </tr>
    <tr>
      <td>Stopped</td>
      <td>Amber, with a square icon</td>
    </tr>
  </tbody>
</table>

## Execution Monitor Table

The table displays the processes of the execution. Click a column header to sort the table. Use the filter icon in a column header to filter the table by this column, and the **Toggle grouping** icon to group the rows by this column. For example, group a table-based execution by **Interface** to get a group of rows for each interface.

### Columns

<table>
  <thead>
    <tr>
      <th>Column</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Process name</strong></td>
      <td>The name of the LU, the pre- or post-execution process, or the tables' process. Click the name to open the <a href="#open-batch-monitor">Batch Monitor</a> of the process.</td>
    </tr>
    <tr>
      <td><strong>Interface</strong></td>
      <td>The database interface of the tables. This column is displayed only if the execution processes tables.</td>
    </tr>
    <tr>
      <td><strong>Process type</strong></td>
      <td><strong>LU</strong>, <strong>Pre-Process</strong>, <strong>Post-Process</strong>, or the type of the tables' process</td>
    </tr>
    <tr>
      <td><strong>Status</strong></td>
      <td>A progress bar and a status label. See <a href="#process-statuses">Process Statuses</a>.</td>
    </tr>
    <tr>
      <td><strong>Total</strong></td>
      <td>The total number of entities, tables, or records</td>
    </tr>
    <tr>
      <td><strong>Succeeded</strong></td>
      <td>The number of entities, tables, or records that were processed successfully</td>
    </tr>
    <tr>
      <td><strong>Failed</strong></td>
      <td>The number of failed entities, tables, or records</td>
    </tr>
    <tr>
      <td><strong>Duration (sec)</strong></td>
      <td>The execution duration in HH:MM:SS format</td>
    </tr>
  </tbody>
</table>

The following columns are hidden by default. Click **Show/Hide** to display them: **Processed**, **Batch id**, **Parent lu**, and **System**.

### Process Statuses

- *pending* — the process has not started yet.
- *ordering tables* — TDM is setting the execution order of the interface's tables. The tables are displayed when this step ends.
- *running*
- *completed*
- *completed with errors* — the process has finished, but some of its entities or tables have failed. This status is set only when the **USE_COMPLETED_WITH_ERRORS_STATUS** [general parameter](/articles/TDM/tdm_configuration/02_tdmdb_general_parameters.md#completed-with-errors-status) is set to **true** (default).
- *failed*
- *stopped* — the execution was stopped by the user.

When an LU is rerun, a **Retrying** or **Resuming** label is displayed next to its status until the LU ends.

### Entity-based Tasks

The rows are displayed in the execution order: pre-execution processes, LUs, and post-execution processes. Pre- and post-execution processes that do not report counts display **-** in the count columns.

If an LU also processes tables, a **Tables** row is displayed below the LU. Expand it to view the interfaces, schemas and tables. Tables that are not related to an LU of the task are displayed at the end of the table.

Click the document icon on the left of an LU or a process name to download the summary report of this LU or process.

![entity monitor](images/entity_based_monitor.png)

### Table-based Tasks

The tables are grouped by interface and action. Each row displays the interface and the action, for example, *CRM_DB – Extract & Load*. The pre- and post-execution processes, if added to the task, are listed as separate rows before and after the tables.

The process type of the table rows depends on the task actions: **Delete tables**, **Extract & Load tables**, **Extract tables**, or **Load tables**.

![table monitor](images/table_monitor.png)

Each row can be **expanded** to view its internal breakdown:

- **Schema** level — the schemas processed within the interface. The interface and schema rows display the number of **tables**.
- **Table** level — the individual tables, including the number of partitions, if applicable. The table rows display the number of **records**. A table that does not report record counts, such as a deleted table, displays **-**.

Rows that have no batch yet, or whose tables have no batch, are displayed in gray and have no link to the Batch Monitor.

![table monitor](images/table_monitor_2.png)

## Actions

### Stop, Resume and Rerun

The icons above the progress indicators control the execution. They are available to admin users and to the user who executed the task:

- **Resume** (▶ icon) — resumes a stopped execution from the point where it was stopped. Enabled only when the execution is stopped. Resume is supported for both entity-based and table-based tasks. If the stop activity has not ended yet, an error message is displayed; wait a few seconds and try again.
- **Retry failed entities** (entity-based tasks) / **Rerun failed processes** (table-based tasks) (![Rerun icon](images/task_rerun_icon.png) icon) — reruns only the failed parts of the execution. See [Rerun the Failed Parts of an Execution](#rerun-the-failed-parts-of-an-execution).
- **Stop** (■ icon) — stops the running and pending processes and sets their status to *stopped*. Enabled only while the execution is running.

### Rerun the Failed Parts of an Execution

When an execution ends with failures, you can rerun its failed parts without running the entire task again. The rerun continues under the **same execution ID**. Entities and tables that were completed successfully are not processed again.

Starting from TDM 10.2, the rerun is supported for entity-based tasks as well as for table-based tasks.

The rerun icon is enabled when the execution has ended and at least one of its entities, tables, or processes has failed, including executions that are *completed with errors*. It is disabled for a stopped execution; resume the execution instead.

The failed parts are rerun in the following order:

1. **Pre-execution processes** — all the active pre-execution processes of the task run again, including those that were completed successfully. The LUs and tables wait until these processes end.
2. **LUs and tables**:
   - **Entity-based tasks** — the failed entities are rerun by the LU hierarchy of the BE, from the root LU to its children. A child LU is rerun after its parent LU ends. The rerun of a child LU also includes the child entities of the parent entities that failed in the previous run. If the rerun of a parent LU is rejected, its child LUs are not rerun.
   - **Tables** — the failed tables and table partitions are rerun, including the failed parts of tables that are *completed with errors*.
3. **Post-execution processes** — all the active post-execution processes of the task run again, including those that were completed successfully.

Notes:

- The rerun is not supported for executions that run in a [vertical execution mode](04_tdm_gui_business_entity_window.md#task-execution-mode).
- The rerun replaces the previous statistics and errors of the execution. Download the report before the rerun if you need to keep them.
- The pre- and post-execution process flows can get a **retry_ind** input parameter. TDM sets it to **true** when the process runs again as part of a rerun, and to **false** in a regular execution. Use it to implement a different logic for a rerun.

To run the entire task again as a new execution, use the [Execution Dashboard](28_task_execution_dashboard.md#rerun-an-execution).

### Table Actions

The following actions are available above the monitor table:

- **Show/Hide** — shows or hides columns in the monitor table.
- **Export** — exports the monitor table to a CSV file (**execution-monitor.csv**). The file contains the displayed columns of the main rows, without the expanded schema and table rows. The column filters are not applied to the file.
- **Download report** — downloads the full execution report as an Excel file. Disabled while the execution is running.

After the execution ends, its details are synced to the TDM LU. If the sync has not ended yet, a **Sync in progress** message is displayed instead of downloading the report.

## Open Batch Monitor

Click the process name, or the **ⓘ** (information) icon next to its status, to open the [Batch Monitor](/articles/20_jobs_and_batch_services/18_batch_monitor.md) of the process in a new browser tab. Hovering over the name or the icon displays an **Open Batch Monitor** tooltip. The link is available after the batch of the process has started.

## Entity/Table Details — Detailed Statistics

Click **Entity/Table Details** in the top-right corner of the monitor window to open the **Detailed statistics** page. The button is disabled while the execution is running.

If the execution details are not synced yet to the TDM LU, a **Sync in progress** message is displayed. Click **Try again** to reload the page.

### Summary Cards

The cards at the top of the page display the results of the execution:

- **Completed**
- **Completed with errors** — displayed only when the execution has entities or tables that are completed with errors. For example, a root entity that was loaded successfully while one of its child entities failed, or a table with some failed records.
- **Failed**

Each card displays the number of **Entities** and/or **Tables** out of the total, depending on the data processed by the task. Click a number to display the matching list. When the page opens, the most severe list that is not empty is displayed.

### Entities

The page shows the following for tasks that process entities:

- **Left panel — Logical units hierarchy**: lists the task's LUs. Expand an LU to view its child LUs. Click an LU to display its statistics. An icon next to each LU shows its status: completed, completed with errors, or failed.
- **Entity list** — the entities of the selected LU and card:
  - **Source ID** and **Target ID** (the replaced sequence ID in the target environment)
  - **Parent LU name**, **Parent source ID** and **Parent target ID** — displayed for child LUs
  - **Entity status**, **Hierarchy status** and **Error** — displayed for entities that failed or are completed with errors
- **Search** — enter the full entity ID to find an entity. The search matches either the source ID or the target ID of the entity. In addition, each column can be filtered by a partial value.

When a child LU is selected, the failed entities can be filtered by **All**, **Entity failed** (the entity itself failed), or **Root failed** (the entity was processed successfully, but its root entity failed).

The **Error** column displays a short, readable message. Click **Full error & hierarchy** to open the **Entity statistics** popup of the entity.

#### Entity Statistics Popup

Click a **Source ID** or **Full error & hierarchy** to open the **Entity statistics** popup, which shows:

- The hierarchy of the entity in the left panel: the LU name, Source ID and Target ID of the entity and its related entities. Click an LU in the hierarchy to view its entities.
- **Completed list** and **Failed list** tabs, including the number of entities in each list. The lists display the **Source ID** and **Target ID** of each entity, its parent IDs for child LUs, and the **Entity status** and **Hierarchy status** of root entities and failed entities.
- For a failed entity, the readable error message and the full technical error are displayed below the **Failed list** table. Click **Copy** to copy the full error.

### Tables

The table list displays the following for each table:

- **Table name** — click the **ⓘ** icon next to the table name to open the Batch Monitor of the table.
- **Successful records** — the number of records that were processed successfully.
- **Failed records** — the number of records that failed. Displayed for tables that failed or are completed with errors.
- **Error** — displayed for tables that failed or are completed with errors. The first error is displayed as a readable message, followed by the number of additional errors of the table. Click **Show full error** to view the full technical errors, and **Copy** to copy them. Click **Expand all errors** to display the full errors of all the tables on the list.

**Search** — enter the full table name to find a table. The search is not case-sensitive.

### Readable Error Messages

Common technical errors, such as a duplicate key or a missing parent record in the target database, are translated into readable messages based on the **TDMErrorFriendlyMessages** MTable. Each record of the MTable holds the interface type, the error code or a regular expression that matches the error, and the readable message. The MTable can be edited to add or adjust messages.

Click **← Back to monitor** to return to the Execution Summary & Monitor window.

 [![Previous](/articles/images/Previous.png)](26_task_execution.md)[<img align="right" width="60" height="54" src="/articles/images/Next.png">](28_task_execution_dashboard.md)
