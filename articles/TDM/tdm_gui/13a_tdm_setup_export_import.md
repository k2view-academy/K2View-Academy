# TDM Setup Export and Import

## Overview

A TDM implementation consists of two parts (see [TDM Implementation Flow](/articles/TDM/tdm_implementation/02_tdm_implementation_flow.md)):

1. **Fabric implementation.** The LUs, flows and other Fabric objects. The Fabric implementation is done in Fabric Studio, is stored in Git, and must be deployed to Fabric before it can be used.
2. **TDM setup.** The TDM definitions, such as business entities, systems, environments and tasks. The TDM setup is done in the TDM App and is stored in the TDM DB (PostgreSQL).

TDM Export and Import handle the **TDM setup** only: the data stored in the TDM DB. The Fabric implementation is not exported or imported, and it must be deployed to Fabric in the target installation before the TDM setup is imported.

Starting with TDM 10.2, admin users can move the TDM setup from one TDM installation to another instead of re-creating it by hand in each TDM DB. The TDM setup is exported from the source TDM DB into a YAML file, and the file is then imported into any other TDM installation.

Two new windows are added to the TDM App under **Settings**:

- **Settings > Export**: select TDM objects and export them to a file.
- **Settings > Import**: upload an export file, review how each object compares with the target TDM DB, and import the selected objects.

Typical uses:

- **Set up once.** Define the TDM setup in one installation and reuse it in others.
- **Keep installations consistent.** Use one export as the baseline for every installation.
- **Import safely.** All validations run before anything is written, and the import is all-or-nothing.

> **Note:** The Export and Import windows are available to TDM admin users only. They are not displayed in the Settings menu for other users, and the export and import APIs reject calls of non-admin users.

## What Can Be Exported and Imported

The Export and Import windows show the TDM objects in a tree with six groups. You can select a whole object or only some of its parts (sub-objects).

<table>
  <thead>
    <tr><th>Group</th><th>Selectable parts</th></tr>
  </thead>
  <tbody>
    <tr><td><strong>Business Entities</strong></td><td>General data · Logical units (shown in the LU hierarchy; select specific LUs)</td></tr>
    <tr><td><strong>Systems</strong></td><td>General data · Related BEs &amp; LUs (select specific BE · LU pairs)</td></tr>
    <tr><td><strong>Environments</strong></td><td>General data · Permission sets · Environment owners · Environment Systems · Environment variables</td></tr>
    <tr><td><strong>Tasks</strong></td><td>Displayed in two lists: <strong>Task Groups</strong> (each with its tasks) and <strong>Tasks</strong> (tasks that do not belong to any task group). Tasks are exported with all their attributes and execution users.</td></tr>
    <tr><td><strong>Permission group mapping</strong></td><td>The mapping of Fabric roles to the Admin, Owner and Tester permission groups (a single object)</td></tr>
    <tr><td><strong>TDM general parameters</strong></td><td>All the TDM general parameter settings (a single object)</td></tr>
  </tbody>
</table>

Notes:

- **General data is always required.** Selecting any part of an object automatically selects its General data, which is marked **Required** and cannot be cleared while other parts of the object are selected.
- **A task that belongs to more than one task group** is displayed under each of its groups. Selecting it in one place selects it everywhere.
- **BE LUs and system links are linked.** The *Customer › CRM* LU of a BE and the *Customer · CRM* link of a system are stored as the same record, so selecting one also includes the other. The tree shows this with an **Included with <object>** note.
- **Only active objects are exported.** Inactive objects, such as deleted tasks, are not displayed in the Export window.
- **The built-in Synthetic and AI environments are not exported.** These environments are created in each TDM installation.
- **Some tasks are never exported.** Tasks that depend on data stored in the source installation's Fabric cannot be exported: tasks that load a selected entity version, use a stored subset, load a reference version, or have a table loaded from a stored version.
- **Objects are matched by name, not by ID.** Source IDs are not exported. Each record carries the names of its parent objects (for example, the BE name, environment name or task title), so the import matches existing records by name.

## Exporting the TDM Setup

1. Go to **Settings > Export**. The window loads all the objects of the current TDM DB into the object tree.
2. In the **Name** field, keep the default export name or enter a new one (up to 200 characters). The default name is `tdm_export_<TDM version>`. In the file name, characters other than letters, digits, `_`, `.` and `-` are replaced with `_`.
3. Optionally, enter a **Comment**. The comment is saved in the export file and displayed when the file is uploaded in the Import window.
4. Select the objects to export:
   - Check **Select all** to export the full TDM setup, or check specific groups, objects and sub-objects.
   - Use **Expand all** / **Collapse all** and the **Search objects** box to find objects. Group rows show how many of their objects are selected, for example *1 of 2*.
   - Review the related objects (see [Related Objects](#related-objects)) and add the ones that are needed.
   - The footer shows the size of the selection, for example *6 objects selected (21 items)*.
5. Click **Export & Download**. TDM exports the selected objects and the export file (`.yaml`) is downloaded to your browser's downloads folder.

**Export results:**

- **Success.** An *Export completed* banner shows how many objects were exported and the name of the downloaded file. Each exported object is marked **Exported** in the tree. Changing the selection clears these marks.
- **Failure.** An *Export failed* banner is displayed and no export is created. When the failure relates to a specific object, the object is marked **Failed** and the error is shown next to it.

## Importing the TDM Setup

1. Go to **Settings > Import**.
2. Next to **Import file**, click **Browse…** and select an export file (`*.yaml`). The file is uploaded and compared with the TDM DB of the current installation.

   The file is rejected, and an error is shown in the file area, when it is empty, when it is not a TDM setup export file, or when its TDM version does not match the current installation.
   <!-- TODO: confirm the supported TDM versions of an imported file. The release notes say an export can be imported into the same or a later TDM version. -->
3. Review the file summary displayed under the file name. It lists the objects in the file (for example, *2 BEs, 3 systems, permission group mapping*), the creation date, the user who created the export, the TDM version and the export comment.
4. Review the comparison status of each object and sub-object:

   <table>
     <thead>
       <tr><th>Status</th><th>Meaning</th></tr>
     </thead>
     <tbody>
       <tr><td><strong>New</strong></td><td>The object does not exist in the TDM DB. It will be added.</td></tr>
       <tr><td><strong>Differs</strong></td><td>The object exists in the TDM DB with different data. It will be overridden by the data in the file.</td></tr>
       <tr><td><strong>Identical</strong></td><td>The object exists in the TDM DB with the same data. No change.</td></tr>
     </tbody>
   </table>

   The status legend above the tree also shows how many objects have each status.
5. Select the objects to import. Nothing is selected after a file is uploaded. You can:
   - Check objects, sub-objects or groups in the tree, or check **Select all**.
   - Check **New** or **Differs** in the status legend to select all the objects with that status at once.
   - Review the related objects (see [Related Objects](#related-objects)). In the Import window, related objects are checked only inside the uploaded file.
6. Check the impact summary in the footer, for example *2 to add · 1 to override · 3 identical*. Objects that already exist in the TDM DB are overridden with the data in the file.
7. Click **Import**. TDM validates the selected objects and then writes them to the TDM DB.

> **Important:** Import adds new records and updates existing ones. It never deletes records from the TDM DB, even when they are missing from the file.

### Import Results

The result is displayed in a banner at the top of the window and inline next to each object in the tree.

**Success**

- The banner shows *Imported successfully* and how many objects were imported.
- The file is reloaded automatically and the object statuses are refreshed, so the imported objects are now displayed as **Identical**. You can select more objects from the same file and import them.
- Warnings do not block the import. If any were found, the banner title shows the number of warnings (for example, *Imported successfully with 2 warnings*), and each warning is shown next to its object with a **Warning** tag. Examples of warnings: a Broadway flow or a user that does not exist in Fabric.

**Failure**

- If any validation fails, or any record fails to be written, the whole import is rolled back and **nothing** is written to the TDM DB.
- The banner shows *Import failed with errors* and how many of the selected objects failed, for example *1 of 5 objects failed*.
- Each failing object or sub-object is marked **Failed** and its error is shown next to it. Parent rows show a roll-up, for example *2 sub-objects failed. See below*, so you can find the errors in a collapsed tree.
- Selected objects that did not fail are marked **Not imported**.
- The file and your selection are kept. Fix the errors (or change the selection) and click **Import** again.
- Errors and warnings that apply to the whole export, rather than to a specific object, are listed in the banner.

**Downloading the errors and warnings**

When errors or warnings are found, click **Download errors**, **Download warnings** or **Download errors and warnings** in the banner. A CSV file named `tdm_import_issues_<yyyyMMdd_HHmmss>.csv` is downloaded. It contains:

- A header with the import date, the user who ran the import, the imported file name, the TDM version, the result, the number of objects selected and the number of errors and warnings.
- One line per issue, errors first and then warnings, with the severity, the object path in the tree (for example, *Business Entities → Customer → Logical units*) and the message.

### Import Validations

Before any data is written, the import validates that the imported data is aligned with the current data in the TDM DB and with the TDM implementation deployed to Fabric. If any validation fails, nothing is imported and the errors are shown in the window.

## Related Objects

TDM objects can be related to each other. When you change the selection, the window checks which objects the selection depends on and are not selected:

- A pill above the tree shows how many related objects are not selected, for example *4 related objects are not selected*. Click **Add all related** to select all of them.
- Each related object is highlighted in the tree with the reason, for example *Related to Customer*. Click **Add** to select it, or **Ignore** to hide the suggestion. An ignored object stays ignored until you select it.
- When a group or an object is collapsed, it shows how many related items it holds, for example *2 related items inside*.

Examples:

- When a system is selected, the environments that include the system are suggested. Only the selected system is suggested under the environment's systems, not the whole environment.
- When only some of the BE · LU links of a BE or system are selected, only the tasks of these links are suggested.

In the **Export** window, related objects are checked in the TDM DB. In the **Import** window, they are checked only in the uploaded file, so an object that is not in the file cannot be added.

## Logging

Export and import activities are logged in the TDM DB with the TDM version and the list of included objects. Each export is stored as an instance of the [TDM_SetupExport LU](/articles/TDM/tdm_implementation/04_fabric_tdm_library.md#tdm_setupexport-lu), together with its metadata: the export name, file name, creation date, exported objects, user and comment. An uploaded import file is also stored as an instance of this LU, and the instance is kept when the import fails.

## Limitations

- Only admin users can export and import the TDM setup.
- Only `.yaml` export files can be imported.
- Import does not delete records that exist in the TDM DB but are missing from the file.
- A file whose TDM version does not match the current installation is rejected when it is uploaded.
- Tasks that depend on data stored in Fabric (a selected entity version, a stored subset, a reference version, or a table loaded from a stored version) are not exported.


[![Previous](/articles/images/Previous.png)](13_reserved_entities_window.md)[<img align="right" width="60" height="54" src="/articles/images/Next.png">](13b_general_parameters_window.md)
