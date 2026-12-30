# TDM App Overview

The TDM App is a web-based application that helps users to easily control and manage test data. It has 2 main functions:

- TDM administrative activities - this function defines TDM Business Entities, system, environments, permissions and reports.
- TDM copy activities - this function creates and executes TDM tasks that provide a selected subset of entities or tables to a selected environment.

TDM settings and tasks are saved in the [TDM PostgreSQL DB](/articles/TDM/tdm_architecture/02_tdm_database.md). Each TDM activity, created by a user via the TDM App, updates the TDM DB. 

The TDM App uses APIs to connect to the TDM DB in order to retrieve and update TDM settings and tasks.

## TDM App - Login

The TDM App application is pre-integrated with the [Fabric Web Framework](/articles/30_web_framework/02_preintegrated_apps_overview.md). The user logs into the Fabric Web Framework and **Fabric authenticates the user**.  

Fabric works with several authentication providers. Each authenticator is responsible for authenticating a user, and provides a user-ID and the user's roles. The following are authentication providers, supported by Fabric:

- **Fabric** - for console, WS and web access, using its repository. This is Fabric's default authentication method. 
- **LDAP** server - for console, WS and web access. Done via LDAP integration. 
- **ADLDAP** (Active Directory) server - for console, WS and web access. Done via LDAP integration. 
- **SAML** server - for web and WS access. Done via SAML IDP integration. 

[Click for more information about Fabric's User Identification and Access Management](/articles/26_fabric_security/07_user_IAM_overview.md).

To log into the TDM App, click the Web Framework app menu ![web framework app menu](/articles/30_web_framework/images/30_02_icon.PNG), and select the TDM option.

![application list](images/fabric_web_applications_list.png)

## TDM App - Home Page

After logging in, the TDM App opens on the **Manage Your Tasks** home page, which displays the available TDM tasks:

![tdm home page](images/task_management_window.png)

The home page has the following areas:

- **Task Groups panel** (left) – lists the task groups. Click a group to display its tasks in the main area. The panel has two tabs:
  - **All groups** – displays all task groups available to the user.
  - **My created tasks** – displays only tasks created by the logged-in user.
- **Task cards area** (main) – displays the tasks of the selected group as cards. Each card shows the task name, task ID, and task type icon. Click a task card to open the task.
- **Search bar** – search for a task by name across all groups.
- **New task** and **New group** buttons (top right) – available to users with task creation permissions.

## TDM App Navigation

### TDM Navigation Tabs

The following tabs are displayed at the top of the TDM App:

![tdm navigation](images/tdm_gui_navigation_pane.png)

- **Tasks** – opens the home page. Contains two sub-tabs:
  - **Task Management** – displays the **Manage Your Tasks** home page for creating and managing tasks.
  - **Execution Dashboard** – displays the execution status of TDM tasks.
- **Reserved Entities** – displays the list of entities currently reserved in TDM environments.
- **Settings** – contains TDM administrative settings. All users can see the Settings tab and view its windows. Updates are allowed according to the user's [permissions](02_tdm_gui_user_types.md). The General Parameters, Export and Import windows are available to Admin users only.
- **Reports** – displays the TDM reports. Available to Admin and Environment Owner users.
- **Tutorials** – displays TDM tutorial videos.

The Settings tab contains the following sub-tabs:

![tdm navigation](images/tdm_gui_settings_tab.png)

- **Environments** – the [TDM environments](07_tdm_gui_environment_overview.md).
- **Business Entities** – the [Business Entities](04_tdm_gui_business_entity_window.md).
- **Systems** – the [systems](05_tdm_gui_product_window.md).
- **Permission Groups** – the [mapping of Fabric roles to TDM permission groups](02a_permission_group_mapping_window.md).
- **Data Centers** – the [data centers](03_tdm_gui_data_centers_window.md).
- **General Parameters** – the [General Parameters window](13b_general_parameters_window.md), which displays and edits the TDM general parameters. Available to Admin users only.
- **Export** and **Import** – [export and import the TDM setup](13a_tdm_setup_export_import.md). Available to Admin users only.

### Masking-Only Mode

- A *Masking-only* mode has been added to the TDM App in TDM 9.3. When no [Business Entities (BEs)](04_tdm_gui_business_entity_window.md) are implemented, the TDM App now automatically operates in *Masking-only* mode, which supports table-level tasks exclusively. 

- To enable the full functionality with BE-based tasks: 

  - Deploy at least one Logical Unit (LU) to Fabric to activate the Business Entities tab.

  - Define at least one Business Entity (BE) to enable the creation of BE-based tasks.

## TDM App Navigation - Back Button

The TDM App uses a **Back** button to navigate between screens. Click the **Back** button to return to the previous screen.

### TDM Delete

A Delete activity generally changes the status of a selected object to **Inactive** and does not delete the object from the TDM DB. The object remains in the TDM DB and its history can be displayed in the TDM App.

Inactive objects cannot be repaired.

[<img align="right" width="60" height="54" src="/articles/images/Next.png">](02_tdm_gui_user_types.md)
