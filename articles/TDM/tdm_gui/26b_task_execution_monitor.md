# Task Execution — Monitor

The **Execution Summary & Monitor** window displays real-time progress and statistics for a task execution. The window title includes the execution ID (e.g., *Exec ID 294 - Execution Summary & Monitor*).

The monitor window can be opened in two ways:
- Automatically when a task is executed from the TDM Portal.
- From the [Execution Dashboard](28_task_execution_dashboard.md) by clicking an execution record.

## Header Information

The header section displays key details about the execution:

- **Task name** and **Task type** (e.g., Extract & Load, Extract & Delete & Load)
- **Task start time** and **Task end time** (populated when the execution ends)
- **Business entity** — populated for entity-based tasks; empty for table-based tasks
- **Source env** and **Target env**
- **Executed by** — the user who triggered the execution
- **Version exp date** — the expiration date of the data version, if applicable
- **Execution note** — a free-text note added at execution time, if populated

## Progress Indicators

The progress indicators in the top-right of the header differ by data type:

**Entity-based tasks** display three circles representing each execution phase:
- **Pre Execution** — progress of pre-execution processes
- **Logical Units** — progress of LU processing
- **Post Execution** — progress of post-execution processes

Each circle shows a completion percentage while running, and a checkmark when complete. The circle color reflects the final status: green for completed, purple for post execution complete, red for failed, and separate colors for completed with errors and stopped.

**Table-based tasks** display a single **Tables** circle showing the overall progress of table processing.

## Execution Monitor Table

Every batch process in the execution is listed as a separate row in the monitor table. The table supports sorting and filtering on each column.

### Entity-based Tasks

<table>
  <thead>
    <tr><th>Column</th><th>Description</th></tr>
  </thead>
  <tbody>
    <tr><td><strong>Process name</strong></td><td>The name of the process (LU name, pre- or post-execution process name). Clickable — opens detailed statistics.</td></tr>
    <tr><td><strong>Process type</strong></td><td><strong>LU</strong>, <strong>Pre-Process</strong>, or <strong>Post-Process</strong></td></tr>
    <tr><td><strong>Status</strong></td><td>A progress bar and status label: <em>pending</em>, <em>running</em>, <em>completed</em>, <em>completed with errors</em>, <em>failed</em>, or <em>stopped</em></td></tr>
    <tr><td><strong>Total</strong></td><td>Total number of entities processed</td></tr>
    <tr><td><strong>Succeeded</strong></td><td>Number of successfully processed entities</td></tr>
    <tr><td><strong>Failed</strong></td><td>Number of failed entities</td></tr>
    <tr><td><strong>Duration (sec)</strong></td><td>Execution duration in HH:MM:SS format</td></tr>
  </tbody>
</table>

Rows appear in execution order: pre-execution processes first, then LUs in hierarchy order, then post-execution processes. Pre- and post-execution process rows do not show entity counts (displayed as **-**).

![entity monitor](images/entity_based_monitor.png)

### Table-based Tasks

Table-based tasks follow the same structure but include an additional **Interface** column (between Process name and Process type) identifying the database interface for each batch process. Pre- and post-execution processes, if added to the task, are also listed as separate rows.

Process types for table-level rows are **Delete tables**, **Extract & Load tables**, **Extract tables**, or **Load tables**, depending on the task actions.

![table monitor](images/table_monitor.png)

Each table-level process row can be **expanded** to view its internal breakdown:
- **Schema** level — the schema processed within the interface
- **Table** level — the individual table name, number of partitions (if applicable), and record counts (Total, Succeeded, Failed)

![table monitor](images/table_monitor_2.png)

The process table in the window can be **grouped by interface** using the **Toggle grouping** button, which reorganizes rows into interface-level groups (e.g., Interface: CRM_DB (4), Interface: BILLING_DB (2)).

## Actions

The following actions are available from the monitor window:

- **Stop** (■ icon) — Stops the execution of running or pending processes and sets the execution status to *stopped*.
- **Resume** (▶ icon) — Resumes a stopped execution. TDM 10.0.1 adds support for resuming stopped executions for table-level tasks as well.
- **Rerun** (![Rerun icon](images/task_rerun_icon.png)icon) — TDM 10.0.1 adds support for rerunning failed tables and/or table partitions in table-level tasks. From TDM 10.2 onwards, the rerun also covers tables that are completed with errors, enabling targeted recovery from partial execution failures without rerunning the entire task. Note that the rerun operation does **not** rerun failed pre- or post-execution activities.
- **Settings** (⚙ icon) — Opens execution settings.
- **Show/Hide** — Shows or hides columns in the monitor table.
- **Export** — Exports the monitor table data.
- **Download report** — Downloads the full execution report.

## Open Batch Monitor

Click the **ⓘ** (information) icon next to a process row to open the [Batch Monitor](/articles/20_jobs_and_batch_services/18_batch_monitor.md) for that process, providing additional tracking details. Hovering over the icon displays an **Open Batch Monitor** tooltip.

## Entity/Table Details — Detailed Statistics

Click **Entity/Table Details** in the top-right corner of the monitor window to open the **Detailed statistics** page. The page layout differs by data type.

### Entity-based Tasks

The Detailed statistics page shows:

- **Left panel — Logical Units Hierarchy**: lists the task's LUs. Click an LU to filter the statistics by that LU. Each LU shows a status icon in the color of its worst status, for example, red when some of its entities failed.
- **Summary cards** at the top:
  - **Completed entities**, **Completed with errors entities** and **Failed entities**
  - **Completed tables**, **Completed with errors tables** and **Failed tables**
- **Entity table** — lists the processed entities with their **Source ID** and **Target ID** (the replaced sequence ID in the target environment). The table supports pagination.
  - **Search** — enter the full source or target entity ID to find an entity.
  - **Error** column — for failed entities, displays the error as a readable message. Common errors are translated into user-friendly messages based on the [TDMErrorFriendlyMessages](/articles/TDM/tdm_implementation/12_tdm_error_handling_and_statistics.md#user-friendly-error-messages) MTable. Click **Show full error** to display the original error, or **Copy** to copy it.
  - **Filter chips** — in the failed entities list of a child LU, filter the entities by **All**, **Entity failed** (the entity itself failed) or **Root failed** (the entity's root entity failed).

Click a **Source ID** to open the **Entity statistics** popup for that entity, which shows:
- The entity identifier (LU name, Source ID, Target ID)
- **Completed list** and **Failed list** tabs
- For each instance: **Source ID**, **Target ID**, **Entity status**, and **Hierarchy status**
- For failed entities: the **error message** of each entity

If the execution details are still being synchronized into the TDM LU, the page displays a **Sync in progress** notice with a **Try again** button.

### Table-based Tasks

The Detailed statistics page shows:

- **Summary cards**: **Completed tables**, **Completed with errors tables** and **Failed tables**
- **Table** listing each processed table with:
  - **Table name**
  - **Successful records** — number of records successfully processed
  - **Failed records** — number of records that failed
  - **Error** — the errors of the table, displayed as readable messages. A table can have several distinct errors: the first error is displayed, followed by **+N more errors**. Click **Show full error** to display the original error, or **Copy** to copy it. Click **Expand all errors** to display the errors of all tables.
- **Search** — enter the full table name to find a table. The search is not case-sensitive.

Click **← Back to monitor** to return to the Execution Summary & Monitor window.

 [![Previous](/articles/images/Previous.png)](26_task_execution.md)[<img align="right" width="60" height="54" src="/articles/images/Next.png">](28_task_execution_dashboard.md)
