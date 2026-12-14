# Getting Started with the Catalog Application

### Overview

The Catalog application is accessible from the [K2view Web Framework](/articles/30_web_framework/01_web_framework_overview.md) by selecting the **Catalog** from the menu. Upon opening, the application displays the data retrieved from the Neo4j Graph DB and it allows navigating from one level to another through a data model’s graph, expanding and/or collapsing various nodes, searching for nodes, viewing their properties, and more.

<web>

The Catalog can also be accessed from the [DB Interface Explorer](/articles/04_fabric_studio/25_web_data_explorer.md) tab in the Web Studio. For more information, see [Open in Catalog](/articles/39_fabric_catalog/04a_catalog_integration_with_fabric.md#open-in-catalog).

</web>

The Catalog has a top bar for navigation, which includes the following areas:

* The **Navigator** presents the Catalog tree, where you can navigate between nodes and perform various activities. The Navigator is described in this article, in the following subsections:

  * [Navigator's main area](05_catalog_app.md#navigators-main-area), which displays the Catalog tree.

  * [Menu bar](05_catalog_app.md#menu-bar), from where various activities can be performed. 

  * [Properties tab](05_catalog_app.md#properties-tab), which displays the properties of the selected node or relation.

* The **Discovery** allows monitoring the Discovery progress, re-running the job for a selected data platform, or stopping the currently running job. For more information, see [Monitoring Discovery Progress](12_discovery_monitor.md). 

* The **Settings** displays the pre-defined Catalog configuration, which you can edit. For more information, see [Configuring Catalog Rules and Settings](10_catalog_settings.md). 

For the URL of each Catalog screen, see [Deep Linking](05_catalog_app.md#deep-linking).

### Navigator's Main Area

**General**

The Catalog Navigator's main area enables navigation between different hierarchy levels, by expanding and collapsing various nodes.

The initial view displays the data platform nodes (the data source interfaces defined in the Fabric project), for which the Discovery process is performed. In case the Discovery process hasn't been executed on any project interface, the main area would be empty. 

The Catalog's Legend, which presents the 3 node types with their respective icons, allows hiding or unhiding all the elements of the same type.

<img src="../images/catalog_app.png" style="zoom:75%;" />

**Catalog's Version**

The Navigator displays the latest Catalog version by default. The version number is displayed in the upper-left corner of the main area. By clicking it, you can either: 

* **View** another version, by clicking its number in the drop-down list.
* **Compare** between 2 versions, by clicking the compare <img src="../images/compare.png" style="zoom:75%;" /> icon.  

For more information, see [Tracking Changes Across Catalog Versions](06_catalog_versioning.md).

**Data Platform and Schema's Context Menu**

A single click on any data platform or schema node opens the context menu: 

<img src="../images/dataplatform_collapsed_expanded.png" style="zoom: 67%;" />

The context menu allows performing the following actions:

* **Expand** <img src="../images/expand.png" style="zoom:80%;" />or **Collapse** <img src="../images/collapse.png" style="zoom:80%;" /> the next level elements. 
  * For example, clicking the <img src="../images/expand.png" style="zoom:80%;" /> icon of the data platform expands all of its schemas. 
  * A double-click on a selected node can either expand or collapse it.

* **Run Discovery** <img src="../images/run_discovery.png" style="zoom:80%;" /> on the selected data platform.

* **Hide** <img src="../images/hide.png" style="zoom:80%;" /> an element from the window. A hidden element can be unhidden either from the Actions menu (as explained further in this article) or by reloading the Catalog.

* **Focus** <img src="../images/focus.png" style="zoom:80%;" /> on the next level elements.
  * The Focus action differs from the Expand action in a way that it dives into the next hierarchy level, eliminating other nodes from the screen.
  * For example, when <img src="../images/focus.png" style="zoom:80%;" /> is clicked on a schema node, the Catalog will only display the dataset nodes of the selected schema. 

  * In the Focus view, breadcrumbs are displayed in the upper-left corner of the main area, indicating your path within the Catalog tree. The breadcrumbs are clickable, and they allow to navigate up the tree.

<img src="../images/breadcrumbs.png" style="zoom: 67%;" />

**Dataset Context Menu**

Clicking on any dataset node opens its context menu, which includes the following actions:

* **Expand** <img src="../images/expand.png" style="zoom:80%;" /> dataset fields:

  * Click the <img src="../images/expand.png" style="zoom:80%;" /> icon of the selected dataset node to expand its fields. The dataset node then changes its shape from a circle to a rectangle and displays field properties such as PK, FK and PII, where applicable.

    ​	<img src="../images/dataset_collapsed_expanded.png" style="zoom: 67%;" />

  * To simultaneously expand all datasets on the screen, click the <img src="../images/expand-fields.png" style="zoom:75%;" /> icon on the Catalog's Legend:

    ​	<img src="../images/legend.png" style="zoom: 67%;" />

  * To collapse an expanded dataset, click the three dots in the corner of the node. To do so for all dataset nodes together, click the <img src="../images/eye.png" alt="." style="zoom:80%;" /> icon in the Catalog's Legend.

* **Hide** <img src="../images/hide.png" style="zoom:80%;" /> an element from the window.

### Menu Bar

The menu bar is a toolbar located at the top of the window, featuring the following options:

* **Actions** menu:
  * **Build artifacts**: Initiate the building of Catalog artifacts. Starting from Fabric V8.4, you can build artifacts for the entire Catalog or a selected data platform. You can track the progress and see when the action is completed. For more information, see [Building Catalog Artifacts for Masking and Synthetic Data](09_build_artifacts.md).
  * **Edit catalog**: Switch the Catalog to Edit mode to perform manual overrides. For more information, see [Refining Discovery Results Manually](07_manual_overrides.md).
  * **Revert**: Revert the entire Catalog or a selected data platform to an earlier version. Available starting from Fabric V8.4. For more information, see [Reverting to a Previous Catalog Version](16_revert_catalog_version.md). 
  * **Delete**: Delete the entire Catalog or a selected data platform from the Neo4j Graph DB. Available starting from Fabric V8.4. For more information, see [Removing Obsolete Catalog Data](17_delete_catalog.md).
  * **Hidden nodes**: View the list of nodes, hidden from the Catalog's graph. Clicking a node in this list unhides it and returns to the Catalog graph.
* **Search** <img src="../images/search.png" style="zoom:90%;" /> the Catalog. For more information, see [Searching Data Assets in the Catalog](08_search_catalog.md). 
* **Filter** <img src="../images/filter.png" style="zoom:90%;" /> the Catalog graph by property. When a filter is set, the icon changes its color to orange. For more information, see [Filtering the Catalog by Properties](08a_filter_catalog.md). 
* **Bulk**  <img src="../images/bulk_icon.png" > indicates whether there are entities in bulk. When the bulk is not empty, the icon changes its color to orange. Available starting from Fabric V8.3. For more information, see [Grouping Entities for Bulk Updates](14_1_bulk_creation.md). 
* **Hide** <img src="../images/hide.png" style="zoom:80%;" />the node from the Catalog graph. Multiple element selection is supported.  
* **Show only connected** <img src="../images/connected_only.png" style="zoom:80%;" />, used for focusing only on a selected node with its predecessors and successors. When clicked, all other nodes are hidden, and the icon changes its color to orange, indicating it is now in use. Clicking the icon again unhides the other nodes and returns to the original view.
* **Run Discovery** <img src="../images/run_discovery.png" style="zoom:75%;" />, used for running the Discovery Job on the selected data platform.
* **Schema Insights** <img src="../images/insights.png" style="zoom:75%;" />, used for analyzing the Catalog's statistics in either a view version mode or a version comparison mode. The insights are currently available only on a schema level.
* **Data Viewer** <img src="../images/data_viewer.png" style="zoom:75%;" />, used for connecting to the selected Fabric interface and querying the data directly from the data source.
* **Layout selection** <img src="../images/layout.png" style="zoom:80%;" />, used for selecting a Catalog layout. A centered layout is the default, and vertical or horizontal layouts are supported.
* **Zoom in / out**, used for adjusting the zoom of the view.

### Properties Tab

The Properties tab displays the icon indicating the entity type (field, dataset, schema or data platform) and the entity name. 

For the Catalog fields, the **Defined By** property (e.g. STRING) is displayed next to the field name. This is available starting from Fabric V8.3.1.

<img src="../images/properties.png" style="zoom: 67%;" />

Each entity has different properties - some are created by the Crawler, and some by the plugins. 

Clicking the property name or the <img src="../images/info.png" style="zoom: 95%;" /> icon next to the element's name, opens the More Info pop-up window that provides more details about the property, e.g., the property's Origin, which could be either the Crawler, one of the plugins or manual.

When the selected element is a relation (a link) between 2 objects in the Catalog tree, its properties are displayed in the Properties tab. 

Note that in case there are more than one *refers to* relation between 2 datasets, the Catalog tree displays only one link. However, the Properties tab displays details of all relations. 

### Deep Linking

Each Catalog screen has a URL. Use the URL to share a direct link to a screen or to a node in the Catalog tree.

#### Navigator

When navigating the Catalog tree and clicking a node, the node's path is added to the application URL using the following format:

~~~
/app/catalog/<version>/<data platform>/<schema>/<dataset>/<field>
~~~

For [complex structures](/articles/39_fabric_catalog/plugins/01_complex_field.md) that include a `class` object under the `dataset`, the `class` is also part of the URL:

~~~
/app/catalog/<version>/<data platform>/<schema>/<dataset>/<class>/<field>
~~~

The `<version>` should be either the word **latest**, or alternatively the letter **V** followed by the version number, for example:

~~~
/app/catalog/latest/CRM_DB/public/customer/customer_id
~~~

~~~
/app/catalog/V2/CRM_DB/public/customer/customer_id
~~~

#### Discovery and Catalog Settings

The URL of a Catalog tree node changes based on the selected node. The URLs of the other Catalog screens are fixed and listed below:

<table style="width: 900px;">
<tbody>
<tr>
<td style="width: 400px;"><strong>Screen</strong></td>
<td style="width: 500px;"><strong>URL</strong></td>
</tr>
<tr>
<td>Discovery</td>
<td>/app/catalog/discovery</td>
</tr>
<tr>
<td>Catalog Settings / Classifier Regex</td>
<td>/app/catalog/classifier-regex</td>
</tr>
<tr>
<td>Catalog Settings / PII &amp; Masking</td>
<td>/app/catalog/pii-masking</td>
</tr>
<tr>
<td>Catalog Settings / Sequences</td>
<td>/app/catalog/sequences</td>
</tr>
<tr>
<td>Catalog Settings / Discovery Pipeline</td>
<td>/app/catalog/discovery-pipeline</td>
</tr>
</tbody>
</table>


[<img align="right" width="60" height="54" src="/articles/images/Next.png">](06_catalog_versioning.md) 

