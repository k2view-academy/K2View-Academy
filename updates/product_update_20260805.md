### The Fabric 8.5.0 Official Release

Fabric 8.5.0 is now available. The release highlights are:

* **Studio AI** — an embedded, extensible AI assistant that builds, deploys, tests, and troubleshoots Fabric artifacts. It uses specialized skills, the K2view AskMe knowledge base, and configurable LLM providers. Enable it with the *Studio AI Core Artifacts* extension.
* **Catalog** enhancements:
  * **Large Catalog Navigation** — large schemas show in a filterable dataset list, for better navigation and browser performance.
  * **OpenAPI Support** — discover and catalog OpenAPI 3.0 and 3.1 interfaces with the new **OpenApiToMetadata** actor.
  * **Logical Relations** — the new **Reference by Name Comparison** and **Reference by LLM** plugins identify possible relationships between datasets, including datasets without primary keys.
* **Affinity Management** — define and maintain node affinities for the full cluster from one location, with the Admin UI or the `set_global affinity_rules` command.
* **API Key Authentication** — three key types: high-entropy **Access** keys, **Legacy** keys, and **Signing JWT** keys for client-signed, short-lived JWTs.
* **Authenticate API Mechanism** — `/authenticate` now identifies end-user sessions separately from server-to-server API calls, for better audit attribution of users and API keys.

Refer to the [Release Notes](https://support.k2view.com/Academy/Release_Notes/V8.5/Fabric_Release_Notes_V8.5.0.pdf.html) for the full list of features and fixes.

<img src="images/img.png" alt="image" style="zoom: 70%;" />
