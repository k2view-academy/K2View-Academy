# Task — Advanced Settings

The **Advanced settings** section is accessible from the task window via the **Advanced settings** button. It contains five tabs for configuring optional and advanced task behavior:

### Pre Execution Process

Defines flows to run at the beginning of the task's execution, before any LU is processed. The **On error** setting of each flow defines whether the task execution continues or stops and fails when the flow fails. By default, a failed pre-execution process stops the task execution. See [Pre and Post Execution Processes](21_task_pre_and_post_execution_processes.md).

### Post Execution Process

Defines flows to run at the end of the task's execution, after all LUs have been processed. The **On error** setting of each flow defines whether the task execution continues or stops and fails when the flow fails. By default, a failed post-execution process does not stop the execution of the remaining post-execution processes. See [Pre and Post Execution Processes](21_task_pre_and_post_execution_processes.md).

### Task Variables

Overrides Global variable values for the task's execution. Variable overrides set here apply only to this task and do not affect other tasks or the environment. See [Task Variables](23_task_globals_tab.md).

### Scheduler

Configures automatic scheduled execution of the task on predefined intervals. See [Scheduler](22_task_execution_timing_tab.md).

### Execution Report

Configures what is included in the task's execution report, such as statistics and sequence replacement mappings. See [Execution Report](24_task_execution_report_tab.md).



 [![Previous](/articles/images/Previous.png)](20_task_provision_tables.md)[<img align="right" width="60" height="54" src="/articles/images/Next.png">](26_task_execution_window.md)

