# Implementation of Pre and Post Execution Processes

The TDM task enables adding **Pre-** and **post-execution processes** in the task's [Advanced settings](/articles/TDM/tdm_gui/21_task_pre_and_post_execution_processes.md). The pre-execution processes run in the beginning of the task execution, before all related LUs have been executed. The post-execution processes run at the end of the task execution, after all related LUs have been executed.

Examples:

- Running a cleanup flow prior to executing the task's LUs.
- Sending an email to the tester to notify them that the task execution has ended.
- Adding an execution note to the task's entities (some or all entities). The execution note can be viewed later in the self-service application.

TDM 10.2 added the following capabilities to the pre- and post-execution processes:

- [Stop the task execution when a process fails](#stopping-the-task-execution-when-a-process-fails).
- The [retry_ind](#handling-a-rerun-of-the-task-execution-retry_ind) external parameter, which indicates that the process runs as part of a rerun.

## Implementation Steps

### 1. Create the Pre or Post Execution Flow

The pre- and post-execution processes are Broadway flows. These flows can have external parameters that can be overridden by the task creator. A task cannot be saved when a mandatory input of a pre- or post-execution process is empty.

#### Stopping the Task Execution When a Process Fails

> **Note**: This capability was added in TDM 10.2.

A process fails when its Broadway flow ends with an error. To fail the process deliberately, for example when a validation does not pass, throw an error in the flow.

The effect on the task execution is not defined in the flow. It is set in the task window for each process, using the **Stop & fail** toggle in the [On error](/articles/TDM/tdm_gui/21_task_pre_and_post_execution_processes.md#on-error-setting) column:

<table>
  <thead>
    <tr>
      <th>Stop &amp; fail</th>
      <th>Default for</th>
      <th>When the process fails</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>On</strong></td>
      <td>Pre-execution processes</td>
      <td>The task execution is set to <strong>Failed</strong>. The LUs, tables and processes that have not started yet do not run and are set to failed. The error is added to the execution report.</td>
    </tr>
    <tr>
      <td><strong>Off</strong> (continue)</td>
      <td>Post-execution processes</td>
      <td>The failure is logged in the execution report and the task execution continues.</td>
    </tr>
  </tbody>
</table>

Notes:

- When upgrading to TDM 10.2, **Stop & fail** is set on for the pre-execution processes of the existing tasks, and off for their post-execution processes. Review the existing tasks if a failure of a pre-execution process should not stop them.
- A process also fails if its flow is not found in the LU or in the Shared Objects. The process name is case-sensitive. Verify that the flow is deployed.

#### Handling a Rerun of the Task Execution (retry_ind)

> **Note**: The **retry_ind** parameter was added in TDM 10.2.

When the user [reruns the failed parts of a task execution](/articles/TDM/tdm_gui/26b_task_execution_monitor.md#rerun-the-failed-parts-of-an-execution), **all** the active pre- and post-execution processes of the task run again, including processes that were completed successfully. If a process must behave differently in a rerun, add an external input parameter named **retry_ind** to its flow.

TDM sets the value of **retry_ind** when it runs the process:

- **true** — the process runs again as part of a rerun.
- **false** — the process runs in a regular task execution.

To implement a special handling for a rerun:

1. Open the Broadway flow and add an external input parameter named **retry_ind**. Use this exact name, in lowercase. Set its type to Boolean.
2. Use the parameter in the flow to define the rerun logic, for example, in a Stage condition that runs a Stage only if **retry_ind** is **false**.
3. Redeploy the LU of the flow.

Examples:

- A pre-execution process that cleans the target tables: skip the cleanup in a rerun, to keep the data that was already loaded successfully.
- A post-execution process that sends an email: send a different message in a rerun.

Notes:

- The parameter is optional. A flow without a **retry_ind** parameter runs the same logic in a regular execution and in a rerun.
- The parameter is set by TDM only. It is not displayed in the task window with the other parameters of the process, and a value that is set for it in the task is ignored.

#### Adding an Execution Note to the Task's Entities

A new Actor, **EntityExecutionNote**, has been introduced in TDM V9.4. This Actor updates the relevant records in task_execution_entities TDM DB table to populate the execution_note field for the required entities.

See an example below:

![post process example](images/execution_note_update_flow_example.png)  



### 2. Add the Flow to the MTable

The list of the available pre- and post-execution processes is defined in two MTables, based on the task type. If a flow is needed for both task types, add it to both MTables.

#### Entity-based Tasks — PostAndPreExecutionProcess

Populate the **PostAndPreExecutionProcess** MTable with the processes of the tasks that have a Business Entity (BE):

- **Process_name** — the name of the Broadway flow.
- **Lu_name** — the flow's LU. The flows can be defined under the Shared Objects to be available for multiple LUs. In such a case, leave this field empty; the TDM execution process attaches the TDM LU to these processes.
- **Process_type** — **pre** or **post**.

Redeploy the LUs populated in this table, the TDM LU, the References (k2_ref), and the Web-Services.

#### Table-based Tasks — TableLevelPostAndPreExecutionProcess

Populate the **TableLevelPostAndPreExecutionProcess** MTable with the processes of the table-based tasks, which have no BE:

- **Process_name** — the name of the Broadway flow. Define the flow under the Shared Objects or in the **TDM_TableLevel** LU, since TDM runs the processes of table-based tasks on the TDM_TableLevel LU.
- **Process_type** — **pre** or **post**.
- **Execution_order** — the execution order of the process among the processes of the same type. Lower numbers run first.

Example:

<table>
  <thead>
    <tr>
      <th>Process_name</th>
      <th>Process_type</th>
      <th>Execution_order</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>preCheckDbConnection</td>
      <td>pre</td>
      <td>1</td>
    </tr>
    <tr>
      <td>preSnapshotTableCounts</td>
      <td>pre</td>
      <td>2</td>
    </tr>
    <tr>
      <td>postCompareTableCounts</td>
      <td>post</td>
      <td>1</td>
    </tr>
  </tbody>
</table>

Redeploy the TDM_TableLevel LU, the References (k2_ref), and the Web-Services. The processes are then available in the **Advanced settings** of the table-based tasks. Step 3 is not needed for these processes.

### 3. Entity-based Tasks — Add the Flow to the Business Entities

- Add the pre- and post-execution processes to the relevant Business Entities in the TDM self-service application. The execution order of the processes is set in the BE.
- Click [here](/articles/TDM/tdm_gui/04_tdm_gui_business_entity_window.md#pre-and-post-execution-processes-tabs) for instructions.

###  

[![Previous](/articles/images/Previous.png)](07_tdm_implementation_parameters_handling.md)[<img align="right" width="60" height="54" src="/articles/images/Next.png">](09_tdm_reference_implementation.md)
