# General Parameters Window

The **General Parameters** window has been added to the TDM App in TDM 10.2. It displays the [TDM general parameters](/articles/TDM/tdm_configuration/02_tdmdb_general_parameters.md), which are stored in the **tdm_general_parameters** TDM DB table, and enables editing them. Settings that previously required a change in the TDM DB or in the Fabric project can now be reviewed and updated in this window.

To open the window, click **Settings** > **General Parameters**.

## Who Can Use the Window?

- The General Parameters window is available to admin users only.
- Some parameters are read-only, and they are displayed as **View only**. For example, the TDM version.

## Window Tabs

The window displays the parameters in the following tabs:

<table width="900pxl">
<tr>
<td width="250pxl"><strong>Tab</strong></td>
<td width="650pxl"><strong>Description</strong></td>
</tr>
<tr>
<td><strong>General</strong></td>
<td>Product-wide settings, separators and display limits. For example, the TDM version, the cleanup retention period, the LUI separator and the TDM permission groups.</td>
</tr>
<tr>
<td><strong>Retention &amp; Reservation</strong></td>
<td>The retention and reservation period units that users can select, the default periods, the limits for testers, and the retention period of the task execution details in the TDM LU.</td>
</tr>
<tr>
<td><strong>Task Attributes</strong></td>
<td>Task creation options, task execution behavior and execution results.</td>
</tr>
<tr>
<td><strong>Data Generation &amp; Masking</strong></td>
<td>AI-based and rule-based synthetic data generation parameters, and masking parameters.</td>
</tr>
</table>

Each parameter is displayed by its display name. Hover over the parameter's name to see its parameter name, and click the information icon to see its description.

## Editing the General Parameters

- Use the **Search all tabs** box to find a parameter in all tabs by its name, display name or value.
- The window validates each value before it is saved. For example, a numeric parameter must be a number, and some numeric parameters must be greater than 0. An invalid value is marked in red, and the changes cannot be saved until it is fixed.
- Edited parameters and tabs are marked as **Edited**, and the number of unsaved changes is displayed.
- Click the reset icon of a parameter to return it to its saved value, or click **Reset all** to return all the parameters of the tab to their saved values.
- Click **Save Changes** to save the changes. The window warns you if you try to leave it with unsaved changes.

Notes:

- TDM caches the values of the system parameters on each Fabric node for up to 60 seconds. An updated value is therefore applied within 60 seconds, without a Fabric restart.
- The system parameters, which replaced Fabric Globals in TDM 10.2, cannot be set as [environment](12_environment_globals_tab.md) or [task](23_task_globals_tab.md) variables.

Click for more information about [each general parameter](/articles/TDM/tdm_configuration/02_tdmdb_general_parameters.md).

[![Previous](/articles/images/Previous.png)](13a_tdm_setup_export_import.md)[<img align="right" width="60" height="54" src="/articles/images/Next.png">](14_task_overview.md)
