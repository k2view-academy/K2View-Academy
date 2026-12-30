# Task — Test Data Store Component

The **Test Data Store** component is the [Fabric](/articles/TDM/tdm_architecture/01_tdm_architecture.md#fabric) ETL and storage layer, and it is mandatory on each task. It has 2 attributes:

## Create Data Snapshot Checkbox

Check the checkbox to create a [Data snapshot (version)](15_data_flux_task.md) for the extracted entities and/or tables. 

### Entities

This checkbox is clear by default. The checkbox can be checked whenever the Source' **Policy for fetching data** gets the data from the source environment or the task synthetically generates new entities. 

### Tables 

This checkbox is checked since each task execution that gets the data from the source environment,  creates a new data snapshot (version) on each extracted table.

## Retention Period

The retention period is set on the extracted entities and/or tables. When this period ends, the task's entities and/or tables are **automatically deleted** from Fabric and are no longer available. 

The **Retention Period** field includes a lock icon. By default, the field is locked and cannot be unlocked. When **Create Data Snapshot (Version)** is selected for an entity-based task, the task creator can unlock the field, allowing the task runner to override the retention period at execution time.

#### Retention Period Values

- **Do not delete** - do not delete from Fabric. 

- **Do not retain** - avoid saving the task's entities and/or tables in Fabric. This option can be used, for example, for running an extract task on a large subset of entities in order to populate TDM parameter tables on each entity without saving the entities into Fabric.

- Setting a time measuring unit (e.g., minutes, hours, days) and a corresponding value. For example, save the data in Fabric for 2 days. When this set period ends, the data will automatically be deleted from Fabric.

  Notes:
  - The time measuring unit and value can be set only if the Fabric storage supports TTL (Time to Live). Otherwise, the task window must be [configured](/articles/TDM/tdm_configuration/02_tdmdb_general_parameters.md#update-the-tdm_general_parameters-to-support-fabric-storage-without-a-ttl) to display only the **Do not delete** and **Do not retain** options.
  - The **retention period** can be set in the units set in the **RETENTION_PERIOD_TYPES** general parameter: **minutes**, **hours**, **days**, **weeks** or **years**.
  - The retention period of a tester cannot exceed the **MAX_RETENTION_DAYS_FOR_TESTER** general parameter. Units that are longer than this maximum are not displayed to testers.
  - The **Do not delete** option for data versioning is available according to the **VERSIONING_ALLOW_DO_NOT_DELETE** general parameter (admin and owner users) and the **VERSIONING_ALLOW_DO_NOT_DELETE_FOR_TESTERS** general parameter (testers).
  - The default retention period, the units and the maximum retention period are set in the [retention and reservation general parameters](/articles/TDM/tdm_configuration/02_tdmdb_general_parameters.md#retention-and-reservation-parameters). These parameters replace the tdm_gui_params parameter of earlier TDM versions.

#### Default Retention Period

- Data versioning checkbox is clear - the period set in the **RETENTION_DEFAULT_PERIOD_UNIT** and **RETENTION_DEFAULT_PERIOD_VALUE** general parameters (default: Do not delete).
- Data versioning checkbox is checked -
  - Entities: the period set in the **VERSIONING_RETENTION_PERIOD_UNIT** and **VERSIONING_RETENTION_PERIOD_VALUE** general parameters for admin and owner users, or in the **VERSIONING_RETENTION_PERIOD_UNIT_FOR_TESTERS** and **VERSIONING_RETENTION_PERIOD_VALUE_FOR_TESTERS** general parameters for testers (default: 5 days).
  - Tables: Do not delete, if Do not delete is allowed for the user.

- If the Fabric storage does not support TTL, set the default retention periods to Do not delete. See [Support Fabric Storage without a TTL](/articles/TDM/tdm_configuration/02_tdmdb_general_parameters.md#update-the-tdm_general_parameters-to-support-fabric-storage-without-a-ttl).   

 [![Previous](/articles/images/Previous.png)](15_task_subset_component.md)[<img align="right" width="60" height="54" src="/articles/images/Next.png">](17_task_target_component.md)
