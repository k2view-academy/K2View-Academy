# TDM Library

The TDM Library includes all the utilities required to implement a TDM project and run TDM execution processes. It holds the following:

- [Shared Objects](#tdm-library---shared-objects)
- [TDM MTables](#tdm-library---MTables)
- [TDM LU](#tdm-lu)
- [TDM Tables Templates](#tdm-tables-templates)
- [TDM_Table level LU](09_tdm_reference_implementation.md) 
- [TDM_SetupExport LU](#tdm_setupexport-lu)

The TDM Library must be imported into the Fabric project created for TDM. 

## TDM Library — Shared Objects

### TDM Web Services

Deploy all TDM Web Services (APIs) to the Fabric project. These Web Services are invoked by the TDM self-service application and form its back-end layer.

Since TDM categories contain the product's Web Services, it is recommended to add the project's Web Services into separate categories, which would simplify the TDM version upgrade process.

### Generic TDM Interfaces

Import and deploy the following [interfaces](/articles/05_DB_interfaces/01_interfaces_overview.md) into the project's **Shared Objects**:
- **POSTGRESQL_ADMIN** — this is the admin connection to the [TDM PostgreSQL DB](/articles/TDM/tdm_architecture/02_tdm_database.md). This interface is used by the **TDMDB flow** within the **TDM LU** to create the TDM  PostgreSQL DB. 

- **TDM** — this is the connection to the [TDM PosgreSQL DB](/articles/TDM/tdm_architecture/02_tdm_database.md). Edit the IP address according to the environment. 

    Note that if you are working on a PostgreSQL DB over an SSL connection, you must edit the custom connection string of both the POSTGRESQL_ADMIN and TDM interfaces as follows:

    - jdbc:postgresql://[ip address]:5438/TDMDB?stringtype=unspecified&ssl=true&sslmode=verify-ca&sslrootcert=[full path of the .crt file]
    - Example:
      - jdbc:postgresql://localhost:5438/TDMDB?stringtype=unspecified&ssl=true&sslmode=verify-ca&sslrootcert=C:\k2view\pgSSL\cert\k2v_CA.crt 

    

- **TDM_SETUP_EXPORT_FILES** — added in TDM 10.2. The interface of the temporary folder of the [TDM setup export and import](/articles/TDM/tdm_gui/13a_tdm_setup_export_import.md) files. By default, the folder is ${FABRIC_HOME}/storage/TDM_EXPORT.

- [AI interfaces](17_tdm_ai_generation_implementation.md) — AI DB and Kubernetes interfaces. Starting from TDM V9.0, an integrated AI solution is available for generating synthetic data. The AI-related interfaces must be disabled if the AI machine is not installed and the AI-based data generation process is not in use.

### Shared Globals

From TDM V9.4 onwards, the TDM shared Globals are split into two files: 

- **Core Globals** (Implementation/SharedObjects/Java/src/com/k2view/cdbms/usercode/common/TDM/CoreGlobals/SharedGlobals.java) — this file contains internal TDM Globals that should **not** be overridden by the implementation; the file is overridden by the TDM upgrade.
- **Shared Globals** (Implementation/SharedObjects/Java/src/com/k2view/cdbms/usercode/common/TDM/SharedGlobals.java) — this file contains TDM Globals that can be edited by implementation (e.g., TDMDB_SCHEMA Global). The TDM upgrade merges any new Globals (if present) into this file but does not override the existing values.

From TDM 10.2 onwards, the following Globals have moved to the [TDM general parameters](/articles/TDM/tdm_configuration/02_tdmdb_general_parameters.md#parameters-that-replaced-fabric-globals) and are set in **Settings** > **General Parameters** window in the TDM App: 
- MAX_NUMBER_OF_ENTITIES_IN_LIST
- TDM_SUMMARY_REPORT_LIMIT
- TDM_BATCH_LIMIT
- TDM_REF_UPD_SIZE
- TDM_POPULATE_JMX_STATS
- POP_FULL_LU_HIERARCHY_IN_TDM_LU
- SUPPRESS_TABLE_LEVEL_SUPPRESS_FILE_SYSTEMS
- COMBO_MAX_COUNT
- TDM_DELETE_TABLES_PREFIX
- TDM_PARAMETERS_SEPARATOR
- MASKING_REPORT_FLAG
- GET_RESERVED_ENTITIES_LIMIT
- SYNTHETIC_ENVIRONMENT
- AI_ENVIRONMENT
- AI_DB_INTERFACE
- CREATE_AI_K2SYSTEM_DB
- TDM_LU_RETENTION_PERIOD_TYPE
- TDM_LU_RETENTION_PERIOD_VALUE.

  Note that Global values that were overridden in the project are **not** migrated by the upgrade. Review these parameters after the upgrade and set them again in the General Parameters window, if needed.

#### SEQ_CACHE_INTERFACE Global
A new Global, SEQ_CACHE_INTERFACE, was introduced in TDM V8.1. This Global is populated with the DB interface of the k2masking DB (PostgreSQL or Cassandra) and must be aligned with the Fabric System DB. From TDM V9.0 onwards, TDM sets the **TDM** interface as a default value for this Global:
- If you use Cassandra as the Fabric System DB, you must edit the SEQ_CACHE_INTERFACE Global and update its value to DB_CASSANDRA.
- If you wish to use the PostgreSQL DB as Fabric's system DB, do the following:
    - Open Fabric’s config.ini file and edit the [system_db] section’s attributes, including the SYSTEM_DB_DATABASE attribute to be aligned with the DB interface set in this Global. 

#### TDMB_SCHEMA Global

- This Global holds the TDM DB schema name. By default, it is populated with **public**. Edit it if you wish to create a schema other than 'public' for the TDM DB. 
- Always restart Fabric after updating this Global.

#### POP_FULL_LU_HIERARCHY_IN_TDM_LU Parameter
From TDM 10.2 onwards, this setting is a [TDM general parameter](/articles/TDM/tdm_configuration/02_tdmdb_general_parameters.md#parameters-that-replaced-fabric-globals) and is no longer a Global. By default, this parameter is set to **true**. Set it to **false** to exclude the entity hierarchy when synchronizing task executions to the TDM LU. Excluding the hierarchy prevents duplicate records when child entities participate in multiple parent-child relationships.

### Shared Functions

The TDM shared functions are saved in the **TDM** [Logic file](/articles/04_fabric_studio/09_logic_files_and_categories.md). 

Import the TDM shared functions into your project. Note that since the TDM category contains the product's functions, it is recommended to add the project's shared functions to a separate category (Logic file) in order to simplify the TDM version upgrade process.

## TDM Library — MTables

In TDM V8.1, the previous TDM translation has been replaced with [MTables](/articles/09_translations/06_mtables_overview.md) to support development on both Fabric Studios: Desktop-Studio and Web-Studio.

The following MTables have been added to the **References** by the TDM Library. Note that you **must deploy the Reference to Fabric** after updating the MTables:

<table width="900pxl">
<tbody>
<tr>
<td valign="top" width="200pxl">
<p><strong>Item&nbsp;</strong></p>
</td>
<td valign="top" width="300pxl">
<p><strong>Description&nbsp;</strong></p>
</td>
<td valign="top" width="400pxl">
<p><strong>Instructions&nbsp;</strong></p>
</td>
</tr>
<td valign="top" width="200pxl">
<p><h5>MigrateList</p>
</td>
<td valign="top" width="300pxl">
<p>Defines the interface name and the SQL query, or alternatively the Broadway flow, to generate the entity list when running a task with a Predefined entity list selection method for the entity's subset; one record per LU and environment name. The environment can be empty.</p>
</td>
<td valign="top" width="400pxl">
<p>Populate this table for each Logical Unit. A separate record must be created for each Logical Unit in the Fabric project, apart from the TDM product LUs (TDM, TDM_TableLevel and TDM_SetupExport) and the dummy LU of the post-execution processes. &nbsp;</p>
<p>If there is a need to define a query per source environment, populate the source environment name and create a separate record for each Logical Unit and source_env_name combination. Otherwise, leave the source environment empty.</p>

   <p><strong>Example 1:</strong></p>
  <ul><li>lu_name = CUSTOMER</li>
    <li>source_env_name is empty</li>
    <li>interface_name = CRM_DB</li>
    <li>ig_sql = Select customer_id from customer limit 1000;</li></ul>
    <p><strong>Example 2:</strong></p>
    <ul><li>lu_name = CUSTOMER</li>
    <li>source_env_name is empty</li>
    <li>external_table_flow = getEntityListFlow</li>   
</td>
</tr>
<tr>
<td valign="top" width="200pxl">
<p><h5>MigrateListQueryFormats</p>
</td>
<td valign="top" width="300pxl">
<p>Supports special syntax for <strong>extract tasks </strong>when creating the LU instance query based on the MigrateList table. Each LUI consists of a concatenation of the source environment, IID, version name and version datetime.</p>
<p>Click to read more about <a href="01_tdm_set_instance_per_env_and_version.md">LUI structure for TDM implementation</a>.</p>
<p>This table is required for databases that do not support the standard &lsquo;||&rsquo; syntax for concatenated strings, e.g., sqlServer.</p>
</td>
<td valign="top" width="400pxl">
<p>Populate 2 records for each database, one record with version_ind&nbsp;&lsquo;true&rsquo; and another with&nbsp;version_ind&nbsp;&lsquo;false&rsquo;.&nbsp;</p>
  <p><strong>Example 1:</strong> </p>
<ul> <li>interface_type = sqlserver </li>
<li>version_ind = true </li>
<li>query_format = CONCAT(&lt;source_env_name&gt;,'_',&lt;entity_id&gt;,'_',&lt;task_name&gt;,'_',&lt;timestamp&gt;)</li>
</ul>
<p><strong> Example 2:</strong></p>
<ul><li>interface_type = sqlserver </li>
<li>version_ind = false </li>
<li>query_format = CONCAT(&lt;source_env_name&gt;,'_',&lt;entity_id&gt;)</li>
  </ul>
<p>Note that the examples use the default LUI separator, '_'. If the <a href="/articles/TDM/tdm_configuration/02_tdmdb_general_parameters.md#lui-separator-parameters">IID_SEPARATOR</a> general parameter is set to a different value, use this value in the query_format.</p>
</td>
</tr>
<tr>
<td valign="top" width="200pxl">
<p><h5>RefList</p>
</td>
<td valign="top" width="300pxl">
<p>Defines the list of available tables related to a Business entity, a list that can be included on a <strong>TDM task</strong> for <strong>Entities and referential data</strong>. Additionally, it can be used for setting different interface/schema/table name between the source and target environments for table level </p>
<p>Click to read more about <a href="09_tdm_reference_implementation.md">Tables implementation</a>.</p> 
</td>
<td valign="top" width="400pxl">
<p>A separate record must be created for each table. Set the LU name on each record.</p>
</td>
</tr>
<tr>
<td><h5>TableLevelInterfaces and TableLevelDefinitions</h5></td>
<td>These MTables define special handling of tasks with tables.</td>
<td>A separate record must be set for each DB or table. 
<p>Click to read more about <a href="09_tdm_reference_implementation.md">Tables implementation</a>.</p>  
</td>    
</tr>    
<tr>
<td valign="top" width="200pxl">
<p><h5>PostAndPreExecutionProcess </p>
</td>
<td valign="top" width="300pxl">
<p>Defines the list of pre-execution and post-execution flows to run before or at the end of a task's execution. For example, a process that sends a mail to notify the user when the task's execution ends, or a process that populates a mapping table before the LU execution starts.</p>
<p>Each process is implemented as a Broadway flow.</p>
</td>
<td valign="top" width="400pxl">
<p>Populate the list of Broadway flows, the LU of the Broadway flow and the process type (pre/post). Each flow can have external parameters that can be overridden by the task's creator. The LU can be empty if the processes are defined under Shared Objects, whereby the TDM task execution process sets the LU Name to TDM when running Batch commands to carry out pre/post execution processes. Redeploy the LUs populated in this table, the TDM LU, and the Web Services.  </p>
</td>
</tr>
<tr>
<td valign="top" width="200pxl">
<p><h5>ChildLink</p>
</td>
<td valign="top" width="300pxl">
<p>Mapping parent and child IDs.&nbsp;</p>
<p>Click for more information about <a href="/articles/TDM/tdm_overview/03_business_entity_overview.md">TDM Business Entities</a> and how to <a href="/articles/TDM/tdm_implementation/06_tdm_implementation_support_hierarchy.md">support a hierarchy</a> when implementing the LUs.</p>
</td>
<td valign="top" width="400pxl">
<p>A record must be added to this table for each parent-child relationship. The parent_lu field must be populated with the name of the parent LU and the child_lu field must be populated with the name of the child LU.</p>
<p>Both SQLs, populated in child_lu_eid_sql and child_lu_tar_eid_Sql fields, must run on the parent LU and get the source and target child IDs for each parent ID.</p>
<p><strong>Example:</strong><u><br /></u>Customer LU is the parent of the Orders LU. <br />ChildLink of the Customer LU must be populated as follows:</p>
<ul>
<li><strong>parent_lu = </strong>CRM</li>    
<li><strong>child_lu = </strong>Orders</li>
<li><strong>child_lu_eid_sql = </strong>select order_id from subscriber</li>
<li><strong>child_lu_tar_eid_sql = </strong>select order_id from tar_subscriber</li>    
</ul>
<p>The parameters — tables, subscriber and tar_subscriber — must all be defined in the CRM LU schema.</p>  
</td>
</tr>
<tr>
<td valign="top" width="200pxl">
<p><h5>LuParams</p>
</td>
<td valign="top" width="300pxl">
<p>This table is used for populating business parameters.&nbsp;</p>
</td>
<td valign="top" width="400pxl">
<p>The COLUMN_NAME is populated by the name of the parameter and the SQL is populated by the SQL query that gets the values for the defined parameter.</p>
<p>Click for more information about <a href="/articles/TDM/tdm_implementation/07_tdm_implementation_parameters_handling.md">handling parameters</a>. </p>
</td>
</tr>
<tr>
<td valign="top" width="200pxl">
<p><h5>LuParamsMapping</p>
</td>
<td valign="top" width="300pxl">
<p>This table is used for populating business parameters when the <stong>parameters coupling mode</stong> is set.&nbsp;</p>
</td>
<td valign="top" width="400pxl">
<p>Map each parameter to an LU table's field.</p>
<p>Click for more information about <a href="/articles/TDM/tdm_implementation/07_tdm_implementation_parameters_handling.md">handling parameters</a>. </p>
</td>
</tr>     
<tr>
    <td><h5>AI configuration tables</h5></td>
    <td> Configuration settings for AI-based data generation.</td>
    <td>Click for more information about <a href>AI-based data generation implementation</a></td>
    </tr>
<tr>
    <td valign="top" width="200pxl">
    <p><h5>TDMCleanUp</p>
    </td>
    <td>Defines the list of the TDM DB tables to be cleaned up by the TDM cleaning-up process. This table defines the Delete statement on each table and a cleanup indicator indicates whether the table should be cleaned up by the TDM cleaning-up process.</td> 
     <td>
         <p>Set the cleanup_ind field to FALSE to exclude a table from the cleanup process.</p>
        <p>Edit the OVERRIDE_CLEANUP_RETENTION_PERIOD field for the relevant TDM tables to override the default cleanup retention period. From TDM 10.2 onwards, the value of this field is in days.</p>
        <p>Additional TDM tables can be added to the cleanup configuration, and the corresponding DELETE statements can be customized as needed.</p>
     </td> 
    </tr>    
<tr>
    <td valign="top" width="200pxl"><p><h5>TDMErrorFriendlyMessages</p></td>
    <td>Added in TDM 10.2. Defines the user-friendly messages that the TDM App displays for common execution errors.</td>
    <td>Add records to define messages for the project's errors. Click for more information about <a href="12_tdm_error_handling_and_statistics.md#user-friendly-error-messages">user-friendly error messages</a>.</td>
</tr>
<tr>
    <td valign="top" width="200pxl"><p><h5>TDMSetupExportValidations</p></td>
    <td>Added in TDM 10.2. Defines the validations of the <a href="/articles/TDM/tdm_gui/13a_tdm_setup_export_import.md">TDM setup import</a>.</td>
    <td>A product MTable. No changes are needed.</td>
</tr>
</tbody>
</table>





### Broadway Generic Flows and Templates

The Fabric TDM Library includes a set of built-in generic Broadway flows and templates, designed to easily add the TDM setup to the LU. 

## TDM LU

The TDM Logical Unit must be deployed to the Fabric project. It has the following tasks:

- Saving information about executed TDM tasks. The TDM Portal provides execution statistics and reports based on the data in the TDM LU. The LUI of the TDM LU is a unique task_Execution_id generated by the TDM Portal for each executed task. 
- [Task execution jobs](/articles/TDM/tdm_architecture/03_task_execution_processes.md) are included within the TDM LU.
- The TDM cleanup job that cleans the TDM DB is defined under the TDM LU. 
- TDM Agent job - the **`initRefreshTaskDesc`** Broadway job scans the TDM tasks and updates their descriptions in a dedicated table, which the TDM Agent uses to match tasks to user requests. This job runs only if the [TDM Agent](/articles/TDM/tdm_agent/01_tdm_agent_overview.md) extension is installed.
- **From TDM V7.6 onwards, the TDM Portal code is included in the TDM LU**: The TDM Portal code is saved under the Web sub-folder in the TDM LU. Note that the Web directory can only be viewed using the Fabric Web Studio. If you use the Desktop Studio, you can right-click the TDM LU > Open Folder and view the Web folder in the Windows File Explorer.
- TDM V7.6 and onwards includes the TDM DB upgrade scripts and a flow.

### Set TTL (Time To Live) on the TDM LUIs

TDM enables setting TTL (Time To Live) on the TDM LUIs. The default TTL period is 10 days. The TDM LUI's TTL depends on the following [TDM general parameters](/articles/TDM/tdm_configuration/02_tdmdb_general_parameters.md#retention-and-reservation-parameters). From TDM 10.2 onwards, they are displayed as **Execution details retention period** in the Retention & Reservation tab of the General Parameters window. Before TDM 10.2, they were shared Globals.

- **TDM_LU_RETENTION_PERIOD_TYPE** — by default, it is populated by 'Days'. This parameter can have one of the following values: Minutes, Hours, Days, Weeks or Years.
- **TDM_LU_RETENTION_PERIOD_VALUE** — by default, it is populated with the value 10. The task execution does not set a TTL on the TDM LUIs when this value is zero or empty.

<!-- TODO: The General Parameters window validates TDM_LU_RETENTION_PERIOD_VALUE as a number greater than 0 and rejects an empty value, so the TTL can no longer be disabled from the window, although the backend still skips the TTL when the value is 0 or empty. Product decision needed. -->
​    

### TDM Deploy Flow

The **deploy.flow** process runs the following activities upon the TDM LU deployment:

- Deployment of the project's environments to Fabric.
- Creating the k2masking keyspace in Cassandra, if it does not already exist.
- TDM V7.6 has added creation of the TDM PostgreSQL DB: The TDM deploy flow creates the TDM DB tables, sequences, views and functions.
- Note:
    - TDM V8.0 has added the environment's deployment if the **TDM_DEPLOY_ENVIRONMENTS** Global is set to **true**. This Global is set to **true**, by **default**. The environment's file is taken from the project directory. If you do not wish to deploy the environments to Fabric, set the TDM_DEPLOY_ENVIRONMENTS to false. 


### TDM LU Deployment

Deploy the TDM LU to Fabric. **From TDM 7.6 onwards, deploying the TDM LU also deploys the TDM Portal into the Web applications**. 

Notes:

- Deploy the TDM LU to the local debug Fabric server using the [soft deploy](/articles/16_deploy_fabric/01_deploy_Fabric_project.md#soft-deploy) option, or stop the TDM jobs on the local Fabric before deploying the TDM LU to a remote Fabric server, thus avoiding a parallel execution of TDM jobs on the same TDM DB. 
- The apps.json file in the TDM LU overrides the list of web applications in Fabric. Open the file and edit it before the TDM LU deployment, if needed.


## TDM Tables Templates

Before TDM 10.2, the TDM_LIBRARY LU held the TDM tables that had to be copied to the project's LUs. **TDM 10.2 has removed the TDM_LIBRARY LU**. Its tables (FABRIC_TDM_ROOT, LU_PARAMS and TDM_BE_IIDS) and their populations are now provided as templates under **SharedObjects/Templates/TDM/TDMTables/**. The template files have the **.temp** suffix.

The [TDMLUInitBasedOnFabric flow](05_tdm_lu_implementation_general.md#ii-adding-the-tdm-setup-to-the-lu) copies these tables to the LU (copyTDMTables.flow) and adds the ROOT_TABLE_NAME and ROOT_COLUMN_NAME Globals to the LU (copyGlobalsTDM.flow).

The upgrade to TDM 10.2 removes the TDM_LIBRARY LU from the project (RemoveTDMLibraryLU and DropTDMLibraryLU).

### Globals

#### LU level [Globals](/articles/08_globals/01_globals_overview.md) 

- Populate the **ROOT_TABLE_NAME** Global using the main source table(s). You can populate several tables, separated by a comma. 

  Examples: 

  - CUSTOMER 
  - CUSTOMER, ACCOUNT 

- Populate the **ROOT_COLUMN_NAME** Global using the entity ID's column. These Globals are needed for setting the IS_INSTANCE_ID column correctly in [TDM_SEQ_MAPPING](/articles/19_Broadway/actors/08_sequence_implementation_guide.md#sequence-mapping) TDM DB table. Note that the number and order of root column names must be aligned with the number and order of the tables that are populated in **ROOT_TABLE_NAME**. 

  Examples:

  <table width="900pxl">
  <tr>
  <td><strong>ROOT_TABLE_NAME</strong></td>
  <td><strong>ROOT_COLUMN_NAME</strong></td>
  </tr>
  <tr>
  <td>CUSTOMER</td>
  <td>CUSTOMER_ID</td>
  </tr>
  <tr>
  <td>CUSTOMER, ACCOUNT</td>
  <td>CUSTOMER_ID, CUSTOMER_ID</td>
  </tr>
  <tr>
  <td>CUSTOMER, ACCOUNT_DATA</td>
  <td>CUSTOMER_ID, ACC_CUST_ID</td>
  </tr>  
  </table>

### LU Tables

- **FABRIC_TDM_ROOT** — the Root table of each LU. This table contains the following columns:

  - K2_TDM_EID — populated by the LU instance ID. 
  - IID — populated by the entity ID without the concatenation of the source environment, version name and version datetime.
  - SOURCE_ENV — populated by the source environment name of the TDM task.
  - TASK_NAME — version name, populated with a task name for a [Data Versioning](/articles/TDM/tdm_overview/02_tdm_glossary.md#data-versioning) task.
  - TIMESTAMP — version datetime, populated by a [Data Versioning](/articles/TDM/tdm_overview/02_tdm_glossary.md#data-versioning) task. 

  **Example:** 

  <table width="900pxl">
  <tbody>
  <tr>
  <td valign="top" width="200pxl">
  <p><strong>K2_TDM_EID</strong></p>
  </td>
  <td valign="top" width="100pxl">
  <p><strong>IID</strong></p>
  </td>
  <td valign="top" width="200pxl">
  <p><strong>SOURCE_ENV</strong></p>
  </td>
  <td valign="top" width="200pxl">
  <p><strong>TASK_NAME</strong></p>
  </td>
  <td width="200pxl" valign="top">
  <p><strong>TIMESTAMP</strong></p>
  </td>
  </tr>
  <tr>
  <td valign="top" width="200pxl">
  <p>PROD_1</p>
  </td>
  <td valign="top" width="100pxl">
  <p>1</p>
  </td>
  <td valign="top" width="200pxl">
  <p>PROD</p>
  </td>
  <td valign="top" width="200pxl">
  <p>&nbsp;</p>
  </td>
  <td width="200pxl" valign="top">
  <p>&nbsp;</p>
  </td>
  </tr>
  <tr>
  <td valign="top" width="200pxl">
  <p>PROD_1_copyCust_20201105090000</p>
  </td>
  <td valign="top" width="100pxl">
  <p>1</p>
  </td>
  <td valign="top" width="200pxl">
  <p>PROD</p>
  </td>
  <td valign="top" width="200pxl">
  <p>copyCust</p>
  </td>
  <td width="200pxl" valign="top">
  <p>20201105090000</p>
  </td>
  </tr>
  </table>

- **LU_PARAMS** — parameters table. This table must be added to each LU schema even when it is not required for defining parameters in the LU. The LU_PARAM table holds only the ENTITY_ID and SOURCE_ENVIRONMENT fields.

  Click for more information about [TDM parameter handling](/articles/TDM/tdm_implementation/07_tdm_implementation_parameters_handling.md).

  

## TDM_TableLevel LU

Starting from TDM V9.0, extracted tables are stores in a new LU — TDM_TableLevel. Each table is stored as a separate LUI. For more information, read [Tables Implementation](09_tdm_reference_implementation.md).

## TDM_SetupExport LU

Added in TDM 10.2. This LU stores the [TDM setup exports and imports](/articles/TDM/tdm_gui/13a_tdm_setup_export_import.md). Each export, and each uploaded import file, is stored as a separate LUI, together with its metadata. Deploy this LU to Fabric to enable the TDM setup export and import.


[![Previous](/articles/images/Previous.png)](03_tdm_fabric_implementation_flow.md)[<img align="right" width="60" height="54" src="/articles/images/Next.png">](05_tdm_lu_implementation_general.md)
