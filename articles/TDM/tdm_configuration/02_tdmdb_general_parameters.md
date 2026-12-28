# TDM DB - General Parameters

The TDM DB **tdm_general_parameters** table holds the TDM general parameters. Each record holds the name of the parameter (param_name) and its value (param_value). From TDM 10.2 onwards, each record also holds the following metadata columns, which are used by the [General Parameters window](/articles/TDM/tdm_gui/13b_general_parameters_window.md) in the TDM App:

- **param_display_name** — the name of the parameter displayed in the window.
- **param_category** — the category of the parameter.
- **param_description** — the description of the parameter, displayed as a tooltip in the window.
- **param_editable** — indicates whether the parameter can be edited in the window. Parameters that cannot be edited are displayed as read-only.
- **param_valid_values** — the list of valid values of the parameter, if the parameter has a fixed list of values.
- **param_type** — the data type of the parameter, for example, NUMERIC.

TDM 10.2 has moved the following parameters into the tdm_general_parameters table:

- Several TDM shared Globals that were previously set in the Fabric project. See [Parameters that Replaced Fabric Globals](#parameters-that-replaced-fabric-globals).
- The attributes of the **tdm_gui_params** parameter. Each attribute is now a separate parameter. See [Retention and Reservation Parameters](#retention-and-reservation-parameters).

This article documents the categories of parameters in this table.

## Table of Contents

* [TDM Version](#tdm-version)
* [TDM Cleanup Parameters](#tdm-cleanup-parameters)
* [Default Maximum Number of Workers](#default-maximum-number-of-workers)
* [LUI Separator Parameters](#lui-separator-parameters)
* [Maximum Reservation Period for Testers](#maximum-reservation-period-for-testers)
* [Maximum Retention Period for Testers](#maximum-retention-period-for-testers)
* [Restriction of Testers from Removing Systems and LUs from a Task](#restriction-of-testers-from-removing-systems-and-lus-from-a-task)
* [Data Generation Parameters](#data-generation-parameters)
* [Parameter Coupling Mode](#parameter-coupling-mode)
* [Display of Parameters' Name in the Task - ADD_LU_NAME_TO_PARAM_NAME](#display-of-parameters-name-in-the-task---add_lu_name_to_param_name)
* [Completed with Errors Status](#completed-with-errors-status)
* [Assigning Tasks to Other Users by Testers](#assigning-tasks-to-other-users-by-testers)
* [Retention and Reservation Parameters](#retention-and-reservation-parameters)
  * [Update the TDM_GENERAL_PARAMETERS to Support Fabric Storage without a TTL](#update-the-tdm_general_parameters-to-support-fabric-storage-without-a-ttl)
* [Parameters that Replaced Fabric Globals](#parameters-that-replaced-fabric-globals)
* [Additional Task Parameters](#additional-task-parameters)


## General Parameters Window

From TDM 10.2 onwards, the general parameters are displayed and edited in the **General Parameters** window of the TDM App (**Settings** > **General Parameters**). The window is available to admin users only. Click for more information about the [General Parameters window](/articles/TDM/tdm_gui/13b_general_parameters_window.md).

In this article, each parameter is listed with its display name, as shown in the window.

## TDM Version

The **TDM_VERSION** parameter (display name: **TDM version**) is populated with the TDM version that is displayed in the TDM App.

## [TDM Cleanup Parameters](/articles/TDM/tdm_architecture/06_tdmdb_cleanup_process.md) 

The cleanup parameters are automatically created in **tdm_general_parameters** by TDM DB creation scripts:

- The **CLEANUP_RETENTION_PERIOD** parameter (display name: **TDM DB cleanup retention**) defines the number of days of the retention period for inactive records. The cleanup process deletes inactive records that are older than the retention period. The default period is **7** days. Set this parameter in the General tab of the General Parameters window.

  Note that before TDM 10.2, this parameter was named **cleanup_retention_period** and its value was set in months (the default was 0.25 months). The upgrade to TDM 10.2 renames the parameter and converts its value to days.

## [Default Maximum Number of Workers](/articles/TDM/tdm_architecture/03b_task_execution_affinity_and_workers_configuration.md)

The **MAX_NO_OF_WORKERS_FOR_EXECUTION** parameter (display name: **Default workers per execution**) is available in the **Task Attributes** tab of the General Parameters window. It allows you to override the the **`MAX_WORKERS_PER_NODE`** setting defined in the [Fabric config.ini file](/articles/20_jobs_and_batch_services/12_batch_sync_commands.html) and specify the default number of workers for TDM task executions.

- When set to **-1**, the parameter is ignored, and the Fabric configuration is used.

- When set to a value **greater than 0**, the specified value is used as the default number of workers for TDM task executions.

  > **Note:** The specified value cannot exceed the `**MAX_WORKERS_PER_NODE**` value defined in the Fabric `config.ini` file.

- The default maximum number of workers can be overridden either at the [environment](/articles/TDM/tdm_gui/11_environment_products_tab.md) level or at the **task level**.



## [LUI Separator Parameters](/articles/TDM/tdm_implementation/01_tdm_set_instance_per_env_and_version.md)  

- To create different LUIs per environment and per data version, the TDM concatenates additional identifiers to each IID: environment name (for all tasks) and version identifier for Data Versioning tasks. By default, the LUI parts are separated by an underscore, e.g., ENV1_45773.
- However, if the source entity ID already contains an underscore, another separator must be set on the LUI. 
- The LUI separator is set in the **IID_SEPARATOR** parameter. The TDM DB creation scripts populate this parameter with the default value, an underscore (`_`). To set another separator, edit the parameter in the General tab of the General Parameters window.
- The display name of the parameter is **Entity ID (LUI) separator**. The value must be a single character. It cannot be blank and cannot be a single quote.
- Note that the IID_SEPARATOR setting impacts all LUs in the project.

  **Example**:

  If the IID_SEPARATOR is set to **@**, the source Customer ID is 123_4 and the environment is ENV1, the LUI is set as **ENV1@123_4**. This way, the TDM process can parse the LUI correctly and get the correct Customer ID.

  Note that before TDM 10.2, the separator was set by inserting an **iid_separator** record into the tdm_general_parameters table. The upgrade to TDM 10.2 renames this record to IID_SEPARATOR.
  

## Maximum [Reservation Period](/articles/TDM/tdm_architecture/08_entity_reservation.md) for Testers

An admin user or the environment owner can reserve entities for an unlimited period of time. However, a tester user is limited and can only set a reservation period that does not exceed the maximum reservation period defined in the TDM DB. 

The maximum number of days for the entity reservation is set in the **MAX_RESERVATION_DAYS_FOR_TESTER** parameter (display name: **Max reservation days for testers**); the default value is 90 (90 days).

## Maximum [Retention Period](/articles/TDM/tdm_gui/16_task_test_data_store_component.md#retention-period) for Testers

The maximum number of days that a tester can set to a retention period in the task is defined in the **MAX_RETENTION_DAYS_FOR_TESTER** parameter (display name: **Max retention days for testers**); the default value is 90 (90 days). Note that the validation is not set if the user sets the retention period to **Do not Delete**.

## Restriction of Testers from Removing Systems and LUs from a Task 
A new parameter - **ENABLE_TASK_LU_EDITING_FOR_TESTERS** (display name: **Allow testers to edit task LUs**) - has been added in TDM 9.3.1. This parameter indicates whether a tester can [remove Systems and/or LUs from the task](/articles/TDM/tdm_gui/14b_task_source_component_entities.md#advanced-be---systems--logical-units-tab). By default this parameter is set to **true**, and testers can remove systems and LUs from a task. Set this parameter to **false** in order to restrict testers from removing systems and/or LUs from a task. The task LUs will then be set based on the task’s Business Entity (BE) and environments. 

## Data Generation Parameters

- The **TABLE_DEFAULT_DISTRIBUTION_MIN** (display name: **Min number of generated records (rule-based SDG)**) and **TABLE_DEFAULT_DISTRIBUTION_MAX** (display name: **Max number of generated records (rule-based SDG)**) parameters set the default range for the number of generated records, populated in the LU table for each parent ID by a [data generation task](/articles/TDM/tdm_gui/19_task_synthetic_data_generation.md). By default, these parameters are populated with 1 and 3, i.e., the data generation task generates 1-3 records for the LU tables except for the main source LU table that is created with only one record by the data generation task.
- Edit these parameters, if needed, in the Data Generation & Masking tab of the General Parameters window, in order to set a different number range of records for synthetically generated entities. The maximum cannot be lower than the minimum.
- The following parameters are also set in the Data Generation & Masking tab:
  - **SYNTHETIC_ENVIRONMENT** (display name: **Rule-based generation environment**) — the name of the dummy environment of the rule-based data generation tasks.
  - **AI_ENVIRONMENT** (display name: **AI generation environment**) — the name of the dummy environment of the AI-based data generation tasks.
  - **AI_DB_INTERFACE** (display name: **AI database interface**) — the name of the AI DB interface.
  - **CREATE_AI_K2SYSTEM_DB** (display name: **Create AI system tables on deploy**) — indicates whether the TDM deploy flow creates the AI K2system tables.

  Click [here](/articles/TDM/tdm_implementation/16_tdm_data_generation_implementation.md) for more information about the data generation implementation, and [here](/articles/TDM/tdm_implementation/17_tdm_ai_generation_implementation.md) for more information about the AI-based data generation implementation.

## Parameter Coupling Mode

TDM 9.1 has added a new capability - [parameters coupling](/articles/TDM/tdm_implementation/07b_param_implementation_param_coupling.md). The TDM can work either with the regular mode of parameters or with the new mode  of parameter coupling.

The parameters' handling mode is set in the **PARAMS_COUPLING** parameter (display name: **Parameter coupling mode**). The default value of this parameter is **false**. If you wish to work with the parameters coupling mode, set this parameter to **true** in the Task Attributes tab of the General Parameters window.

## Display of Parameters' Name in the Task - ADD_LU_NAME_TO_PARAM_NAME
TDM 9.2 and onwards enables removing the concatenation of the LU name to the parameters' name when selecting business parameters in a task. The display of business parameters' names is configurable. The following configuration parameter has been added to the tdm_general_parameters table:
- Parameter name: **ADD_LU_NAME_TO_PARAM_NAME** (display name: **Add LU name to business parameter names**).
- By default, this parameter is **false**. Set this parameter to **true** in order to keep both the previous TDM versions' behavior and the LU name's concatenation to the business parameters' names in the task.

## Completed with Errors Status

TDM 10.2 has added the **Completed with errors** execution status. An execution gets this status when it ends, but some of its entities, tables or processes failed.

The **USE_COMPLETED_WITH_ERRORS_STATUS** parameter (display name: **Use "Completed with errors" status**) indicates whether TDM sets this status. By default, it is set to **true**. When it is set to **false**, TDM does not use this status, and these executions get the **Completed** status. Click for more information about the [task execution status](/articles/TDM/tdm_gui/26_task_execution.md#task-execution-status).

## Assigning Tasks to Other Users by Testers

The **ALLOW_TESTER_ASSIGN_TASK_TO_OTHERS** parameter (display name: **Allow tester to assign tasks to others**) has been added in TDM 10.2. It indicates whether a tester can assign a task to other users. By default, it is set to **true**. When it is set to **false**, a tester can assign a task only to themselves or to their own Fabric roles. This parameter does not apply to admin and owner users. Click for more information about [TDM user types](/articles/TDM/tdm_gui/02_tdm_gui_user_types.md).

## Retention and Reservation Parameters

These parameters are displayed in the **Retention & Reservation** tab of the General Parameters window. Before TDM 10.2, most of these settings were held in a single **tdm_gui_params** parameter. From TDM 10.2 onwards, each setting is a separate parameter.

<table width="900pxl">
<tr>
<td width="250pxl"><strong>Parameter</strong></td>
<td width="200pxl"><strong>Display Name</strong></td>
<td width="450pxl"><strong>Description</strong></td>
</tr>
<tr>
<td><strong>RETENTION_PERIOD_TYPES</strong></td>
<td>Retention period units</td>
<td>The units that users can select for a <a href="/articles/TDM/tdm_gui/16_task_test_data_store_component.md#retention-period">retention period</a>: Minutes, Hours, Days, Weeks and Years. The list can be empty. See <a href="#update-the-tdm_general_parameters-to-support-fabric-storage-without-a-ttl">Fabric storage without a TTL</a>.</td>
</tr>
<tr>
<td><strong>RETENTION_DEFAULT_PERIOD_UNIT</strong> and <strong>RETENTION_DEFAULT_PERIOD_VALUE</strong></td>
<td>Default retention period unit<br>Default retention period value</td>
<td>The default retention period of the LUIs created by an Extract or Extract &amp; Load task without data versioning. The default is <strong>Do Not Delete</strong>.</td>
</tr>
<tr>
<td><strong>VERSIONING_RETENTION_PERIOD_UNIT</strong>, <strong>VERSIONING_RETENTION_PERIOD_VALUE</strong> and <strong>VERSIONING_ALLOW_DO_NOT_DELETE</strong></td>
<td>Default data version retention unit<br>Default data version retention value<br>Allow &quot;Do Not Delete&quot; for data version</td>
<td>The default retention period of a data versioning task, for admin and owner users, and whether these users can set the retention period to <strong>Do Not Delete</strong>. The default period is 5 days.</td>
</tr>
<tr>
<td><strong>VERSIONING_RETENTION_PERIOD_UNIT_FOR_TESTERS</strong>, <strong>VERSIONING_RETENTION_PERIOD_VALUE_FOR_TESTERS</strong> and <strong>VERSIONING_ALLOW_DO_NOT_DELETE_FOR_TESTERS</strong></td>
<td>Default data version retention unit - testers<br>Default data version retention value - testers<br>Allow &quot;Do Not Delete&quot; for data version - testers</td>
<td>The default retention period of a data versioning task for testers, and whether testers can set the retention period to <strong>Do Not Delete</strong>. The default period is 5 days.</td>
</tr>
<tr>
<td><strong>MAX_RETENTION_DAYS_FOR_TESTER</strong></td>
<td>Max retention days for testers</td>
<td>See <a href="#maximum-retention-period-for-testers">Maximum Retention Period for Testers</a>.</td>
</tr>
<tr>
<td><strong>RESERVATION_PERIOD_TYPES</strong></td>
<td>Reservation period units</td>
<td>The units that users can select for a <a href="/articles/TDM/tdm_architecture/08_entity_reservation.md">reservation period</a>. At least one unit must be selected.</td>
</tr>
<tr>
<td><strong>RESERVATION_DEFAULT_PERIOD_UNIT</strong> and <strong>RESERVATION_DEFAULT_PERIOD_VALUE</strong></td>
<td>Default reservation period unit<br>Default reservation period value</td>
<td>The default reservation period of entities. The default period is 5 days.</td>
</tr>
<tr>
<td><strong>MAX_RESERVATION_DAYS_FOR_TESTER</strong></td>
<td>Max reservation days for testers</td>
<td>See <a href="#maximum-reservation-period-for-testers">Maximum Reservation Period for Testers</a>.</td>
</tr>
<tr>
<td><strong>TDM_LU_RETENTION_PERIOD_TYPE</strong> and <strong>TDM_LU_RETENTION_PERIOD_VALUE</strong></td>
<td>Execution history retention unit in TDM LU<br>Execution history retention value in TDM LU</td>
<td>The retention period (TTL) of each task execution in the TDM LU. Grouped in the window as <strong>Execution details retention period</strong>. These parameters replaced Fabric Globals. Click for more information about the <a href="/articles/TDM/tdm_implementation/04_fabric_tdm_library.md#set-ttl-time-to-live-on-the-tdm-luis">TTL of the TDM LUIs</a>.</td>
</tr>
<tr>
<td><strong>PERMISSION_GROUPS</strong></td>
<td>TDM permission groups</td>
<td>The list of the <a href="/articles/TDM/tdm_gui/02a_permission_group_mapping_window.md">TDM permission groups</a>: <strong>admin</strong>, <strong>owner</strong> and <strong>tester</strong>. This parameter is displayed in the General tab.</td>
</tr>
<tr>
<td><strong>GET_RESERVED_ENTITIES_LIMIT</strong></td>
<td>Entities shown in Reserved Entities window (0 = all)</td>
<td>Limits the number of entities displayed in the <a href="/articles/TDM/tdm_gui/13_reserved_entities_window.md">Reserved Entities window</a>. The default is 0, which displays all the reserved entities. This parameter replaced a Fabric Global and is displayed in the General tab.</td>
</tr>
</table>

### Update the TDM_GENERAL_PARAMETERS to Support Fabric Storage without a TTL

TDM enables setting a [retention period](/articles/TDM/tdm_gui/16_task_test_data_store_component.md#retention-period) (TTL) on the TDM tasks in order to save the task's entities in Fabric only for a limited period of time. However, if the [Fabric storage](/articles/32_LU_storage/01_LU_storage_overview.md) does not support a TTL for the LUIs, the TDM needs to limit the TDM task’s retention period options to either **Do not Delete** or **Do not Retain**.

Do the following in the **Retention & Reservation** tab of the General Parameters window:

1. Clear all the units of the **RETENTION_PERIOD_TYPES** parameter. The window then notes that users can only choose Do Not Delete or Do Not Retain.
2. Set the default retention period of data versioning, for both admin/owner users and testers, to **Do Not Delete**.
3. Click **Save Changes**.

## Parameters that Replaced Fabric Globals

From TDM 10.2 onwards, the following parameters are TDM general parameters. Before TDM 10.2, they were shared Globals set in the Fabric project. These parameters cannot be overridden at the environment or task level.

<table width="900pxl">
<tr>
<td width="250pxl"><strong>Parameter</strong></td>
<td width="200pxl"><strong>Display Name</strong></td>
<td width="450pxl"><strong>Description</strong></td>
</tr>
<tr>
<td><strong>MAX_NUMBER_OF_ENTITIES_IN_LIST</strong></td>
<td>Max entities shown in the Entity/Table details window for task execution</td>
<td>The maximum number of entities shown in the Entity/Table details window of a task execution and returned by the execution details APIs. The default is 100.</td>
</tr>
<tr>
<td><strong>TDM_SUMMARY_REPORT_LIMIT</strong></td>
<td>Max entities in execution report</td>
<td>The maximum number of entities in the <a href="/articles/TDM/tdm_gui/TDM_Task_Execution_Flows_APIs/07_get_task_execution_reports_APIs.md">task execution report</a>. The default is 10000.</td>
</tr>
<tr>
<td><strong>TDM_BATCH_LIMIT</strong></td>
<td>Max entities for execution status check (-1 = all)</td>
<td>Limits the number of entities for which the task execution retrieves the execution status. The default is -1 (all entities). See <a href="/articles/TDM/tdm_architecture/03_task_execution_processes.md">Task Execution Processes</a>.</td>
</tr>
<tr>
<td><strong>TDM_REF_UPD_SIZE</strong></td>
<td>Reference table update batch size</td>
<td>The number of records in each batch when TDM updates a reference table.</td>
</tr>
<tr>
<td><strong>TDM_POPULATE_JMX_STATS</strong></td>
<td>Collect JMX execution statistics for task executions</td>
<td>Indicates whether TDM runs the TDM <a href="/articles/TDM/tdm_implementation/12_tdm_error_handling_and_statistics.md">JMX statistics</a> flow. The default is false.</td>
</tr>
<tr>
<td><strong>POP_FULL_LU_HIERARCHY_IN_TDM_LU</strong></td>
<td>Include full entity hierarchy for a task execution in the TDM LU</td>
<td>Indicates whether the entity hierarchy is included when the task executions are synchronized into the TDM LU. The default is true.</td>
</tr>
<tr>
<td><strong>SUPPRESS_TABLE_LEVEL_SUPPRESS_FILE_SYSTEMS</strong></td>
<td>Exclude file system interfaces from table-level tasks</td>
<td>Indicates whether file system interfaces are excluded from table-level tasks.</td>
</tr>
<tr>
<td><strong>COMBO_MAX_COUNT</strong></td>
<td>Max values for a dropdown business parameter</td>
<td>The maximum number of distinct values of a combo business parameter. The default is 100. See <a href="/articles/TDM/tdm_implementation/07_tdm_implementation_parameters_handling.md">Parameters Handling</a>.</td>
</tr>
<tr>
<td><strong>TDM_DELETE_TABLES_PREFIX</strong></td>
<td>Target keys LU table prefix (for entity deletion)</td>
<td>The prefix of the target tables generated for <a href="/articles/TDM/tdm_implementation/08_tdm_implement_delete_of_entities.md">deleting entities</a>. The default is TAR_.</td>
</tr>
<tr>
<td><strong>TDM_PARAMETERS_SEPARATOR</strong></td>
<td>Separator for TDM parameter values</td>
<td>The separator used for parsing lists of values in TDM parameters, for example, the Fabric roles of a task creator. This parameter is read-only.</td>
</tr>
<tr>
<td><strong>MASKING_REPORT_FLAG</strong></td>
<td>Include masking details in execution reports</td>
<td>Indicates whether the task executions report their masking activities to the <a href="/articles/TDM/tdm_gui/TDM_Masking_Execution_Report.md">masking reports</a>. The default is false.</td>
</tr>
<tr>
<td><strong>INCLUDE_NON_SENSITIVE_FIELDS_IN_MASKING_REPORT</strong></td>
<td>Include non-sensitive fields in masking report</td>
<td>A new parameter in TDM 10.2. Set it to true to list all the fields of the masked tables in the masking execution report. By default, only the sensitive fields are listed.</td>
</tr>
</table>

The following former Globals are also general parameters, and are described above: IID_SEPARATOR, GET_RESERVED_ENTITIES_LIMIT, SYNTHETIC_ENVIRONMENT, AI_ENVIRONMENT, AI_DB_INTERFACE, CREATE_AI_K2SYSTEM_DB, TDM_LU_RETENTION_PERIOD_TYPE and TDM_LU_RETENTION_PERIOD_VALUE.

## Additional Task Parameters

The following parameters are displayed in the **Task Attributes** tab of the General Parameters window:

<table width="900pxl">
<tr>
<td width="250pxl"><strong>Parameter</strong></td>
<td width="200pxl"><strong>Display Name</strong></td>
<td width="450pxl"><strong>Description</strong></td>
</tr>
<tr>
<td><strong>CREATE_NEW_TASK_VERSION_ON_UPDATE</strong></td>
<td>Create new task version on update</td>
<td>Indicates whether saving the changes of a task creates a new task version. When it is set to false, the task is updated in place. When it is set to true, the previous versions of the task are set to inactive and are displayed as <a href="/articles/TDM/tdm_gui/14_task_management_window.md#inactive-tasks">inactive tasks</a>.</td>
</tr>
<tr>
<td><strong>TABLES_USE_SPLIT_API</strong></td>
<td>Use Scope for table search</td>
<td>When it is set to true, the table list of a table-level task is restricted to the selected interface and schema. See <a href="/articles/TDM/tdm_implementation/09_tdm_reference_implementation.md">Tables Implementation</a>.</td>
</tr>
<tr>
<td><strong>ENABLE_TABLE_LEVEL_PARTITION_FLOW</strong></td>
<td>Enable table partition count</td>
<td>When it is set to true, TDM uses the configured Broadway flow to calculate and display the table partition count in the task. See <a href="/articles/TDM/tdm_implementation/09b_table_partitions_implementation.md">Table Partitions Implementation</a>.</td>
</tr>
<tr>
<td><strong>ENABLE_PARAMETERS_AUTO_WIDTH</strong></td>
<td>Auto-fit parameter field width</td>
<td>When it is set to true, the business parameter fields in the task window fit their width to their content instead of having a fixed width. The default is false.</td>
</tr>
<tr>
<td><strong>MAX_DATE_RANGE_IN_MONTHS</strong></td>
<td>Execution Dashboard - date range limit</td>
<td>The maximum date range, in months, that can be selected in the <a href="/articles/TDM/tdm_gui/28_task_execution_dashboard.md">Task Execution Dashboard</a>.</td>
</tr>
</table>

[<img align="right" width="60" height="54" src="/articles/images/Next.png">](03_tdm_fabric_credentials.md)
