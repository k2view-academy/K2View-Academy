# Retention Period Options

## Get the Retention Period Options

This API can be used to get the period options for the following 2 activities:

- Retaining a period for the extracted LUIs.

- Reserving entities in the target environment.   

### API URL

/retentionPeriodOptions

Note that from TDM 10.2 onwards, this API replaces the **/retentionperiodinfo** API, which has been removed.

### HTTP Method

GET

### API Category

TDM_utils

### API Description

Gets the retention period and reservation period options of the user, as set in the [retention and reservation general parameters](/articles/TDM/tdm_configuration/02_tdmdb_general_parameters.md#retention-and-reservation-parameters). From TDM 10.2 onwards, these general parameters replace the **tdm_gui_params** parameter:

- **RETENTION_PERIOD_TYPES** and **RESERVATION_PERIOD_TYPES** — the units that can be selected for a retention or reservation period.
- **RETENTION_DEFAULT_PERIOD_UNIT/VALUE**, **VERSIONING_RETENTION_PERIOD_UNIT/VALUE** (and their **_FOR_TESTERS** versions) and **RESERVATION_DEFAULT_PERIOD_UNIT/VALUE** — the default periods.
- **VERSIONING_ALLOW_DO_NOT_DELETE** and **VERSIONING_ALLOW_DO_NOT_DELETE_FOR_TESTERS** — whether the **Do Not Delete** option is allowed for a data version.
- **MAX_RETENTION_DAYS_FOR_TESTER** and **MAX_RESERVATION_DAYS_FOR_TESTER** — the maximum number of days of a tester's retention or reservation period.

The returned options are already filtered according to the user's permissions on the environment and, for the retention period, according to the versionInd input parameter. For example, units that are longer than the maximum period are not returned for a tester.

### API Input

<table width="900pxl">
<tbody>
<tr>
<td width="200pxl"><strong>Param Name</strong></td>
<td width="150pxl"><strong>Mandatory</strong></td>
<td width="550pxl"><strong>Description</strong></td>
</tr>
<tr>
<td valign="top"><strong>versionInd</strong></td>
<td valign="top">No</td>
<td valign="top">Set to <strong>true</strong> to get the retention period options of a data versioning task, and to <strong>false</strong> to get the options of a task without data versioning.</td>
</tr>
<tr>
<td valign="top"><strong>envId</strong></td>
<td valign="top">No</td>
<td valign="top">The ID of the task's environment. The options are returned according to the user's permissions on this environment.</td>
</tr>
</tbody>
</table>

### API Output

<table width="900pxl">
<tbody>
<tr>
<td width="300pxl"><strong>Attribute</strong></td>
<td width="600pxl"><strong>Description</strong></td>
</tr>
<tr>
<td valign="top"><strong>isAdminOrOwner</strong></td>
<td valign="top">Indicates whether the user is an admin user or an owner of the environment.</td>
</tr>
<tr>
<td valign="top"><strong>retentionPeriodTypes</strong></td>
<td valign="top">The retention period options. Each option has a <strong>name</strong>, <strong>units</strong> (the number of days in one unit), <strong>label</strong> and <strong>value</strong>. The <strong>Do Not Delete</strong> option has the units -1, and the <strong>Do Not Retain</strong> option has the units 0.</td>
</tr>
<tr>
<td valign="top"><strong>retentionDefaultPeriod</strong></td>
<td valign="top">The default retention period: <strong>units</strong> and <strong>value</strong>.</td>
</tr>
<tr>
<td valign="top"><strong>maxRetentionPeriod</strong></td>
<td valign="top">The maximum retention period of the user, in days. Null if the period is not limited, for example, for an admin user.</td>
</tr>
<tr>
<td valign="top"><strong>reservationPeriodTypes</strong></td>
<td valign="top">The reservation period options, in the same structure as the retentionPeriodTypes.</td>
</tr>
<tr>
<td valign="top"><strong>reservationDefaultPeriod</strong></td>
<td valign="top">The default reservation period: <strong>units</strong> and <strong>value</strong>.</td>
</tr>
<tr>
<td valign="top"><strong>maxReservationPeriod</strong></td>
<td valign="top">The maximum reservation period of the user, in days. Null if the period is not limited.</td>
</tr>
</tbody>
</table>

### API Output Example

```json
{
  "result": {
    "isAdminOrOwner": true,
    "retentionPeriodTypes": [
      { "name": "Do Not Delete", "units": -1, "label": "Do not delete", "value": "Do Not Delete" },
      { "name": "Do Not Retain", "units": 0, "label": "Do not retain", "value": "Do Not Retain" },
      { "name": "Minutes", "units": 0.00069444444, "label": "Minutes", "value": 0.00069444444 },
      { "name": "Hours", "units": 0.04166666666, "label": "Hours", "value": 0.04166666666 },
      { "name": "Days", "units": 1, "label": "Days", "value": 1 },
      { "name": "Weeks", "units": 7, "label": "Weeks", "value": 7 },
      { "name": "Years", "units": 365, "label": "Years", "value": 365 }
    ],
    "retentionDefaultPeriod": {
      "units": "Do Not Delete",
      "value": -1
    },
    "maxRetentionPeriod": null,
    "reservationPeriodTypes": [
      { "name": "Minutes", "units": 0.00069444444, "label": "Minutes", "value": 0.00069444444 },
      { "name": "Hours", "units": 0.04166666666, "label": "Hours", "value": 0.04166666666 },
      { "name": "Days", "units": 1, "label": "Days", "value": 1 },
      { "name": "Weeks", "units": 7, "label": "Weeks", "value": 7 },
      { "name": "Years", "units": 365, "label": "Years", "value": 365 }
    ],
    "reservationDefaultPeriod": {
      "units": "Days",
      "value": 5
    },
    "maxReservationPeriod": null
  },
  "errorCode": "SUCCESS",
  "message": null
}
```
