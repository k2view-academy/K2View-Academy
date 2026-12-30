# TDM Error Handling and Statistics Flows

The TDM library includes a set of generic flows for error handling and statistics gathering that are based on Broadway capabilities and are tailored for TDM business requirements. 

These generic flows gather errors and statistics during task executions and populate them into dedicated tables. This data is used for monitoring TDM tasks and creating TDM execution reports.

### How Do I Perform Error Handling in TDM?

The TDM library includes 2 utility flows that handle errors during the execution of TDM tasks:

* PopulateTableErrorsWithFailed.flow
* PopulateTableErrorsWithReject.flow

Both utilities invoke the internal **PopulateTableErrors.flow** in order to populate data about errors into the **task_exe_error_detailed** table. The difference between the utilities is that PopulateTableErrorsWithFailed.flow sets the entity_status on a session level:

~~~
ENTITY_STATUS = failed 
~~~

PopulateTableErrorsWithFailed.flow also sets the error category as *Entity Failed* in the **task_exe_error_detailed** table, while PopulateTableErrorsWithReject.flow sets a record as *Record Rejected*.

The error handling utility is invoked from each Load flow's **Load Data To Target** Stage. An error can be suppressed in order to continue a task execution and to reach the statistics gathering step.

By default, the **PopulateTableErrorsWithFailed** is invoked and the **Suppress** checkbox is unchecked, that is, the entity is rejected due to the error:

![image](images/12_tdm_err_stat_01.PNG)

If a record needs to be rejected - instead of failing an entire entity - replace the Inner flow name with **PopulateTableErrorsWithReject** and check the **Suppress** checkbox.

[Click to learn how to use the ErrorHandling Actor](/articles/19_Broadway/actors/06_error_handling_actors.md#how-do-i-use-the-errorhandler-actor).

### Table-Level Errors

From TDM 10.2 onwards, the errors of table-level executions are written to the **task_exe_error_detailed** table in a compact form:

- One record is created for each distinct error per partition and table.
- The **error_count** column holds the number of occurrences of the error.
- The **sample_keys** column holds sample keys of the failed records. The number of sample keys is set in the **TDM_TABLE_LEVEL_MAX_ERROR_SAMPLES** Global of the TDM_TableLevel LU (default: 5).
- At most 50 distinct errors are recorded for each partition. The remaining errors are aggregated.

### Execution Status

From TDM 10.2 onwards, a task execution that ends with failed entities, tables or processes gets the **Completed with errors** status. This status is set when the [USE_COMPLETED_WITH_ERRORS_STATUS](/articles/TDM/tdm_configuration/02_tdmdb_general_parameters.md#completed-with-errors-status) general parameter is set to **true** (default). Click for more information about the [task execution status](/articles/TDM/tdm_gui/26_task_execution.md#task-execution-status).

### User-Friendly Error Messages

From TDM 10.2 onwards, the TDM App displays common errors as user-friendly messages. The messages are defined in the **TDMErrorFriendlyMessages** MTable. Each record defines a message and the errors it matches:

- An error matches a record by its **error_code**, by its **match_pattern** (a regular expression that is matched to the error text, not case-sensitive), or by both.
- If an error matches several records, the record with the lowest **priority** value is used.
- The message can include **$1** to **$9**, which are replaced by the groups captured by the match_pattern, and **{original}**, which is replaced by the original error.
- The **interface_type** field is not used for matching.

Add records to this MTable to define messages for the project's errors, and deploy the References to Fabric.

### How Do I Gather Statistics in TDM?

#### TDM Task Execution Report

The [task execution report](/articles/TDM/tdm_gui/28_task_execution_dashboard.md) includes the Statistics Report tab that compares the number of records in each table in the source and target environments.  

The TDM library includes the **StatsLoader** Broadway Actor that populates the statistics data into **task_exe_stats_detailed** TDM DB table. The generated load flows include the following 2 Broadway Actors:

- **StatsReader** - gets the load statistics from the **DbLoad** Actor that loads the data to the target DB. 
- **StatsLoader** - gets the statistical information from the StatsReader Actor and populates it in task_exe_stats_detailed TDM DB table. This table is extracted by the [task execution report API](/articles/TDM/tdm_gui/TDM_Task_Execution_Flows_APIs/07_get_task_execution_reports_APIs.md#get-task-execution-summary-report) to generate the Statistics Report tab of the Task Execution Report.

  Note: Starting with TDM 9.4, the *StatesLoader* Actor includes an additional input argument: *table*, which is populated by the [TDMLUInitBasedOnFabric flow](05_tdm_lu_implementation_general.md#tdmluinitbasedonfabric-flow-execution) with the loaded table name. Verify that the table input argument is correctly populated in the load flow.

See an example below:

![image](images/12_tdm_err_stat_02.PNG)



#### TDM Custom JMX Statistics

Fabric provides [JMX metrics](/articles/34_JMX_statistics/01_JMX_overview.md) to enable comprehensive and low-resolution monitoring and management of applications. The JMX metrics can be accessed using monitoring tools such as Grafana. Additionally, Fabric enables adding [customized JMX statistics](/articles/34_JMX_statistics/03_JMX_custom.md) for a better monitoring. 

TDM 7.6 adds the following customized JMX metrics in order to have a better monitoring on the TDM executions. The metrics are extracted from the TDMDB by the TDM LU sync: 

- **TotalLoadedRecordsPerLoadFlow** - number of records loaded to the target DB by each load Broadway flow. The following information is provided:

  - LU name (luName)
  - Table name (tableName)
  - Flow name (flowName)
  - Number of records (RecCount)

  Note that the custom metrics are added as the **broadwayFlow** JMX metrics provide data about the number of flow executions and not about the total number of records, loaded by each flow. 

- **TaskExecutionPerBE** - number of task executions per Business Entity (BE). The following information is provided:

  - BE name (beName)
  - Number of executions (RecCount)

- **TaskExecutionPerBEAndStatus** - number of task executions per Business Entity (BE) and execution status. The following information is provided:

  - BE name and execution status, concatenated by '#'. For example: Customer#completed

  - Number of executions (RecCount)

- **TotalTaskExecutions** - total number of task executions. 

- **TotalTaskExecutionsPerStatus** - total number of task executions per execution status.

**Implementation Guidelines** 

Set the **TDM_POPULATE_JMX_STATS** [general parameter](/articles/TDM/tdm_configuration/02_tdmdb_general_parameters.md#parameters-that-replaced-fabric-globals) to **true** to enable the execution of **populationJMX** population flow on TASK_EXECUTION TDM LU table. Before TDM 10.2, this setting was a shared Global.

Notes:

- Each task execution is accumulated as one execution even if the task contains multiple LUs.
- TDM 8.0 required adding the fnTDMJMXStats enrichment function to the TDM LU (TASK_EXECUTION LU table) to enable the TDM customized JMX metrics. TDM 8.1 does not require this manual edit of the TDM LU schema. Instead, you need to set the **TDM_POPULATE_JMX_STATS** parameter to **true**. 

[![Previous](/articles/images/Previous.png)](10_tdm_generic_broadway_flows.md)[<img align="right" width="60" height="54" src="/articles/images/Next.png">](11c_predefined_entity_list.md)
