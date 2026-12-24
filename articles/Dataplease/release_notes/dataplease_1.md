# Dataplease 1.x Release Notes

Release notes of the **Dataplease** extension, versions 1.x. The newest version is listed first. 

For compatibility with Fabric and with the other extensions, see [Dataplease Versions](/articles/Product_Versions/Dataplease_versions.md).

<ul>
<li><a href="#v1.0.0">1.0.0</a> released on Dec 2026</li>
</ul>




## Setup

Install the **Dataplease** extension, then complete the steps below.

### 1. Install the LLM connectors

Install at least one LLM connector extension, such as **Anthropic** or **OpenAI**.

### 2. Configure the LLM interfaces

Create at least one LLM interface. Dataplease picks an LLM interface by its `Tag` property:

<table>
    <thead>
        <tr>
            <th align="left" width="300px">Tag</th>
            <th align="left" width="600px">Used for</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td align="left"><code>dataplease-assistant</code></td>
            <td align="left">The Dataplease AI Agent chat and data story building</td>
        </tr>
        <tr>
            <td align="left"><code>dataplease-sdg</code></td>
            <td align="left">Synthetic data generation</td>
        </tr>
        <tr>
            <td align="left"><code>default</code></td>
            <td align="left">Fallback for any purpose that has no dedicated interface (having an interface with this tag is mandatory)</td>
        </tr>
    </tbody>
</table>


Generation produces long streamed responses, so configure the `dataplease-sdg` interface with:

- `MaxTokens`: large enough for the largest expected run. Too low a value stops the generation mid-run.
- `Timeout`: at least 180000 ms (3 minutes). A higher timeout is recommended when generating data for a big schema.

### 3. Reload and deploy

- Reload the browser.
- Deploy the `aifusion`, `Dataplease` and `k2_ws` LUs.

The app is then available at `/app/dataplease/`.

### 4. Enrich the Catalog (optional)

To improve the quality of the generated data, activate additional discovery plugins. In the Catalog application, go to **Settings** > **Discovery Pipeline** and override the Baseline rule to activate the following plugins:

- LLM Description
- Data Quality Metrics
- Option Set Analyzer
- LLM Domain

The LLM-based plugins use the interface with the `default` tag and add token cost to each discovery run.

If this step is skipped, the default Discovery Pipeline settings apply.



<a id="v1.0.0"></a>

## Version 1.0.0

**Released:** Dec 2026 · **Minimum Fabric version:** 8.5.5

Initial release of **Dataplease**, a K2view application that generates realistic synthetic test data, with no implementation effort. The release highlights are:

- **Guided flow** — guides the user through all the steps: scanning the schema, selecting the datasets, describing the data, previewing the results and provisioning them into the target DB.
- **Dataplease AI Agent** — turns a natural language request into a data story and generates consistent data across related datasets. The agent can also perform Catalog operations, such as running discovery, updating the Catalog and building artifacts.
- **Chat history** — enables the user to return to a previous chat and use its generated data again.
- **Data privacy** — generates data from metadata only, without sending source table rows to the LLM.

**Supported interfaces** — relational databases, such as Oracle, PostgreSQL, IBM Db2 and Microsoft SQL Server, and Google BigQuery.

For more information, see the [Dataplease articles](/articles/Dataplease/README.md).
