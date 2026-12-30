# Get Task Execution Details APIs

## Get the List of Previous Executions on a Given Task ID

### API URL

/task/{taskId}/summary

### HTTP Method

GET

### API Category

TDM_Tasks

### API Description

Returns the list of executions of the input task, based on the input filtering parameters. Returns one summary record for each execution.

### API Input

<table width="900pxl">
<tbody>
<tr>
<td width="200pxl"><strong>Param Name</strong></td>
<td width="200pxl">
<p><strong>Mandatory</strong></p>
</td>
<td width="500pxl">
<p><strong>Description</strong></p>
</td>
</tr>
<tr>
<td valign="top">
<p><strong>taskId</strong></p>
</td>
<td valign="top" width="200">
<p>Yes</p>
</td>
<td valign="top" width="251">
<p>The task&rsquo;s unique identifier.</p>
</td>
</tr>
<tr>
<td valign="top">
<p><strong>numberOfExecutions</strong></p>
</td>
<td valign="top" width="200">
<p>No</p>
</td>
<td width="251">
<p>The parameter can be set to limit the output to the latest X executions. For example, when this parameter is set to 3, the API returns the last 3 task executions.</p>
</td>
</tr>
<tr>
<td valign="top">
<p><strong> userId</strong></p>
</td>
<td>
<p>No</p>
</td>
<td valign="top">
<p>When populated, the API returns the task executions made by the user associated with this userId only.</p>
</td>
</tr>
</tbody>
</table>

### API Input Example

```
http://localhost:3213/api/task/293/summary
```

```
http://10.21.2.69:3213/api/task/2/summary?numberOfExecutions=4&userId=joe
```

### API Output Example

```json
{
  "result": [
    {
      "be_id": 10,
      "environment_id": 10,
      "tot_num_of_succeeded_post_executions": 0,
      "task_execution_id": 487,
      "task_id": 293,
      "source_environment_id": 9,
      "version_datetime": "2021-06-16 15:35:01.947",
      "execution_status": "completed",
      "source_env_name": "SRC",
      "tot_num_of_processed_root_entities": 50,
      "fabric_environment_name": null,
      "environment_name": "TAR",
      "tot_num_of_failed_ref_tables": 0,
      "start_execution_time": "2021-06-16 15:35:12.000",
      "tot_num_of_processed_post_executions": 0,
      "creation_date": "2021-06-16 15:35:01.949",
      "tot_num_of_copied_root_entities": 50,
      "be_name": "CUSTOMER",
      "tot_num_of_copied_ref_tables": 0,
      "update_date": "2021-06-16 15:35:32.580",
      "tot_num_of_failed_post_executions": 0,
      "version_expiration_date": null,
      "end_execution_time": "2021-06-16 15:35:28.000",
      "tot_num_of_processed_ref_tables": 0,
      "task_type": "LOAD",
      "tot_num_of_failed_root_entities": 0,
      "task_executed_by": "joe"
    },
    {
      "be_id": 10,
      "environment_id": 10,
      "tot_num_of_succeeded_post_executions": 0,
      "task_execution_id": 488,
      "task_id": 293,
      "source_environment_id": 9,
      "version_datetime": "2021-06-16 15:36:00.055",
      "execution_status": "completed",
      "source_env_name": "SRC",
      "tot_num_of_processed_root_entities": 50,
      "fabric_environment_name": null,
      "environment_name": "TAR",
      "tot_num_of_failed_ref_tables": 0,
      "start_execution_time": "2021-06-16 15:36:02.000",
      "tot_num_of_processed_post_executions": 0,
      "creation_date": "2021-06-16 15:36:00.058",
      "tot_num_of_copied_root_entities": 50,
      "be_name": "CUSTOMER",
      "tot_num_of_copied_ref_tables": 0,
      "update_date": "2021-06-16 15:36:33.832",
      "tot_num_of_failed_post_executions": 0,
      "version_expiration_date": null,
      "end_execution_time": "2021-06-16 15:36:27.000",
      "tot_num_of_processed_ref_tables": 0,
      "task_type": "LOAD",
      "tot_num_of_failed_root_entities": 0,
      "task_executed_by": "joe"
    },
    {
      "be_id": 10,
      "environment_id": 10,
      "tot_num_of_succeeded_post_executions": 0,
      "task_execution_id": 489,
      "task_id": 293,
      "source_environment_id": 9,
      "version_datetime": "2021-06-16 15:51:39.623",
      "execution_status": "completed",
      "source_env_name": "SRC",
      "tot_num_of_processed_root_entities": 50,
      "fabric_environment_name": null,
      "environment_name": "TAR",
      "tot_num_of_failed_ref_tables": 0,
      "start_execution_time": "2021-06-16 15:51:45.000",
      "tot_num_of_processed_post_executions": 0,
      "creation_date": "2021-06-16 15:51:39.625",
      "tot_num_of_copied_root_entities": 50,
      "be_name": "CUSTOMER",
      "tot_num_of_copied_ref_tables": 0,
      "update_date": "2021-06-16 15:52:07.418",
      "tot_num_of_failed_post_executions": 0,
      "version_expiration_date": null,
      "end_execution_time": "2021-06-16 15:52:00.000",
      "tot_num_of_processed_ref_tables": 0,
      "task_type": "LOAD",
      "tot_num_of_failed_root_entities": 0,
      "task_executed_by": "joe"
    }
  ],
  "errorCode": "SUCCESS",
  "message": null
}
```

## Get the Summary Execution Details on Last Execution

The **wsTaskMonitor** API can be used to monitor a task execution or get the information of the last execution (if the last  execution ended).

Click [here](05_task_execution_monitoring_API.md) for more details about this API.

### API Output Example

#### Completed Task Execution



```json
{
  "result": {
    "Task ID": "293",
    "Task Details": [
      {
        "Fabric Batch ID": "07d813fa-1585-4380-ac19-1920d7074f54",
        "Task Statistics": [
          {
            "Status": "",
            "Ent./sec (avg.)": "25.6",
            "Ent./sec (pace)": "25.6",
            "Failed": "0",
            "Duration": "00:00:02",
            "End time": "2021-06-16 15:36:04.447",
            "Name": "2373be01-f751-47ee-926b-c6e9312aab6e",
            "Succeeded": "50",
            "Total": "--",
            "Level": "Node",
            "Remaining dur.": "00:00:00",
            "Remaining": "0",
            "Start time": "2021-06-16 15:36:02.494",
            "% Completed": "100"
          },
          {
            "Status": "",
            "Ent./sec (avg.)": "25.6",
            "Ent./sec (pace)": "25.6",
            "Failed": "0",
            "Duration": "00:00:02",
            "End time": "2021-06-16 15:36:04.447",
            "Name": "DC1",
            "Succeeded": "50",
            "Total": "--",
            "Level": "DC",
            "Remaining dur.": "00:00:00",
            "Remaining": "0",
            "Start time": "2021-06-16 15:36:02.494",
            "% Completed": "100"
          },
          {
            "Status": "DONE",
            "Ent./sec (avg.)": "25.6",
            "Ent./sec (pace)": "25.6",
            "Failed": "0",
            "Duration": "00:00:02",
            "End time": "2021-06-16 15:36:04.447",
            "Name": "--",
            "Succeeded": "50",
            "Total": "50",
            "Level": "Cluster",
            "Remaining dur.": "00:00:00",
            "Remaining": "0",
            "Start time": "2021-06-16 15:36:02.494",
            "% Completed": "100"
          }
        ],
        "Task Status": "completed",
        "LU Name": "Customer"
      },
      {
        "Fabric Batch ID": "5f5958d1-83e4-45cd-a64c-ce4a845ee183",
        "Task Statistics": [
          {
            "Status": "",
            "Ent./sec (avg.)": "22.04",
            "Ent./sec (pace)": "22.04",
            "Failed": "0",
            "Duration": "00:00:01",
            "End time": "2021-06-16 15:36:24.017",
            "Name": "2373be01-f751-47ee-926b-c6e9312aab6e",
            "Succeeded": "32",
            "Total": "--",
            "Level": "Node",
            "Remaining dur.": "00:00:00",
            "Remaining": "0",
            "Start time": "2021-06-16 15:36:22.565",
            "% Completed": "100"
          },
          {
            "Status": "",
            "Ent./sec (avg.)": "22.04",
            "Ent./sec (pace)": "22.04",
            "Failed": "0",
            "Duration": "00:00:01",
            "End time": "2021-06-16 15:36:24.017",
            "Name": "DC1",
            "Succeeded": "32",
            "Total": "--",
            "Level": "DC",
            "Remaining dur.": "00:00:00",
            "Remaining": "0",
            "Start time": "2021-06-16 15:36:22.565",
            "% Completed": "100"
          },
          {
            "Status": "DONE",
            "Ent./sec (avg.)": "22.04",
            "Ent./sec (pace)": "22.04",
            "Failed": "0",
            "Duration": "00:00:01",
            "End time": "2021-06-16 15:36:24.017",
            "Name": "--",
            "Succeeded": "32",
            "Total": "32",
            "Level": "Cluster",
            "Remaining dur.": "00:00:00",
            "Remaining": "0",
            "Start time": "2021-06-16 15:36:22.565",
            "% Completed": "100"
          }
        ],
        "Task Status": "completed",
        "LU Name": "Collection"
      },
      {
        "Fabric Batch ID": "8182b3ab-0b1d-4a18-89b9-82913772dc76",
        "Task Statistics": [
          {
            "Status": "",
            "Ent./sec (avg.)": "20.61",
            "Ent./sec (pace)": "20.61",
            "Failed": "0",
            "Duration": "00:00:05",
            "End time": "2021-06-16 15:36:27.163",
            "Name": "2373be01-f751-47ee-926b-c6e9312aab6e",
            "Succeeded": "95",
            "Total": "--",
            "Level": "Node",
            "Remaining dur.": "00:00:00",
            "Remaining": "0",
            "Start time": "2021-06-16 15:36:22.554",
            "% Completed": "100"
          },
          {
            "Status": "",
            "Ent./sec (avg.)": "20.61",
            "Ent./sec (pace)": "20.61",
            "Failed": "0",
            "Duration": "00:00:05",
            "End time": "2021-06-16 15:36:27.163",
            "Name": "DC1",
            "Succeeded": "95",
            "Total": "--",
            "Level": "DC",
            "Remaining dur.": "00:00:00",
            "Remaining": "0",
            "Start time": "2021-06-16 15:36:22.554",
            "% Completed": "100"
          },
          {
            "Status": "DONE",
            "Ent./sec (avg.)": "20.61",
            "Ent./sec (pace)": "20.61",
            "Failed": "0",
            "Duration": "00:00:05",
            "End time": "2021-06-16 15:36:27.163",
            "Name": "--",
            "Succeeded": "95",
            "Total": "95",
            "Level": "Cluster",
            "Remaining dur.": "00:00:00",
            "Remaining": "0",
            "Start time": "2021-06-16 15:36:22.554",
            "% Completed": "100"
          }
        ],
        "Task Status": "completed",
        "LU Name": "Billing"
      },
      {
        "Fabric Batch ID": "d854ac07-6d00-4a89-9ae9-797f74c8b51b",
        "Task Statistics": [
          {
            "Status": "",
            "Ent./sec (avg.)": "30.28",
            "Ent./sec (pace)": "30.28",
            "Failed": "0",
            "Duration": "00:00:05",
            "End time": "2021-06-16 15:36:27.445",
            "Name": "2373be01-f751-47ee-926b-c6e9312aab6e",
            "Succeeded": "148",
            "Total": "--",
            "Level": "Node",
            "Remaining dur.": "00:00:00",
            "Remaining": "0",
            "Start time": "2021-06-16 15:36:22.557",
            "% Completed": "100"
          },
          {
            "Status": "",
            "Ent./sec (avg.)": "30.28",
            "Ent./sec (pace)": "30.28",
            "Failed": "0",
            "Duration": "00:00:05",
            "End time": "2021-06-16 15:36:27.445",
            "Name": "DC1",
            "Succeeded": "148",
            "Total": "--",
            "Level": "DC",
            "Remaining dur.": "00:00:00",
            "Remaining": "0",
            "Start time": "2021-06-16 15:36:22.557",
            "% Completed": "100"
          },
          {
            "Status": "DONE",
            "Ent./sec (avg.)": "30.28",
            "Ent./sec (pace)": "30.28",
            "Failed": "0",
            "Duration": "00:00:05",
            "End time": "2021-06-16 15:36:27.445",
            "Name": "--",
            "Succeeded": "148",
            "Total": "148",
            "Level": "Cluster",
            "Remaining dur.": "00:00:00",
            "Remaining": "0",
            "Start time": "2021-06-16 15:36:22.557",
            "% Completed": "100"
          }
        ],
        "Task Status": "completed",
        "LU Name": "Orders"
      }
    ],
    "Task Name": "createTaskByTester",
    "Task Execution ID": 488
  },
  "errorCode": "SUCCESS",
  "message": null
}
```



## Get the Summary Execution info of each LU and Post Execution process of a Given Task Execution ID 

### API URL

/task/{taskExeId}/history

### HTTP Method

GET

### API Category

TDM_Tasks

### API Description

Returns the list of all executed Logical Units and Post Execution Processes of the input task execution id.

### API Input

- taskExeId

### API Input Example

```
http://localhost:3213/api/task/488/history
```

### API Output

The API output includes the following objects:

- **summary** - general information about the task execution: source and target environment names, BE name, the user who executed the task, task type, start and end time, and task title.
- **result** - a list of records, one record for each executed Logical Unit and Post Execution Process of the task execution. Each record includes the execution status and statistics of the LU or process, such as the execution mode, Fabric execution ID (batch ID), number of processed, copied and failed entities, selection method, and the LU's parent LU and system (product).

### API Output Example

```json
{
  "summary": {
    "source_environment_name": "Production",
    "target_environment_name": "Production",
    "be_name": "Customer",
    "task_executed_by": "admin",
    "task_type_label": "Extract",
    "start_time": "2026-05-26 09:00:07.04126",
    "end_time": "2026-05-26 09:00:40.055341",
    "task_title": "Extract entities"
  },
  "result": [
    {
      "task_execution_id": 312,
      "execution_status": "completed",
      "execution_mode": "HORIZONTAL",
      "fabric_execution_id": "Extract entities_8bdc486e-5fa3-41e",
      "num_of_entities": 5,
      "num_of_copied_entities": 5,
      "num_of_failed_entities": 0,
      "num_of_processed_entities": 5,
      "refcount": 0,
      "start_execution_time": "2026-05-26 09:00:07.04126",
      "end_execution_time": "2026-05-26 09:00:40.055341",
      "source_env_name": "Production",
      "environment_name": "Production",
      "selection_method": "ALL",
      "creation_date": "2026-05-26 08:59:57.103",
      "sync_mode": "ON",
      "lu_name": "Customer",
      "lu_id": 1,
      "product_name": "CRM",
      "product_description": "CRM Application",
      "process_id": 0
    },
    {
      "task_execution_id": 312,
      "execution_status": "completed",
      "execution_mode": "HORIZONTAL",
      "num_of_entities": 17,
      "num_of_copied_entities": 17,
      "num_of_failed_entities": 0,
      "num_of_processed_entities": 17,
      "refcount": 0,
      "start_execution_time": "2026-05-26 09:00:12.218769",
      "end_execution_time": "2026-05-26 09:00:40.055341",
      "source_env_name": "Production",
      "environment_name": "Production",
      "selection_method": "ALL",
      "creation_date": "2026-05-26 08:59:57.103",
      "sync_mode": "ON",
      "lu_name": "Billing",
      "lu_id": 2,
      "lu_parent_id": 1,
      "lu_parent_name": "Customer",
      "product_name": "Billing",
      "product_description": "Billing Application",
      "process_id": 0
    }
  ],
  "errorCode": "SUCCESS"
}
```



## Get the List of Copied and Failed Entities and Reference Tables of a Given Task Execution ID

### API URL

/taskStats

### HTTP Method

POST

### API Category

TDM_Tasks

### API Description

Gets the task execution details:

- List of copied and Failed Entities.
- Task's Logical Units hierarchy tree.
- List of copied and failed reference tables.

The information can be retrieved on the following levels based on the input BODY request parameters:

- Get the execution details of the root Logical Unit
- Get the execution details of a selected Logical Unit
- Get the execution details of a selected Logical Unit and entity ID

### API Input

- Request BODY:

  ```json
  {
    "targetId": 0,
    "parentTargetId": 0,
    "taskExecutionId": "string",
    "lu_name": "string",
    "entityId": 0,
    "type": "string"
  }
  ```

- The **taskExecutionId** parameter is mandatory. Other parameters are optional.

- The **type** is an optional attribute to filter the returned data when the **luName** attribute is populated, but the **targetId**, **parentTargetId**, and **entityId** attributes are not populated. The **type** can be populated by the following values:

  - Copied entities per execution
  - Completed with errors entities per execution
  - Failed entities per execution
  - Copied Reference per execution
  - Completed with errors Reference per execution
  - Failed Reference per execution 

- The **targetId** is the target ID of an entity of the selected LU. When it is populated, the API returns the information of this entity.

- The **entityId** is a search value. For entity-based tasks, populate it with the full source ID or the full target ID of the entity. For table-level tasks, populate it with the full table name; the search of a table name is not case-sensitive.
  
  

### API Request BODY Examples

#### Get the Information on the Task's Root LU 

```json
{
  "taskExecutionId": "490"
}
```

#### Get the Information on a Selected Task's LU

```json
{
  "taskExecutionId": "490",  
  "lu_name": "Billing"
}
```

#### Get the Information on a Selected Task's LU and Entity ID

```json
{
 "taskExecutionId": "490",
 "lu_name": "Billing",
 "targetId": "102"
}
```

#### Get the List of Children Entities Related to a Given Parent ID

```json
{
  "parentTargetId": "36",
  "taskExecutionId": "490",
  "lu_name": "Billing"
}
```

#### Search for an Entity by its Entity ID

```json
{
  "entityId": "36",
  "taskExecutionId": "490",
  "lu_name": "Billing"
}
```

#### Get the Failed Entities of a Selected Task's LU

```json
{
  "type": "Failed entities per execution",
  "taskExecutionId": "448",
  "lu_name": "Collection"
}
```



### API Output

The **result** of the API output has the following attributes:

- **data** — the lists of entities and tables of the selected LU, by type: *Copied entities per execution*, *Completed with errors entities per execution*, *Failed entities per execution*, *Copied Reference per execution*, *Completed with errors Reference per execution* and *Failed Reference per execution*. Each list has the number of its items (**NoOfEntities**) and the items (**entitiesList**). A *completed with errors* entity is an entity whose own processing completed, but some of the entities in its hierarchy failed. A *completed with errors* table is a table that was processed, but some of its records failed.
  - Each failed entity has an **errorMsg** attribute with the full error and an **errorMsgDisplay** attribute with a short, readable error message.
  - Each table has the following attributes: **RefTableStatus** (completed, completed with errors or failed), **BatchId**, **errorMsg** and **errorMsgDisplay**. A failed table also has **errorCount** (the total number of errors of the table), and **errorMsgList** and **errorMsgListDisplay** (up to 5 error messages, the most frequent first).
  - The number of returned items in each list is limited by the **MAX_NUMBER_OF_ENTITIES_IN_LIST** [general parameter](/articles/TDM/tdm_configuration/02_tdmdb_general_parameters.md#parameters-that-replaced-fabric-globals).
- **luTree** — the LU hierarchy of the task execution. Each LU has a **worstStatus** attribute: the worst status of the LU across its entities and tables (failed, completed with errors or completed).
- **executionSummary** — indicates whether the execution has entities (**entitiesInd**), tables (**tablesInd**) and completed with errors items (**completedWithErrorsInd**), and the worst status of each LU (**luWorstStatus**). It is not returned when the **type** is populated.
- **tableLevelInd** — true for a table-level task execution.

If the task execution has not been synchronized into the TDM LU yet, the API returns the **SYNC_IN_PROGRESS** errorCode with an explanatory message, and the result is null. Call the API again later.

### API Output Example

#### Get the Information on the Task's Root LU

```json
{
  "result": {
    "luTree": [
      {
        "isRoot": true,
        "test": true,
        "hasChildren": true,
        "collapsed": true,
        "lu_name": "Customer",
        "task_execution_id": 490,
        "count": 3,
        "lu_id": 20,
        "test1": true,
        "lu_status": "completed",
        "selected": true,
        "status": "completed"
      }
    ],
    "data": {
      "Copied entities per execution": {
        "entitiesList": [
          {
            "sourceId": "36",
            "parentLuName": "",
            "parentTargetId": "",
            "targetId": "36",
            "copyEntityStatus": "Copied",
            "luName": "Customer",
            "parentSourceId": "",
            "copyHierarchyStatus": "Copied",
            "rootSourceId": "36",
            "rootTargetId": "36"
          },
          {
            "sourceId": "532",
            "parentLuName": "",
            "parentTargetId": "",
            "targetId": "532",
            "copyEntityStatus": "Copied",
            "luName": "Customer",
            "parentSourceId": "",
            "copyHierarchyStatus": "Copied",
            "rootSourceId": "532",
            "rootTargetId": "532"
          },
          {
            "sourceId": "577",
            "parentLuName": "",
            "parentTargetId": "",
            "targetId": "577",
            "copyEntityStatus": "Copied",
            "luName": "Customer",
            "parentSourceId": "",
            "copyHierarchyStatus": "Copied",
            "rootSourceId": "577",
            "rootTargetId": "577"
          },
          {
            "sourceId": "627",
            "parentLuName": "",
            "parentTargetId": "",
            "targetId": "627",
            "copyEntityStatus": "Copied",
            "luName": "Customer",
            "parentSourceId": "",
            "copyHierarchyStatus": "Copied",
            "rootSourceId": "627",
            "rootTargetId": "627"
          },
          {
            "sourceId": "794",
            "parentLuName": "",
            "parentTargetId": "",
            "targetId": "794",
            "copyEntityStatus": "Copied",
            "luName": "Customer",
            "parentSourceId": "",
            "copyHierarchyStatus": "Copied",
            "rootSourceId": "794",
            "rootTargetId": "794"
          }
        ],
        "NoOfEntities": "5"
      },
      "Failed entities per execution": {
        "entitiesList": [],
        "NoOfEntities": "0"
      },
      "Copied Reference per execution": {
        "entitiesList": [],
        "NoOfEntities": 0
      },
      "Failed Reference per execution": {
        "entitiesList": [],
        "NoOfEntities": 0
      },
      "Roots Status": {
        "Customer": "completed"
      }
    }
  },
  "errorCode": "SUCCESS",
  "message": null
}
```

#### Get the Information on a Selected Task's LU

```json
{
  "result": {
    "data": {
      "Copied entities per execution": {
        "entitiesList": [
          {
            "sourceId": "102",
            "parentLuName": "Customer",
            "parentTargetId": "36",
            "targetId": "102",
            "copyEntityStatus": "Copied",
            "luName": "Billing",
            "parentSourceId": "36",
            "copyHierarchyStatus": "Copied",
            "rootSourceId": "36",
            "rootTargetId": "36"
          },
          {
            "sourceId": "103",
            "parentLuName": "Customer",
            "parentTargetId": "36",
            "targetId": "103",
            "copyEntityStatus": "Copied",
            "luName": "Billing",
            "parentSourceId": "36",
            "copyHierarchyStatus": "Copied",
            "rootSourceId": "36",
            "rootTargetId": "36"
          },
          {
            "sourceId": "104",
            "parentLuName": "Customer",
            "parentTargetId": "36",
            "targetId": "104",
            "copyEntityStatus": "Copied",
            "luName": "Billing",
            "parentSourceId": "36",
            "copyHierarchyStatus": "Copied",
            "rootSourceId": "36",
            "rootTargetId": "36"
          },
          {
            "sourceId": "105",
            "parentLuName": "Customer",
            "parentTargetId": "36",
            "targetId": "105",
            "copyEntityStatus": "Copied",
            "luName": "Billing",
            "parentSourceId": "36",
            "copyHierarchyStatus": "Copied",
            "rootSourceId": "36",
            "rootTargetId": "36"
          },
          {
            "sourceId": "106",
            "parentLuName": "Customer",
            "parentTargetId": "36",
            "targetId": "106",
            "copyEntityStatus": "Copied",
            "luName": "Billing",
            "parentSourceId": "36",
            "copyHierarchyStatus": "Copied",
            "rootSourceId": "36",
            "rootTargetId": "36"
          },
          {
            "sourceId": "1324",
            "parentLuName": "Customer",
            "parentTargetId": "532",
            "targetId": "1324",
            "copyEntityStatus": "Copied",
            "luName": "Billing",
            "parentSourceId": "532",
            "copyHierarchyStatus": "Copied",
            "rootSourceId": "532",
            "rootTargetId": "532"
          },
          {
            "sourceId": "1325",
            "parentLuName": "Customer",
            "parentTargetId": "532",
            "targetId": "1325",
            "copyEntityStatus": "Copied",
            "luName": "Billing",
            "parentSourceId": "532",
            "copyHierarchyStatus": "Copied",
            "rootSourceId": "532",
            "rootTargetId": "532"
          },
          {
            "sourceId": "1326",
            "parentLuName": "Customer",
            "parentTargetId": "532",
            "targetId": "1326",
            "copyEntityStatus": "Copied",
            "luName": "Billing",
            "parentSourceId": "532",
            "copyHierarchyStatus": "Copied",
            "rootSourceId": "532",
            "rootTargetId": "532"
          },
          {
            "sourceId": "1429",
            "parentLuName": "Customer",
            "parentTargetId": "577",
            "targetId": "1429",
            "copyEntityStatus": "Copied",
            "luName": "Billing",
            "parentSourceId": "577",
            "copyHierarchyStatus": "Copied",
            "rootSourceId": "577",
            "rootTargetId": "577"
          },
          {
            "sourceId": "1430",
            "parentLuName": "Customer",
            "parentTargetId": "577",
            "targetId": "1430",
            "copyEntityStatus": "Copied",
            "luName": "Billing",
            "parentSourceId": "577",
            "copyHierarchyStatus": "Copied",
            "rootSourceId": "577",
            "rootTargetId": "577"
          },
          {
            "sourceId": "1431",
            "parentLuName": "Customer",
            "parentTargetId": "577",
            "targetId": "1431",
            "copyEntityStatus": "Copied",
            "luName": "Billing",
            "parentSourceId": "577",
            "copyHierarchyStatus": "Copied",
            "rootSourceId": "577",
            "rootTargetId": "577"
          },
          {
            "sourceId": "1432",
            "parentLuName": "Customer",
            "parentTargetId": "577",
            "targetId": "1432",
            "copyEntityStatus": "Copied",
            "luName": "Billing",
            "parentSourceId": "577",
            "copyHierarchyStatus": "Copied",
            "rootSourceId": "577",
            "rootTargetId": "577"
          },
          {
            "sourceId": "1537",
            "parentLuName": "Customer",
            "parentTargetId": "627",
            "targetId": "1537",
            "copyEntityStatus": "Copied",
            "luName": "Billing",
            "parentSourceId": "627",
            "copyHierarchyStatus": "Copied",
            "rootSourceId": "627",
            "rootTargetId": "627"
          },
          {
            "sourceId": "1538",
            "parentLuName": "Customer",
            "parentTargetId": "627",
            "targetId": "1538",
            "copyEntityStatus": "Copied",
            "luName": "Billing",
            "parentSourceId": "627",
            "copyHierarchyStatus": "Copied",
            "rootSourceId": "627",
            "rootTargetId": "627"
          },
          {
            "sourceId": "1965",
            "parentLuName": "Customer",
            "parentTargetId": "794",
            "targetId": "1965",
            "copyEntityStatus": "Copied",
            "luName": "Billing",
            "parentSourceId": "794",
            "copyHierarchyStatus": "Copied",
            "rootSourceId": "794",
            "rootTargetId": "794"
          },
          {
            "sourceId": "1966",
            "parentLuName": "Customer",
            "parentTargetId": "794",
            "targetId": "1966",
            "copyEntityStatus": "Copied",
            "luName": "Billing",
            "parentSourceId": "794",
            "copyHierarchyStatus": "Copied",
            "rootSourceId": "794",
            "rootTargetId": "794"
          },
          {
            "sourceId": "1967",
            "parentLuName": "Customer",
            "parentTargetId": "794",
            "targetId": "1967",
            "copyEntityStatus": "Copied",
            "luName": "Billing",
            "parentSourceId": "794",
            "copyHierarchyStatus": "Copied",
            "rootSourceId": "794",
            "rootTargetId": "794"
          }
        ],
        "NoOfEntities": "17"
      },
      "Failed entities per execution": {
        "entitiesList": [],
        "NoOfEntities": "0"
      },
      "Copied Reference per execution": {
        "entitiesList": [],
        "NoOfEntities": 0
      },
      "Failed Reference per execution": {
        "entitiesList": [],
        "NoOfEntities": 0
      },
      "Roots Status": {
        "Customer": "completed"
      }
    }
  },
  "errorCode": "SUCCESS",
  "message": null
}
```



```json
{
  "result": {
    "data": {
      "Copied entities per execution": {
        "entitiesList": [],
        "NoOfEntities": "0"
      },
      "Failed entities per execution": {
        "entitiesList": [
          {
            "sourceId": "142",
            "parentLuName": "Customer",
            "parentTargetId": "311",
            "targetId": "142",
            "copyEntityStatus": "Failed",
            "Full Error Path": [
              {
                "parentLuName": "Customer",
                "luStatus": "Failed",
                "luName": "Collection",
                "entityStatus": "Failed"
              }
            ],
            "luName": "Collection",
            "parentSourceId": "311",
            "copyHierarchyStatus": "Failed",
            "rootSourceId": "311",
            "rootTargetId": "311",
            "errorMsg": [
              "Flow: InitiateTDMLoad Level: 8 Stage: Get Instance From Fabric Actor: Get Entity  InnerFlowException: Flow: TAR_COLLECTION.populationTar_Collection Level: 2 Stage: Source Actor: Query  class org.postgresql.util.PSQLException Cause: ERROR: relation \"public.collection\" does not exist\n  Position: 43",
              "Flow: TAR_COLLECTION.populationTar_Collection Level: 2 Stage: Source Actor: Query  class org.postgresql.util.PSQLException Cause: ERROR: relation \"public.collection\" does not exist\n  Position: 43 from population [LU:Collection, TABLE:TAR_COLLECTION, POPULATION:populationTar_Collection.flow]\nGET ?.?"
            ]
          },
          {
            "sourceId": "194",
            "parentLuName": "Customer",
            "parentTargetId": "409",
            "targetId": "194",
            "copyEntityStatus": "Failed",
            "Full Error Path": [
              {
                "parentLuName": "Customer",
                "luStatus": "Failed",
                "luName": "Collection",
                "entityStatus": "Failed"
              }
            ],
            "luName": "Collection",
            "parentSourceId": "409",
            "copyHierarchyStatus": "Failed",
            "rootSourceId": "409",
            "rootTargetId": "409",
            "errorMsg": [
              "Flow: InitiateTDMLoad Level: 8 Stage: Get Instance From Fabric Actor: Get Entity  InnerFlowException: Flow: TAR_COLLECTION.populationTar_Collection Level: 2 Stage: Source Actor: Query  class org.postgresql.util.PSQLException Cause: ERROR: relation \"public.collection\" does not exist\n  Position: 43",
              "Flow: TAR_COLLECTION.populationTar_Collection Level: 2 Stage: Source Actor: Query  class org.postgresql.util.PSQLException Cause: ERROR: relation \"public.collection\" does not exist\n  Position: 43 from population [LU:Collection, TABLE:TAR_COLLECTION, POPULATION:populationTar_Collection.flow]\nGET ?.?"
            ]
          },
          {
            "sourceId": "261",
            "parentLuName": "Customer",
            "parentTargetId": "545",
            "targetId": "261",
            "copyEntityStatus": "Failed",
            "Full Error Path": [
              {
                "parentLuName": "Customer",
                "luStatus": "Failed",
                "luName": "Collection",
                "entityStatus": "Failed"
              }
            ],
            "luName": "Collection",
            "parentSourceId": "545",
            "copyHierarchyStatus": "Failed",
            "rootSourceId": "545",
            "rootTargetId": "545",
            "errorMsg": [
              "Flow: InitiateTDMLoad Level: 8 Stage: Get Instance From Fabric Actor: Get Entity  InnerFlowException: Flow: TAR_COLLECTION.populationTar_Collection Level: 2 Stage: Source Actor: Query  class org.postgresql.util.PSQLException Cause: ERROR: relation \"public.collection\" does not exist\n  Position: 43",
              "Flow: TAR_COLLECTION.populationTar_Collection Level: 2 Stage: Source Actor: Query  class org.postgresql.util.PSQLException Cause: ERROR: relation \"public.collection\" does not exist\n  Position: 43 from population [LU:Collection, TABLE:TAR_COLLECTION, POPULATION:populationTar_Collection.flow]\nGET ?.?"
            ]
          },
          {
            "sourceId": "291",
            "parentLuName": "Customer",
            "parentTargetId": "597",
            "targetId": "291",
            "copyEntityStatus": "Failed",
            "Full Error Path": [
              {
                "parentLuName": "Customer",
                "luStatus": "Failed",
                "luName": "Collection",
                "entityStatus": "Failed"
              }
            ],
            "luName": "Collection",
            "parentSourceId": "597",
            "copyHierarchyStatus": "Failed",
            "rootSourceId": "597",
            "rootTargetId": "597",
            "errorMsg": [
              "Flow: InitiateTDMLoad Level: 8 Stage: Get Instance From Fabric Actor: Get Entity  InnerFlowException: Flow: TAR_COLLECTION.populationTar_Collection Level: 2 Stage: Source Actor: Query  class org.postgresql.util.PSQLException Cause: ERROR: relation \"public.collection\" does not exist\n  Position: 43",
              "Flow: TAR_COLLECTION.populationTar_Collection Level: 2 Stage: Source Actor: Query  class org.postgresql.util.PSQLException Cause: ERROR: relation \"public.collection\" does not exist\n  Position: 43 from population [LU:Collection, TABLE:TAR_COLLECTION, POPULATION:populationTar_Collection.flow]\nGET ?.?"
            ]
          },
          {
            "sourceId": "385",
            "parentLuName": "Customer",
            "parentTargetId": "807",
            "targetId": "385",
            "copyEntityStatus": "Failed",
            "Full Error Path": [
              {
                "parentLuName": "Customer",
                "luStatus": "Failed",
                "luName": "Collection",
                "entityStatus": "Failed"
              }
            ],
            "luName": "Collection",
            "parentSourceId": "807",
            "copyHierarchyStatus": "Failed",
            "rootSourceId": "807",
            "rootTargetId": "807",
            "errorMsg": [
              "Flow: InitiateTDMLoad Level: 8 Stage: Get Instance From Fabric Actor: Get Entity  InnerFlowException: Flow: TAR_COLLECTION.populationTar_Collection Level: 2 Stage: Source Actor: Query  class org.postgresql.util.PSQLException Cause: ERROR: relation \"public.collection\" does not exist\n  Position: 43",
              "Flow: TAR_COLLECTION.populationTar_Collection Level: 2 Stage: Source Actor: Query  class org.postgresql.util.PSQLException Cause: ERROR: relation \"public.collection\" does not exist\n  Position: 43 from population [LU:Collection, TABLE:TAR_COLLECTION, POPULATION:populationTar_Collection.flow]\nGET ?.?"
            ]
          },
          {
            "sourceId": "394",
            "parentLuName": "Customer",
            "parentTargetId": "822",
            "targetId": "394",
            "copyEntityStatus": "Failed",
            "Full Error Path": [
              {
                "parentLuName": "Customer",
                "luStatus": "Failed",
                "luName": "Collection",
                "entityStatus": "Failed"
              }
            ],
            "luName": "Collection",
            "parentSourceId": "822",
            "copyHierarchyStatus": "Failed",
            "rootSourceId": "822",
            "rootTargetId": "822",
            "errorMsg": [
              "Flow: InitiateTDMLoad Level: 8 Stage: Get Instance From Fabric Actor: Get Entity  InnerFlowException: Flow: TAR_COLLECTION.populationTar_Collection Level: 2 Stage: Source Actor: Query  class org.postgresql.util.PSQLException Cause: ERROR: relation \"public.collection\" does not exist\n  Position: 43",
              "Flow: TAR_COLLECTION.populationTar_Collection Level: 2 Stage: Source Actor: Query  class org.postgresql.util.PSQLException Cause: ERROR: relation \"public.collection\" does not exist\n  Position: 43 from population [LU:Collection, TABLE:TAR_COLLECTION, POPULATION:populationTar_Collection.flow]\nGET ?.?"
            ]
          },
          {
            "sourceId": "62",
            "parentLuName": "Customer",
            "parentTargetId": "127",
            "targetId": "62",
            "copyEntityStatus": "Failed",
            "Full Error Path": [
              {
                "parentLuName": "Customer",
                "luStatus": "Failed",
                "luName": "Collection",
                "entityStatus": "Failed"
              }
            ],
            "luName": "Collection",
            "parentSourceId": "127",
            "copyHierarchyStatus": "Failed",
            "rootSourceId": "127",
            "rootTargetId": "127",
            "errorMsg": [
              "Flow: InitiateTDMLoad Level: 8 Stage: Get Instance From Fabric Actor: Get Entity  InnerFlowException: Flow: TAR_COLLECTION.populationTar_Collection Level: 2 Stage: Source Actor: Query  class org.postgresql.util.PSQLException Cause: ERROR: relation \"public.collection\" does not exist\n  Position: 43",
              "Flow: TAR_COLLECTION.populationTar_Collection Level: 2 Stage: Source Actor: Query  class org.postgresql.util.PSQLException Cause: ERROR: relation \"public.collection\" does not exist\n  Position: 43 from population [LU:Collection, TABLE:TAR_COLLECTION, POPULATION:populationTar_Collection.flow]\nGET ?.?"
            ]
          }
        ],
        "NoOfEntities": "7"
      },
      "Copied Reference per execution": {
        "entitiesList": [],
        "NoOfEntities": 0
      },
      "Failed Reference per execution": {
        "entitiesList": [],
        "NoOfEntities": 0
      },
      "Roots Status": {
        "Customer": "child failed"
      }
    }
  },
  "errorCode": "SUCCESS",
  "message": null
}
```



#### Get the Information on a Selected Task's LU and Entity ID

```json
{
  "result": {
    "data": {
      "Copied entities per execution": {
        "entitiesList": [
          {
            "sourceId": "102",
            "parentLuName": "Customer",
            "parentTargetId": "36",
            "targetId": "102",
            "copyEntityStatus": "Copied",
            "luName": "Billing",
            "parentSourceId": "36",
            "copyHierarchyStatus": "Copied",
            "rootSourceId": "36",
            "rootTargetId": "36"
          }
        ],
        "NoOfEntities": "1"
      },
      "Failed entities per execution": {
        "entitiesList": [],
        "NoOfEntities": "0"
      },
      "Copied Reference per execution": {
        "entitiesList": [],
        "NoOfEntities": 0
      },
      "Failed Reference per execution": {
        "entitiesList": [],
        "NoOfEntities": 0
      },
      "Roots Status": {
        "Customer": "completed"
      }
    }
  },
  "errorCode": "SUCCESS",
  "message": null
}
```



#### Get the List of Children Entities Related to a Given Parent ID

```json
{
  "result": {
    "data": {
      "Copied entities per execution": {
        "entitiesList": [
          {
            "sourceId": "102",
            "parentLuName": "Customer",
            "parentTargetId": "36",
            "targetId": "102",
            "copyEntityStatus": "Copied",
            "luName": "Billing",
            "parentSourceId": "36",
            "copyHierarchyStatus": "Copied",
            "rootSourceId": "36",
            "rootTargetId": "36"
          },
          {
            "sourceId": "103",
            "parentLuName": "Customer",
            "parentTargetId": "36",
            "targetId": "103",
            "copyEntityStatus": "Copied",
            "luName": "Billing",
            "parentSourceId": "36",
            "copyHierarchyStatus": "Copied",
            "rootSourceId": "36",
            "rootTargetId": "36"
          },
          {
            "sourceId": "104",
            "parentLuName": "Customer",
            "parentTargetId": "36",
            "targetId": "104",
            "copyEntityStatus": "Copied",
            "luName": "Billing",
            "parentSourceId": "36",
            "copyHierarchyStatus": "Copied",
            "rootSourceId": "36",
            "rootTargetId": "36"
          },
          {
            "sourceId": "105",
            "parentLuName": "Customer",
            "parentTargetId": "36",
            "targetId": "105",
            "copyEntityStatus": "Copied",
            "luName": "Billing",
            "parentSourceId": "36",
            "copyHierarchyStatus": "Copied",
            "rootSourceId": "36",
            "rootTargetId": "36"
          },
          {
            "sourceId": "106",
            "parentLuName": "Customer",
            "parentTargetId": "36",
            "targetId": "106",
            "copyEntityStatus": "Copied",
            "luName": "Billing",
            "parentSourceId": "36",
            "copyHierarchyStatus": "Copied",
            "rootSourceId": "36",
            "rootTargetId": "36"
          }
        ],
        "NoOfEntities": "5"
      },
      "Failed entities per execution": {
        "entitiesList": [],
        "NoOfEntities": "0"
      },
      "Copied Reference per execution": {
        "entitiesList": [],
        "NoOfEntities": 0
      },
      "Failed Reference per execution": {
        "entitiesList": [],
        "NoOfEntities": 0
      },
      "Roots Status": {
        "Customer": "completed"
      }
    }
  },
  "errorCode": "SUCCESS",
  "message": null
}
```



#### Search for an Entity by its Entity ID

```json
{
  "result": {
    "data": {
      "Copied entities per execution": {
        "entitiesList": [
          {
            "sourceId": "102",
            "parentLuName": "Customer",
            "parentTargetId": "36",
            "targetId": "102",
            "copyEntityStatus": "Copied",
            "luName": "Billing",
            "parentSourceId": "36",
            "copyHierarchyStatus": "Copied",
            "rootSourceId": "36",
            "rootTargetId": "36"
          },
          {
            "sourceId": "103",
            "parentLuName": "Customer",
            "parentTargetId": "36",
            "targetId": "103",
            "copyEntityStatus": "Copied",
            "luName": "Billing",
            "parentSourceId": "36",
            "copyHierarchyStatus": "Copied",
            "rootSourceId": "36",
            "rootTargetId": "36"
          },
          {
            "sourceId": "104",
            "parentLuName": "Customer",
            "parentTargetId": "36",
            "targetId": "104",
            "copyEntityStatus": "Copied",
            "luName": "Billing",
            "parentSourceId": "36",
            "copyHierarchyStatus": "Copied",
            "rootSourceId": "36",
            "rootTargetId": "36"
          },
          {
            "sourceId": "105",
            "parentLuName": "Customer",
            "parentTargetId": "36",
            "targetId": "105",
            "copyEntityStatus": "Copied",
            "luName": "Billing",
            "parentSourceId": "36",
            "copyHierarchyStatus": "Copied",
            "rootSourceId": "36",
            "rootTargetId": "36"
          },
          {
            "sourceId": "106",
            "parentLuName": "Customer",
            "parentTargetId": "36",
            "targetId": "106",
            "copyEntityStatus": "Copied",
            "luName": "Billing",
            "parentSourceId": "36",
            "copyHierarchyStatus": "Copied",
            "rootSourceId": "36",
            "rootTargetId": "36"
          },
          {
            "sourceId": "1324",
            "parentLuName": "Customer",
            "parentTargetId": "532",
            "targetId": "1324",
            "copyEntityStatus": "Copied",
            "luName": "Billing",
            "parentSourceId": "532",
            "copyHierarchyStatus": "Copied",
            "rootSourceId": "532",
            "rootTargetId": "532"
          },
          {
            "sourceId": "1325",
            "parentLuName": "Customer",
            "parentTargetId": "532",
            "targetId": "1325",
            "copyEntityStatus": "Copied",
            "luName": "Billing",
            "parentSourceId": "532",
            "copyHierarchyStatus": "Copied",
            "rootSourceId": "532",
            "rootTargetId": "532"
          },
          {
            "sourceId": "1326",
            "parentLuName": "Customer",
            "parentTargetId": "532",
            "targetId": "1326",
            "copyEntityStatus": "Copied",
            "luName": "Billing",
            "parentSourceId": "532",
            "copyHierarchyStatus": "Copied",
            "rootSourceId": "532",
            "rootTargetId": "532"
          },
          {
            "sourceId": "1429",
            "parentLuName": "Customer",
            "parentTargetId": "577",
            "targetId": "1429",
            "copyEntityStatus": "Copied",
            "luName": "Billing",
            "parentSourceId": "577",
            "copyHierarchyStatus": "Copied",
            "rootSourceId": "577",
            "rootTargetId": "577"
          },
          {
            "sourceId": "1430",
            "parentLuName": "Customer",
            "parentTargetId": "577",
            "targetId": "1430",
            "copyEntityStatus": "Copied",
            "luName": "Billing",
            "parentSourceId": "577",
            "copyHierarchyStatus": "Copied",
            "rootSourceId": "577",
            "rootTargetId": "577"
          },
          {
            "sourceId": "1431",
            "parentLuName": "Customer",
            "parentTargetId": "577",
            "targetId": "1431",
            "copyEntityStatus": "Copied",
            "luName": "Billing",
            "parentSourceId": "577",
            "copyHierarchyStatus": "Copied",
            "rootSourceId": "577",
            "rootTargetId": "577"
          },
          {
            "sourceId": "1432",
            "parentLuName": "Customer",
            "parentTargetId": "577",
            "targetId": "1432",
            "copyEntityStatus": "Copied",
            "luName": "Billing",
            "parentSourceId": "577",
            "copyHierarchyStatus": "Copied",
            "rootSourceId": "577",
            "rootTargetId": "577"
          },
          {
            "sourceId": "1537",
            "parentLuName": "Customer",
            "parentTargetId": "627",
            "targetId": "1537",
            "copyEntityStatus": "Copied",
            "luName": "Billing",
            "parentSourceId": "627",
            "copyHierarchyStatus": "Copied",
            "rootSourceId": "627",
            "rootTargetId": "627"
          },
          {
            "sourceId": "1538",
            "parentLuName": "Customer",
            "parentTargetId": "627",
            "targetId": "1538",
            "copyEntityStatus": "Copied",
            "luName": "Billing",
            "parentSourceId": "627",
            "copyHierarchyStatus": "Copied",
            "rootSourceId": "627",
            "rootTargetId": "627"
          },
          {
            "sourceId": "1965",
            "parentLuName": "Customer",
            "parentTargetId": "794",
            "targetId": "1965",
            "copyEntityStatus": "Copied",
            "luName": "Billing",
            "parentSourceId": "794",
            "copyHierarchyStatus": "Copied",
            "rootSourceId": "794",
            "rootTargetId": "794"
          },
          {
            "sourceId": "1966",
            "parentLuName": "Customer",
            "parentTargetId": "794",
            "targetId": "1966",
            "copyEntityStatus": "Copied",
            "luName": "Billing",
            "parentSourceId": "794",
            "copyHierarchyStatus": "Copied",
            "rootSourceId": "794",
            "rootTargetId": "794"
          },
          {
            "sourceId": "1967",
            "parentLuName": "Customer",
            "parentTargetId": "794",
            "targetId": "1967",
            "copyEntityStatus": "Copied",
            "luName": "Billing",
            "parentSourceId": "794",
            "copyHierarchyStatus": "Copied",
            "rootSourceId": "794",
            "rootTargetId": "794"
          }
        ],
        "NoOfEntities": "17"
      },
      "Failed entities per execution": {
        "entitiesList": [],
        "NoOfEntities": "0"
      },
      "Copied Reference per execution": {
        "entitiesList": [],
        "NoOfEntities": 0
      },
      "Failed Reference per execution": {
        "entitiesList": [],
        "NoOfEntities": 0
      },
      "Roots Status": {
        "Customer": "completed"
      }
    }
  },
  "errorCode": "SUCCESS",
  "message": null
}
```



#### Get the Failed Entities of a Selected Task's LU

```json
{
  "result": {
    "data": {
      "Failed entities per execution": {
        "entitiesList": [
          {
            "sourceId": "142",
            "parentLuName": "Customer",
            "parentTargetId": "311",
            "targetId": "142",
            "copyEntityStatus": "Failed",
            "Full Error Path": [
              {
                "parentLuName": "Customer",
                "luStatus": "Failed",
                "luName": "Collection",
                "entityStatus": "Failed"
              }
            ],
            "luName": "Collection",
            "parentSourceId": "311",
            "copyHierarchyStatus": "Failed",
            "rootSourceId": "311",
            "rootTargetId": "311",
            "errorMsg": [
              "Flow: InitiateTDMLoad Level: 8 Stage: Get Instance From Fabric Actor: Get Entity  InnerFlowException: Flow: TAR_COLLECTION.populationTar_Collection Level: 2 Stage: Source Actor: Query  class org.postgresql.util.PSQLException Cause: ERROR: relation \"public.collection\" does not exist\n  Position: 43",
              "Flow: TAR_COLLECTION.populationTar_Collection Level: 2 Stage: Source Actor: Query  class org.postgresql.util.PSQLException Cause: ERROR: relation \"public.collection\" does not exist\n  Position: 43 from population [LU:Collection, TABLE:TAR_COLLECTION, POPULATION:populationTar_Collection.flow]\nGET ?.?"
            ]
          },
          {
            "sourceId": "194",
            "parentLuName": "Customer",
            "parentTargetId": "409",
            "targetId": "194",
            "copyEntityStatus": "Failed",
            "Full Error Path": [
              {
                "parentLuName": "Customer",
                "luStatus": "Failed",
                "luName": "Collection",
                "entityStatus": "Failed"
              }
            ],
            "luName": "Collection",
            "parentSourceId": "409",
            "copyHierarchyStatus": "Failed",
            "rootSourceId": "409",
            "rootTargetId": "409",
            "errorMsg": [
              "Flow: InitiateTDMLoad Level: 8 Stage: Get Instance From Fabric Actor: Get Entity  InnerFlowException: Flow: TAR_COLLECTION.populationTar_Collection Level: 2 Stage: Source Actor: Query  class org.postgresql.util.PSQLException Cause: ERROR: relation \"public.collection\" does not exist\n  Position: 43",
              "Flow: TAR_COLLECTION.populationTar_Collection Level: 2 Stage: Source Actor: Query  class org.postgresql.util.PSQLException Cause: ERROR: relation \"public.collection\" does not exist\n  Position: 43 from population [LU:Collection, TABLE:TAR_COLLECTION, POPULATION:populationTar_Collection.flow]\nGET ?.?"
            ]
          },
          {
            "sourceId": "261",
            "parentLuName": "Customer",
            "parentTargetId": "545",
            "targetId": "261",
            "copyEntityStatus": "Failed",
            "Full Error Path": [
              {
                "parentLuName": "Customer",
                "luStatus": "Failed",
                "luName": "Collection",
                "entityStatus": "Failed"
              }
            ],
            "luName": "Collection",
            "parentSourceId": "545",
            "copyHierarchyStatus": "Failed",
            "rootSourceId": "545",
            "rootTargetId": "545",
            "errorMsg": [
              "Flow: InitiateTDMLoad Level: 8 Stage: Get Instance From Fabric Actor: Get Entity  InnerFlowException: Flow: TAR_COLLECTION.populationTar_Collection Level: 2 Stage: Source Actor: Query  class org.postgresql.util.PSQLException Cause: ERROR: relation \"public.collection\" does not exist\n  Position: 43",
              "Flow: TAR_COLLECTION.populationTar_Collection Level: 2 Stage: Source Actor: Query  class org.postgresql.util.PSQLException Cause: ERROR: relation \"public.collection\" does not exist\n  Position: 43 from population [LU:Collection, TABLE:TAR_COLLECTION, POPULATION:populationTar_Collection.flow]\nGET ?.?"
            ]
          },
          {
            "sourceId": "291",
            "parentLuName": "Customer",
            "parentTargetId": "597",
            "targetId": "291",
            "copyEntityStatus": "Failed",
            "Full Error Path": [
              {
                "parentLuName": "Customer",
                "luStatus": "Failed",
                "luName": "Collection",
                "entityStatus": "Failed"
              }
            ],
            "luName": "Collection",
            "parentSourceId": "597",
            "copyHierarchyStatus": "Failed",
            "rootSourceId": "597",
            "rootTargetId": "597",
            "errorMsg": [
              "Flow: InitiateTDMLoad Level: 8 Stage: Get Instance From Fabric Actor: Get Entity  InnerFlowException: Flow: TAR_COLLECTION.populationTar_Collection Level: 2 Stage: Source Actor: Query  class org.postgresql.util.PSQLException Cause: ERROR: relation \"public.collection\" does not exist\n  Position: 43",
              "Flow: TAR_COLLECTION.populationTar_Collection Level: 2 Stage: Source Actor: Query  class org.postgresql.util.PSQLException Cause: ERROR: relation \"public.collection\" does not exist\n  Position: 43 from population [LU:Collection, TABLE:TAR_COLLECTION, POPULATION:populationTar_Collection.flow]\nGET ?.?"
            ]
          },
          {
            "sourceId": "385",
            "parentLuName": "Customer",
            "parentTargetId": "807",
            "targetId": "385",
            "copyEntityStatus": "Failed",
            "Full Error Path": [
              {
                "parentLuName": "Customer",
                "luStatus": "Failed",
                "luName": "Collection",
                "entityStatus": "Failed"
              }
            ],
            "luName": "Collection",
            "parentSourceId": "807",
            "copyHierarchyStatus": "Failed",
            "rootSourceId": "807",
            "rootTargetId": "807",
            "errorMsg": [
              "Flow: InitiateTDMLoad Level: 8 Stage: Get Instance From Fabric Actor: Get Entity  InnerFlowException: Flow: TAR_COLLECTION.populationTar_Collection Level: 2 Stage: Source Actor: Query  class org.postgresql.util.PSQLException Cause: ERROR: relation \"public.collection\" does not exist\n  Position: 43",
              "Flow: TAR_COLLECTION.populationTar_Collection Level: 2 Stage: Source Actor: Query  class org.postgresql.util.PSQLException Cause: ERROR: relation \"public.collection\" does not exist\n  Position: 43 from population [LU:Collection, TABLE:TAR_COLLECTION, POPULATION:populationTar_Collection.flow]\nGET ?.?"
            ]
          },
          {
            "sourceId": "394",
            "parentLuName": "Customer",
            "parentTargetId": "822",
            "targetId": "394",
            "copyEntityStatus": "Failed",
            "Full Error Path": [
              {
                "parentLuName": "Customer",
                "luStatus": "Failed",
                "luName": "Collection",
                "entityStatus": "Failed"
              }
            ],
            "luName": "Collection",
            "parentSourceId": "822",
            "copyHierarchyStatus": "Failed",
            "rootSourceId": "822",
            "rootTargetId": "822",
            "errorMsg": [
              "Flow: InitiateTDMLoad Level: 8 Stage: Get Instance From Fabric Actor: Get Entity  InnerFlowException: Flow: TAR_COLLECTION.populationTar_Collection Level: 2 Stage: Source Actor: Query  class org.postgresql.util.PSQLException Cause: ERROR: relation \"public.collection\" does not exist\n  Position: 43",
              "Flow: TAR_COLLECTION.populationTar_Collection Level: 2 Stage: Source Actor: Query  class org.postgresql.util.PSQLException Cause: ERROR: relation \"public.collection\" does not exist\n  Position: 43 from population [LU:Collection, TABLE:TAR_COLLECTION, POPULATION:populationTar_Collection.flow]\nGET ?.?"
            ]
          },
          {
            "sourceId": "62",
            "parentLuName": "Customer",
            "parentTargetId": "127",
            "targetId": "62",
            "copyEntityStatus": "Failed",
            "Full Error Path": [
              {
                "parentLuName": "Customer",
                "luStatus": "Failed",
                "luName": "Collection",
                "entityStatus": "Failed"
              }
            ],
            "luName": "Collection",
            "parentSourceId": "127",
            "copyHierarchyStatus": "Failed",
            "rootSourceId": "127",
            "rootTargetId": "127",
            "errorMsg": [
              "Flow: InitiateTDMLoad Level: 8 Stage: Get Instance From Fabric Actor: Get Entity  InnerFlowException: Flow: TAR_COLLECTION.populationTar_Collection Level: 2 Stage: Source Actor: Query  class org.postgresql.util.PSQLException Cause: ERROR: relation \"public.collection\" does not exist\n  Position: 43",
              "Flow: TAR_COLLECTION.populationTar_Collection Level: 2 Stage: Source Actor: Query  class org.postgresql.util.PSQLException Cause: ERROR: relation \"public.collection\" does not exist\n  Position: 43 from population [LU:Collection, TABLE:TAR_COLLECTION, POPULATION:populationTar_Collection.flow]\nGET ?.?"
            ]
          }
        ],
        "NoOfEntities": "7"
      }
    }
  },
  "errorCode": "SUCCESS",
  "message": null
}
```

## Get the Hierarchy Tree of the Selected Entity ID

### API URL

wsGetTaskExeStatsForEntity

### HTTP Method

GET

### API Category

TDM_Tasks

### API Description

Gets the LU hierarchy of a given entity and LU name within the task execution.

### API Input

- taskExecutionId
- luName
- targetId

### API Input Example

```
http://localhost:3213/api/wsGetTaskExeStatsForEntity?taskExecutionId=490&luName=Billing&targetId=102
```

### API Output Example

```json
{
  "result": {
    "Customer": {
      "luName": "Customer",
      "targetId": "36",
      "sourceId": "36",
      "entityStatus": "completed",
      "parentLuName": "",
      "parentTargetId": "",
      "children": [
        {
          "luName": "Billing",
          "targetId": "102",
          "sourceId": "102",
          "entityStatus": "completed",
          "parentLuName": "Customer",
          "parentTargetId": "36",
          "luStatus": "completed"
        }
      ],
      "luStatus": "completed"
    }
  },
  "errorCode": "SUCCESS",
  "message": null
}
```



## Get Execution Details of Reference Tables  

### API URL

/extractrefstats

### HTTP Method

POST

### API Category

TDM_Tasks

### API Description

Gets a summary or detailed information of the reference tables' execution of a given task execution id.

The type is the run mode of the API and can have the following values:

- 'D': detailed execution. Returns detailed information of all reference tables their execution status.

- 'S': summary information of the execution.

### API Input

- Request BODY:

  ```json
  {
    "taskExecutionId": "string",
    "type": "string"
  }
  ```

- The **type** can be populated either with 'D' for detailed information or 'S' for summary information.

<!-- TODO: In the TDM 10.2 code, this API takes only the taskExecutionId (the type is ignored) and returns a batches > interfaces > schemas > tables hierarchy with counters per schema, including number_of_completed_with_errors_tables. The input, the type description and the examples need to be updated based on a real TDM 10.2 response. -->

  

### API Request BODY Examples

#### Summary Information

```json
{"taskExecutionId": "494", "type": "S"}
```

#### Detailed Information

```json
{"taskExecutionId": "494", "type": "D"}
```

### API Output Examples

#### Summary Information

```json
{
  "result": {
    "Customer": {
      "minStartExecutionDate": "Thu Jun 17 06:31:15 UTC 2021",
      "maxEndExecutionDate": "Thu Jun 17 06:31:17 UTC 2021",
      "totNumOfTablesToProcess": 1,
      "numOfProcessedRefTables": 1,
      "numOfCopiedRefTables": 1,
      "numOfFailedRefTables": 0,
      "numOfProcessingRefTables": 0,
      "numberOfNotStartedRefTables": 0
    }
  },
  "errorCode": "SUCCESS",
  "message": null
}
```

#### Detailed Information

```json
{
  "result": [
    {
      "start_time": "2021-06-17 06:31:15.036",
      "ref_table_name": "DEVICESTABLE2017",
      "lu_name": "Customer",
      "execution_status": "completed",
      "end_time": "2021-06-17 06:31:17.090",
      "coalesce": 3752,
      "estimated_remaining_duration": "0",
      "number_of_records_to_process": 3752
    }
  ],
  "errorCode": "SUCCESS",
  "message": null
}
```

 [![Previous](/articles/images/Previous.png)](01_tdm_basic_task_execution_flow.md)
