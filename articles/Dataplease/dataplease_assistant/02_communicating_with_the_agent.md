# Communicating with the AI Agent

### Overview

After the [Dataplease AI Agent](/articles/Dataplease/dataplease_assistant/01_dataplease_assistant_overview.md) starts, the user can write requests in natural language. To send a request, type it in the **Type a request** box and press **Enter**. The agent identifies the request type and handles it.

The agent handles these types of requests:

* **Catalog questions** – Questions about the structure and metadata of the Catalog, for example about schemas, datasets, columns, data types, PII, classifications and relationships.
* **Catalog operations** – Requests to do actions in the Catalog, for example to run discovery, to create a Discovery pipeline rule or to do manual overrides.
* **Data generation** – Requests to generate synthetic data for the selected datasets.

The Catalog Agent, a sub-agent of the Dataplease AI Agent, handles the Catalog questions and the Catalog operations.

The Dataplease Assistant also shows quick-pick options, for example **Summarize the selected datasets** and **Suggest a data generation plan**. For the full list of options, refer to [Choosing the Datasets for Generation](/articles/Dataplease/dataplease_app/04_selecting_the_datasets.md).

During the generation, the panel shows the user request and the response of the agent. The response includes the reasoning steps of the agent and a summary of the data story. Refer to [Generating Synthetic Data](/articles/Dataplease/dataplease_app/05_data_generation.md).

### Catalog Questions

The Catalog Agent answers questions about the structure and metadata of the Catalog. The agent gets the answers from the Catalog graph in Neo4j. The user can ask about:

* Data platforms, schemas and datasets.
* Columns, their data types and properties such as PII and classifications.
* Relationships between datasets.
* The version history of the catalog. Refer to [Tracking Changes Across Versions](/articles/39_fabric_catalog/catalog_app/06_catalog_versioning.md).

Examples of Catalog questions:

* *"Which schemas and datasets are in the CRM_DB data platform?"*
* *"Show the columns of the CUSTOMER dataset and their data types."*
* *"Which columns are classified as PII?"*
* *"Which datasets are related to the CUSTOMER dataset?"*
* *"What changed in the latest Catalog version?"*

### Catalog Operations

The Catalog Agent can also do actions in the Catalog. These actions change the Catalog or its settings, as when the user does them in the Catalog application.

#### Running Discovery

The user can ask the agent to run discovery on an interface by its name.

Before discovery starts, the agent shows the existing Discovery pipeline rules of the data platform. If the data platform has no rules, the agent asks the user whether to create a new rule.

When discovery starts, the agent gives a link to the Discovery Execution Monitor. To see the progress, the user can also ask the agent for the discovery status. Refer to [Monitoring Discovery Progress](/articles/39_fabric_catalog/catalog_app/12_discovery_monitor.md).

#### Managing Discovery Pipeline Rules

The agent can show and change the Discovery pipeline rules. Refer to [Customizing the Discovery Pipeline](/articles/39_fabric_catalog/catalog_app/13_discovery_pipeline_settings.md).

The agent can:

* Show the plugins of the Baseline rule and their overrides, if there are overrides. For each plugin, the agent shows if the plugin is active or inactive.
* Show the existing rules of an interface.
* Create a rule for an interface. These rule types are supported:
  * **Exclude Others** – Include only the specified schema.
  * **Exclude This** – Exclude the specified schema.
  * **No Filter & Override** – Set plugins to active or inactive.
  * **Exclude Others & Override** – Include only the specified schema and set plugins to active or inactive.
* Override the Baseline rule, as in the Catalog application.
* Show the input parameters of a plugin.
* Update the input parameters of a plugin in an override rule.

When a plugin becomes active and the user did not supply the values of its mandatory input parameters, the agent asks the user for these values.

#### Doing Manual Overrides

The agent can do manual overrides from the user request. After the update, the agent creates a new Catalog version. The **Updated By** property shows the user name, as for a manual override in the Catalog application. Refer to [Refining Discovery Results Manually](/articles/39_fabric_catalog/catalog_app/07_manual_overrides.md).

#### Validating Regular Expressions

The agent can validate the regular expressions in the Catalog settings, in the `metadata_profiling` and `data_profiling` MTables. The agent identifies each invalid regular expression and recommends the correct syntax. If the user asks, the agent corrects the errors in the CSV files. Refer to [Configuring Catalog Rules and Settings](/articles/39_fabric_catalog/catalog_app/10_catalog_settings.md).

#### Building Catalog Artifacts

The agent can build Catalog artifacts for the full Catalog or for a selected data platform. Refer to [Building Catalog Artifacts](/articles/39_fabric_catalog/catalog_app/09_build_artifacts.md).

#### Examples of Catalog Operations

* *"Run discovery on the CRM_DB interface."*
* *"Show the rules of the CRM_DB interface."*
* *"List all plugins in the Baseline rule."*
* *"Override the Baseline rule and set LLM Domain to active."*
* *"Validate the regular expressions in the Catalog settings."*

### The Data Story

The data story describes the business scenario that the generated data represents. The agent creates the data story from the user request and the Catalog metadata of the selected datasets. The user request is the base of the data story. The agent uses the Catalog metadata to add the details that are missing from the request.

If the request is a data generation request, the agent starts the generation. The request can describe the necessary data, for example the business scenario, the number of records, the languages or the ID ranges.

The agent creates the data story in the **Building story** stage of the generation. Refer to [Generating Synthetic Data](/articles/Dataplease/dataplease_app/05_data_generation.md).

In one session, the agent uses the same data story again while the dataset selection and the Catalog metadata do not change. Thus, the data of different requests stays consistent.

By default, each generation request adds new rows to the existing rows of the selected datasets. To delete the existing rows before the generation, the user can ask the agent to replace the data. Refer to [Reviewing the Generated Data](/articles/Dataplease/dataplease_app/06_data_preview.md).
