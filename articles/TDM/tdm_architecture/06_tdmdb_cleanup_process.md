# TDM Cleanup Process

The **TDMDB_CleanUp** job is defined in the **TDM LU**. Its purpose is to clean up old inactive records from the [TDM DB](02_tdm_database.md). 

The list of TDM tables to be cleaned and deleted is retrieved from the [TDMCleanup](/articles/TDM/tdm_implementation/04_fabric_tdm_library.md#tdmcleanup----) MTable object. The cleanup process gets all the records whose **cleanup_ind** field is **true**, and it runs a `DELETE` statement on each relevant table. 

After the DELETE statements, the cleanup process runs ANALYZE on each cleaned table to update the table's statistics.

The following cleanup parameter is defined in [tdm_general_parameters](02_tdm_database.md#tdm_general_parameters):

- **CLEANUP_RETENTION_PERIOD** – The retention period (in days) for inactive records. The cleanup process deletes inactive records that are older than this retention period.
   By default, this value is set to **7** days, meaning that inactive records updated more than a week ago are deleted from the TDM DB.

Update this parameter in the [General Parameters window](/articles/TDM/tdm_gui/13b_general_parameters_window.md) of the TDM App to configure a different retention period.

Note that before TDM 10.2, this parameter was named **cleanup_retention_period** and its value was set in months (the default was 0.25 months). The upgrade to TDM 10.2 renames the parameter and converts its value to days. The upgrade also converts the **OVERRIDE_CLEANUP_RETENTION_PERIOD** values of the project's TDMCleanUp MTable from months to days (x365/12), using the UpgradeCleanupRetentionToDays flow.

Starting with **TDM 9.5**  the **TDMCleanUp** MTable has been moved from the **TDM LU** to the **Reference LU**. In addition, a new field, **OVERRIDE_CLEANUP_RETENTION_PERIOD**, has been added to this MTable. This field allows **overriding the default cleanup retention period** for specific tables. From TDM 10.2 onwards, its value is set in days.

**Note:** 

- By default, the retention period is set to **180 days** for the **TASK_EXECUTION_SUMMARY** and **TASK_REF_EXE_STATS** tables. A longer retention period is required for these tables because their data is used by the [**TDM Usage Reports**](/articles/TDM/tdm_gui/TDM_Dashboard_User_Guide.md).
- By default, the retention period is set to **360 days** for the masking tables: **TASK_EXECUTION_MASKING_INFO**, **TDM_EXE_CATALOG_CLASSIFICATION_GENERATORS** and **TDM_EXE_CATALOG_FIELD_INFO**. Their data is used by the [masking reports](/articles/TDM/tdm_gui/TDM_Masking_Execution_Report.md).

### How do I Run the TDM Cleanup Process?

By default, the **TDMDB_CleanUp** job is scheduled to run automatically every 7 days in the TDM Jobs table. You can set it to run manually or set a different time interval for an automatic execution.

Click for more information about the [Jobs table](/articles/20_jobs_and_batch_services/03_create_a_new_user_job.md#step-4). 




[![Previous](/articles/images/Previous.png)](04_task_execution_overridden_parameters.md)[<img align="right" width="60" height="54" src="/articles/images/Next.png">](07_tdm_parameters_handling.md)



  
