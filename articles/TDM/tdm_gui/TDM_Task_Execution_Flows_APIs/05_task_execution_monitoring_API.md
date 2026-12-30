# Task Execution Monitoring API

### API URL

wsTaskMonitor/{taskId}

### HTTP Method

GET

### API Category

TDM_Tasks

### API Description

Returns the details of the input task execution ID, if populated. When the task execution ID is not populated, the API returns the details of the current or last execution of the given task ID. If the task execution is pending, the API returns only its status. Else, it returns the statistics of the entities handled by the task execution.

The **Task Status** attribute in the output can be one of the following: pending, running, completed, completed with errors, failed or stopped. The **completed with errors** status is returned only when the [USE_COMPLETED_WITH_ERRORS_STATUS](/articles/TDM/tdm_configuration/02_tdmdb_general_parameters.md#completed-with-errors-status) general parameter is set to true (default).

### API Input

<table width="900pxl">
<tbody>
<tr>
<td width="200pxl">
<p><strong>Param Name</strong></p>
</td>
<td width="200pxl">
<p><strong>Mandatory</strong></p>
</td>
<td width="500pxl">
<p><strong>Description</strong></p>
</td>
</tr>
<tr>
<td valign="top">
<p><strong>taskID</strong></p>
</td>
<td width="200" valign="top">
<p>Yes</p>
</td>
<td width="251">
<p>The task&rsquo;s unique identifier.</p>
</td>
</tr>
<tr>
<td valign="top">
<p><strong>executionID</strong></p>
</td>
<td width="200" valign="top">
<p>No</p>
</td>
<td width="251" valign="top">
<p>The task execution ID. This parameter can be populated to monitor a given task execution. If not populated, the API returns the current or last execution of the task.</p>
<p>&nbsp;</p>
</td>
</tr>
</tbody>
</table>

### API Input Examples

```
http://localhost:3213/api/wsTaskMonitor/300
```

```
http://localhost:3213/api/wsTaskMonitor/3?executionID=7
```

### API Output Examples

#### Running Task

```json
{
  "result": {
    "Task ID": "300",
    "Task Details": [
      {
        "Task Status": "Pending",
        "LU Name": "Billing"
      },
      {
        "Task Status": "Pending",
        "LU Name": "Collection"
      },
      {
        "Task Status": "Pending",
        "LU Name": "Orders"
      },
      {
        "Fabric Batch ID": "c03d06e2-3766-428c-8465-79e6487b2887",
        "Task Statistics": [
          {
            "Status": "",
            "Ent./sec (avg.)": "242.01",
            "Added": 0,
            "Ent./sec (pace)": "242.01",
            "Updated": 1000,
            "Failed": "0",
            "Duration": "00:00:04",
            "End time": "2021-06-20 09:08:19.487",
            "Name": "2373be01-f751-47ee-926b-c6e9312aab6e",
            "Succeeded": "1000",
            "Total": "--",
            "Level": "Node",
            "Remaining dur.": "00:00:00",
            "Remaining": "0",
            "Start time": "2021-06-20 09:08:15.355",
            "Unchanged": 0,
            "% Completed": "100"
          },
          {
            "Status": "",
            "Ent./sec (avg.)": "242.01",
            "Added": 0,
            "Ent./sec (pace)": "242.01",
            "Updated": 1000,
            "Failed": "0",
            "Duration": "00:00:04",
            "End time": "2021-06-20 09:08:19.487",
            "Name": "DC1",
            "Succeeded": "1000",
            "Total": "--",
            "Level": "DC",
            "Remaining dur.": "00:00:00",
            "Remaining": "0",
            "Start time": "2021-06-20 09:08:15.355",
            "Unchanged": 0,
            "% Completed": "100"
          },
          {
            "Status": "DONE",
            "Ent./sec (avg.)": "242.01",
            "Added": 0,
            "Ent./sec (pace)": "242.01",
            "Updated": 1000,
            "Failed": "0",
            "Duration": "00:00:04",
            "End time": "2021-06-20 09:08:19.487",
            "Name": "--",
            "Succeeded": "1000",
            "Total": "1000",
            "Level": "Cluster",
            "Remaining dur.": "00:00:00",
            "Remaining": "0",
            "Start time": "2021-06-20 09:08:15.355",
            "Unchanged": 0,
            "% Completed": "100"
          }
        ],
        "Task Status": "running",
        "LU Name": "Customer"
      }
    ],
    "Task Name": "testRefAndEntities",
    "Task Execution ID": 499,
    "Task Reference Statistics": {
      "Customer": {
        "minStartExecutionDate": "Sun Jun 20 09:08:15 UTC 2021",
        "maxEndExecutionDate": "Sun Jun 20 09:08:20 UTC 2021",
        "totNumOfTablesToProcess": 1,
        "numOfProcessedRefTables": 1,
        "numOfCopiedRefTables": 1,
        "numOfFailedRefTables": 0,
        "numOfProcessingRefTables": 0,
        "numberOfNotStartedRefTables": 0
      }
    }
  },
  "errorCode": "SUCCESS",
  "message": null
}
```



#### Completed Task Execution

```json
{
  "result": {
    "Task ID": "300",
    "Task Details": [
      {
        "Fabric Batch ID": "03a1e3da-8492-4106-9671-deaf75792e72",
        "Task Statistics": [
          {
            "Status": "",
            "Ent./sec (avg.)": "196.66",
            "Added": 0,
            "Ent./sec (pace)": "196.66",
            "Updated": 1000,
            "Failed": "0",
            "Duration": "00:00:05",
            "End time": "2021-06-20 09:10:10.799",
            "Name": "2373be01-f751-47ee-926b-c6e9312aab6e",
            "Succeeded": "1000",
            "Total": "--",
            "Level": "Node",
            "Remaining dur.": "00:00:00",
            "Remaining": "0",
            "Start time": "2021-06-20 09:10:05.714",
            "Unchanged": 0,
            "% Completed": "100"
          },
          {
            "Status": "",
            "Ent./sec (avg.)": "196.66",
            "Added": 0,
            "Ent./sec (pace)": "196.66",
            "Updated": 1000,
            "Failed": "0",
            "Duration": "00:00:05",
            "End time": "2021-06-20 09:10:10.799",
            "Name": "DC1",
            "Succeeded": "1000",
            "Total": "--",
            "Level": "DC",
            "Remaining dur.": "00:00:00",
            "Remaining": "0",
            "Start time": "2021-06-20 09:10:05.714",
            "Unchanged": 0,
            "% Completed": "100"
          },
          {
            "Status": "DONE",
            "Ent./sec (avg.)": "196.66",
            "Added": 0,
            "Ent./sec (pace)": "196.66",
            "Updated": 1000,
            "Failed": "0",
            "Duration": "00:00:05",
            "End time": "2021-06-20 09:10:10.799",
            "Name": "--",
            "Succeeded": "1000",
            "Total": "1000",
            "Level": "Cluster",
            "Remaining dur.": "00:00:00",
            "Remaining": "0",
            "Start time": "2021-06-20 09:10:05.714",
            "Unchanged": 0,
            "% Completed": "100"
          }
        ],
        "Task Status": "completed",
        "LU Name": "Customer"
      },
      {
        "Fabric Batch ID": "8224ab0a-b0ed-4f0e-9ef7-bcf5855d021e",
        "Task Statistics": [
          {
            "Status": "",
            "Ent./sec (avg.)": "265.5",
            "Added": 0,
            "Ent./sec (pace)": "265.5",
            "Updated": 2450,
            "Failed": "0",
            "Duration": "00:00:09",
            "End time": "2021-06-20 09:10:55.136",
            "Name": "2373be01-f751-47ee-926b-c6e9312aab6e",
            "Succeeded": "2450",
            "Total": "--",
            "Level": "Node",
            "Remaining dur.": "00:00:00",
            "Remaining": "0",
            "Start time": "2021-06-20 09:10:45.908",
            "Unchanged": 0,
            "% Completed": "100"
          },
          {
            "Status": "",
            "Ent./sec (avg.)": "265.5",
            "Added": 0,
            "Ent./sec (pace)": "265.5",
            "Updated": 2450,
            "Failed": "0",
            "Duration": "00:00:09",
            "End time": "2021-06-20 09:10:55.136",
            "Name": "DC1",
            "Succeeded": "2450",
            "Total": "--",
            "Level": "DC",
            "Remaining dur.": "00:00:00",
            "Remaining": "0",
            "Start time": "2021-06-20 09:10:45.908",
            "Unchanged": 0,
            "% Completed": "100"
          },
          {
            "Status": "DONE",
            "Ent./sec (avg.)": "265.5",
            "Added": 0,
            "Ent./sec (pace)": "265.5",
            "Updated": 2450,
            "Failed": "0",
            "Duration": "00:00:09",
            "End time": "2021-06-20 09:10:55.136",
            "Name": "--",
            "Succeeded": "2450",
            "Total": "2450",
            "Level": "Cluster",
            "Remaining dur.": "00:00:00",
            "Remaining": "0",
            "Start time": "2021-06-20 09:10:45.908",
            "Unchanged": 0,
            "% Completed": "100"
          }
        ],
        "Task Status": "completed",
        "LU Name": "Billing"
      },
      {
        "Fabric Batch ID": "aa292ea2-8b44-41ab-86a1-5e69dd90eca0",
        "Task Statistics": [
          {
            "Status": "",
            "Ent./sec (avg.)": "318.82",
            "Added": 0,
            "Ent./sec (pace)": "318.82",
            "Updated": 3705,
            "Failed": "0",
            "Duration": "00:00:12",
            "End time": "2021-06-20 09:10:57.492",
            "Name": "2373be01-f751-47ee-926b-c6e9312aab6e",
            "Succeeded": "3705",
            "Total": "--",
            "Level": "Node",
            "Remaining dur.": "00:00:00",
            "Remaining": "0",
            "Start time": "2021-06-20 09:10:45.871",
            "Unchanged": 0,
            "% Completed": "100"
          },
          {
            "Status": "",
            "Ent./sec (avg.)": "318.82",
            "Added": 0,
            "Ent./sec (pace)": "318.82",
            "Updated": 3705,
            "Failed": "0",
            "Duration": "00:00:12",
            "End time": "2021-06-20 09:10:57.492",
            "Name": "DC1",
            "Succeeded": "3705",
            "Total": "--",
            "Level": "DC",
            "Remaining dur.": "00:00:00",
            "Remaining": "0",
            "Start time": "2021-06-20 09:10:45.871",
            "Unchanged": 0,
            "% Completed": "100"
          },
          {
            "Status": "DONE",
            "Ent./sec (avg.)": "318.82",
            "Added": 0,
            "Ent./sec (pace)": "318.82",
            "Updated": 3705,
            "Failed": "0",
            "Duration": "00:00:12",
            "End time": "2021-06-20 09:10:57.492",
            "Name": "--",
            "Succeeded": "3705",
            "Total": "3705",
            "Level": "Cluster",
            "Remaining dur.": "00:00:00",
            "Remaining": "0",
            "Start time": "2021-06-20 09:10:45.871",
            "Unchanged": 0,
            "% Completed": "100"
          }
        ],
        "Task Status": "completed",
        "LU Name": "Orders"
      },
      {
        "Fabric Batch ID": "bfc283f2-ee9f-4ca1-bceb-774fc5671b37",
        "Task Statistics": [
          {
            "Status": "",
            "Ent./sec (avg.)": "199.09",
            "Added": 0,
            "Ent./sec (pace)": "199.09",
            "Updated": 480,
            "Failed": "0",
            "Duration": "00:00:02",
            "End time": "2021-06-20 09:10:48.284",
            "Name": "2373be01-f751-47ee-926b-c6e9312aab6e",
            "Succeeded": "480",
            "Total": "--",
            "Level": "Node",
            "Remaining dur.": "00:00:00",
            "Remaining": "0",
            "Start time": "2021-06-20 09:10:45.873",
            "Unchanged": 0,
            "% Completed": "100"
          },
          {
            "Status": "",
            "Ent./sec (avg.)": "199.09",
            "Added": 0,
            "Ent./sec (pace)": "199.09",
            "Updated": 480,
            "Failed": "0",
            "Duration": "00:00:02",
            "End time": "2021-06-20 09:10:48.284",
            "Name": "DC1",
            "Succeeded": "480",
            "Total": "--",
            "Level": "DC",
            "Remaining dur.": "00:00:00",
            "Remaining": "0",
            "Start time": "2021-06-20 09:10:45.873",
            "Unchanged": 0,
            "% Completed": "100"
          },
          {
            "Status": "DONE",
            "Ent./sec (avg.)": "199.09",
            "Added": 0,
            "Ent./sec (pace)": "199.09",
            "Updated": 480,
            "Failed": "0",
            "Duration": "00:00:02",
            "End time": "2021-06-20 09:10:48.284",
            "Name": "--",
            "Succeeded": "480",
            "Total": "480",
            "Level": "Cluster",
            "Remaining dur.": "00:00:00",
            "Remaining": "0",
            "Start time": "2021-06-20 09:10:45.873",
            "Unchanged": 0,
            "% Completed": "100"
          }
        ],
        "Task Status": "completed",
        "LU Name": "Collection"
      }
    ],
    "Task Name": "testRefAndEntities",
    "Task Execution ID": 500,
    "Task Reference Statistics": {
      "Customer": {
        "minStartExecutionDate": "Sun Jun 20 09:10:05 UTC 2021",
        "maxEndExecutionDate": "Sun Jun 20 09:10:12 UTC 2021",
        "totNumOfTablesToProcess": 1,
        "numOfProcessedRefTables": 1,
        "numOfCopiedRefTables": 1,
        "numOfFailedRefTables": 0,
        "numOfProcessingRefTables": 0,
        "numberOfNotStartedRefTables": 0
      }
    }
  },
  "errorCode": "SUCCESS",
  "message": null
}
```

## Get the Execution Monitor Details of a Task Execution

### API URL

/executionMonitorDetails

### HTTP Method

POST

### API Category

TDM_ExecutionMonitor

### API Description

Returns the details that are displayed in the [Execution Summary & Monitor](/articles/TDM/tdm_gui/26b_task_execution_monitor.md) window for a given task execution, in a single call. All the sections of the output describe the same snapshot of the execution.

The output has the following sections. Each section has its own **errorCode** and **message**, and its **result** is null if the section failed:

- **history** — the summary of the task execution and a record for each LU, table-level process, and pre or post execution process of the execution, with its status and statistics.
- **migrateStatus** — the Fabric batch status (mode S) of the batch processes of the execution that have not ended yet. The result is null when all the batch processes have ended.
- **referenceStats** — the statistics of the tables processed by the execution, by batch, interface, schema and table.

The top-level errorCode is FAILED if any section failed.

### API Input

<table width="900pxl">
<tbody>
<tr>
<td width="200pxl"><strong>Param Name</strong></td>
<td width="200pxl"><strong>Mandatory</strong></td>
<td width="500pxl"><strong>Description</strong></td>
</tr>
<tr>
<td valign="top"><strong>taskExecutionId</strong></td>
<td valign="top">Yes</td>
<td valign="top">The task execution ID.</td>
</tr>
</tbody>
</table>

### API Input Example

```json
{
  "taskExecutionId": 4
}
```

### API Output Example

The following example shows the structure of the output:

```json
{
  "result": {
    "history": {
      "summary": { },
      "result": [ ],
      "errorCode": "SUCCESS",
      "message": null
    },
    "migrateStatus": {
      "result": null,
      "errorCode": "SUCCESS",
      "message": null
    },
    "referenceStats": {
      "result": { "batches": [ ] },
      "errorCode": "SUCCESS",
      "message": null
    }
  },
  "errorCode": "SUCCESS",
  "message": null
}
```

  [![Previous](/articles/images/Previous.png)](01_tdm_basic_task_execution_flow.md)

