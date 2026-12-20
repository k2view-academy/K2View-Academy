# AI Versions Table

This article lists the versions of the K2view AI extensions that are installed from K2exchange. Studio AI itself, the AI assistant in the Web Studio, is part of Fabric and is released with the Fabric versions (see [Fabric Versions](/articles/Product_Versions/Fabric_versions.md)); only its skills and reference content are delivered as extensions.

The extensions are listed in three groups:

- **AI Fusion** (GenAI Data Fusion) - the runtime for building and running AI agents on Fabric, and the **AI Fusion Studio** extension that adds the Studio experience for managing AI Fusion agents.
- **Studio AI extensions** - skills and reference content that Studio AI uses to help implementors build Fabric projects. They are not part of AI Fusion.
- **AI Connectors** - the LLM and MCP connectors, shared by AI Fusion and other Fabric AI features.

For the TDM AI agent, see [TDM Versions](/articles/Product_Versions/TDM_versions.md).

Latest Release and Released Date are the versions published on K2exchange. Click a version to open its release notes. Please consult with us regarding the latest available and compatible Fabric version.



## AI Fusion Versions

<table>
    <thead>
        <tr>
            <th align="left" width="180px">AI Fusion Version</th>
            <th width="180px">Latest Release</th>
            <th width="180px">Released Date</th>
            <th width="180px">Minimum Fabric Version</th>
            <th width="180px">Status</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td align="left">AI Fusion 3</td>
            <td><a href="/articles/AI_fusion/release_notes/aifusion_3.md#v3.1.0">3.1.0</a></td>
            <td>Dec 20, 2026</td>
            <td>8.5.5</td>
            <td>Current</td>
        </tr>
        <tr>
            <td align="left">AI Fusion 2</td>
            <td><a href="/articles/AI_fusion/release_notes/aifusion_2.md#v2.0.0">2.0.0</a></td>
            <td>Feb 2026</td>
            <td>8.4.0</td>
            <td>Legacy</td>
        </tr>
        <tr>
            <td align="left">AI Fusion 1</td>
            <td><a href="/articles/AI_fusion/release_notes/aifusion_1.md#v1.0.18">1.0.18</a></td>
            <td>Dec 7, 2026</td>
            <td>8.3.0</td>
            <td>Legacy</td>
        </tr>
    </tbody>
</table>





### AI Fusion Related Modules and Extensions

Extensions that are used together with AI Fusion. From AI Fusion 3.0.8 they are installed separately.

<table>
    <thead>
        <tr>
            <th align="left" width="120px">Module</th>
            <th width="120px">Extension</th>
            <th width="120px">Latest Release</th>
            <th width="120px">Released Date</th>
            <th width="120px">Minimum Fabric Version</th>
            <th width="120px">Compatible AI Fusion</th>
            <th width="180px">Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td align="left">AI Fusion Studio</td>
            <td>aifusion-studio</td>
            <td><a href="/articles/AI_fusion/release_notes/aifusion_studio.md#v3.1.0">3.1.0</a></td>
            <td>Dec 20, 2026</td>
            <td>8.5.5</td>
            <td>3.1.0</td>
            <td>Studio extension that provides the UI for managing AI Fusion agents: AI Explorer, Agent Editor, Preview and Trace, Eval Editor, Client Designer, Widget Preview, AI-assisted agent building.</td>
        </tr>
        <tr>
            <td align="left">Pipeline</td>
            <td>pipeline</td>
            <td>3.0.7</td>
            <td>Aug 25, 2026</td>
            <td></td>
            <td>3.x</td>
            <td>Pipeline framework used to run evaluations analysis. Required for evaluations.</td>
        </tr>
    </tbody>
</table>





## Studio AI Extensions

Studio AI is built into the Fabric Web Studio; from Fabric 8.5.2 its default agents (**@k2-assistant** and **@k2-worker**) are part of the Studio. The extensions below add the Fabric skills and the reference content that the skills use. They are not related to AI Fusion. See [Getting Started with Studio AI](/articles/04_fabric_studio/studio_ai/01_getting_started_with_studio_ai.md) and [Skills and Slash Commands](/articles/04_fabric_studio/studio_ai/11_skills_and_slash_commands.md).

<table>
    <thead>
        <tr>
            <th align="left" width="120px">Module</th>
            <th width="150px">Extension</th>
            <th width="150px">Latest Release</th>
            <th width="150px">Released Date</th>
            <th width="150px">Minimum Fabric Version</th>
            <th width="180px">Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td align="left">Studio AI Core Artifacts</td>
            <td>studio-ai-core-artifacts</td>
            <td>1.7.0</td>
            <td>Dec 4, 2026</td>
            <td>8.5.2</td>
            <td>The core Fabric skills for Studio AI (and for Claude Code, through the <strong>Init Claude Skills</strong> command): Broadway flows and actors, Logical Units, interfaces, web services, project helpers, troubleshooting, report and web app builders, security review and more. From version 1.6 it ships skills only, since the <strong>@k2-assistant</strong> and <strong>@k2-worker</strong> agents are built into the Studio. For Fabric 8.4.7 - 8.5.1, use version 1.5.1, which also adds the agents. Installs Studio AI Fabric Wiki as a dependency.</td>
        </tr>
        <tr>
            <td align="left">Studio AI Fabric Wiki</td>
            <td>studio-ai-fabric-wiki</td>
            <td>1.0.4</td>
            <td>Oct 20, 2026</td>
            <td>8.4.4</td>
            <td>Imports the Fabric Wiki into the project's <code>.fabric-wiki/</code> folder: the Broadway actors catalog, example Broadway flows and the Fabric Java API reference. The core skills use it as grounded reference content. Version 1.0.4 is generated from Fabric 8.5.3.</td>
        </tr>
        <tr>
            <td align="left">Studio AI Masking Skill</td>
            <td>studio-ai-masking-skill</td>
            <td>2.0.1</td>
            <td>Nov 29, 2026</td>
            <td>8.4.7</td>
            <td>A Studio AI skill for data masking: analysis, implementation, validation and troubleshooting, based on the project's requirements and existing configuration, including in-place and sequence masking. Requires Python 3; TDM is needed for table-level, in-place and sequence masking, but not for LU-level masking. Installs Studio AI Core Artifacts as a dependency; on Fabric earlier than 8.5.2, first install Studio AI Core Artifacts 1.5.1 manually.</td>
        </tr>
        <tr>
            <td align="left">Studio AI Migration Skills</td>
            <td>studio-ai-migration-skills</td>
            <td>1.3.0</td>
            <td>Nov 1, 2026</td>
            <td>8.4.4</td>
            <td>Studio AI skills that automate the data-transformation layer of a Fabric migration. Installs Studio AI Core Artifacts as a dependency.</td>
        </tr>
    </tbody>
</table>




## AI Connectors

LLM and MCP connectors are general Fabric AI extensions. They are not specific to AI Fusion, but AI Fusion agents use them to reach LLM providers and MCP servers. Install the connectors that your organization uses; see [LLM Connectors](/articles/AI_fusion/02_agents/10_llm_connectors.md) and [AI LLM Interface](/articles/24_non_DB_interfaces/15_LLM_interface.md).

<table>
    <thead>
        <tr>
            <th align="left" width="120px">Connector</th>
            <th width="150px">Extension</th>
            <th width="150px">Latest Release</th>
            <th width="150px">Released Date</th>
            <th width="150px">Minimum Fabric Version</th>
            <th width="180px">Interface Types</th>
        </tr>
    </thead>
    <tbody>
        <tr><td align="left">Anthropic</td><td>anthropic</td><td>3.1.6</td><td>Dec 16, 2026</td><td>8.4.0</td><td>Anthropic</td></tr>
        <tr><td align="left">AWS Bedrock</td><td>aws-bedrock</td><td>3.1.6</td><td>Dec 16, 2026</td><td>8.4.0</td><td>AWSBedrockLLM, AWSBedrockEmbedding, AWSBedrockKnowledgeBase</td></tr>
        <tr><td align="left">OpenAI</td><td>openai</td><td>3.1.6</td><td>Dec 16, 2026</td><td>8.4.9</td><td>OpenAI (OpenAI or Azure OpenAI), OpenAIEmbedding</td></tr>
        <tr><td align="left">Google GenAI</td><td>google-genai</td><td>3.1.6</td><td>Dec 16, 2026</td><td>8.4.0</td><td>GoogleLLM, GoogleEmbedding</td></tr>
        <tr><td align="left">Ollama (preview)</td><td>ollama</td><td>3.1.6</td><td>Dec 16, 2026</td><td>8.4.0</td><td>OllamaLLM, OllamaEmbedding</td></tr>
        <tr><td align="left">MCP Client (preview)</td><td>mcp</td><td>1.0.1</td><td>Apr 9, 2026</td><td>8.3.0</td><td>Mcp</td></tr>
    </tbody>
</table>


Connector notes:

- **AI Fusion 3.0.12 and later require version 3.1.6 of each LLM connector you use.** From 3.1.6 all connectors report tokens the same way: input includes cached tokens, output includes thinking, and total = input + output. Older connectors count tokens the old way. See [Token Usage](/articles/AI_fusion/02_agents/10_llm_connectors.md#token-usage).
- Other connector changes since the versions previously listed here: **Max Tokens** (Max Output Tokens on Google) now defaults to 64000 (32768 on Google) on new interfaces, and a reply that hits this limit fails with a message that names the interface and the property to raise (anthropic 3.1.4, openai 3.1.4, aws-bedrock 3.1.2, google-genai 3.0.3). Up to three custom request headers on the Anthropic, OpenAI and OpenAIEmbedding interfaces (anthropic 3.1.4, openai 3.1.4). A longer stream read timeout on Bedrock (aws-bedrock 3.1.1). OpenAI Hosts on Azure domains with API Type `openai` are used as configured (openai 3.1.5).
- When a 3.x connector is installed alongside AI Fusion, use AI Fusion 3.0.4 or later.
- The `xhigh` and `max` thinking levels require anthropic 3.0.3 or later, and aws-bedrock, openai and google-genai 3.0.1 or later.
- Claude on Microsoft Foundry requires anthropic 3.1.0 or later. Taking the Anthropic API key from Fabric's secret manager requires anthropic 3.1.1. Azure OpenAI, the Chat Completions API option and OAuth 2.0 client-credentials authentication require openai 3.1.0.
