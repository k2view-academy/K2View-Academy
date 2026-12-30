# Environment Window - Environment Summary Section

The Environment Summary section on the right side of the Environment window displays a summary of the environment and statistics on the tasks executed over the last month:

- Processed Entities, the number of entities processed by tasks executed on the environment over the last month. For example, last month two tasks were executed on ENV1: 
  - Task 1 copied 20 entities. 
  - Task 2 copied 100 entities.
  - The total number of processed entities on ENV1 = 120.
- Tasks, the number of active tasks on the environment per task execution status which can be either **Active** or **On hold**. 
- Users, the number of users (IDs in the figure) and user groups that are [attached to a role](10_environment_roles_tab.md#testers) in the environment.
- Execution Status, the number of tasks executed on an environment over last month per execution status, for example, completed, failed or stopped. The **Completed with errors** status is displayed when the [USE_COMPLETED_WITH_ERRORS_STATUS](/articles/TDM/tdm_configuration/02_tdmdb_general_parameters.md#completed-with-errors-status) general parameter is set to true, or when executions with this status exist. 

See the example below: 

![env summary](images/environment_summary.png)

The displayed data is view only and cannot be edited. 

 



  [![Previous](/articles/images/Previous.png)](08_environment_window_general_information.md)[<img align="right" width="60" height="54" src="/articles/images/Next.png">](10_environment_roles_tab.md)

