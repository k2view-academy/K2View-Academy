# Creating Custom Agents

In addition to the built-in K2View agents, Studio AI lets you create your own agents. A custom agent has a name, a focused purpose, and a prompt you write. Once created, it appears in the chat alongside the built-in agents and can be addressed with `@AgentName` like any other.

Custom agents are useful when you have a repeated workflow that none of the built-in agents covers well: an agent specialized in a specific LU, a coding style enforcer, or an agent that always injects a particular set of project context.

## Creating a Custom Agent

1. Open the **AI Configuration** panel: click **More Actions...** ("…") in the AI Chat panel toolbar, then **Open AI Configuration**. See [Using the AI Chat](03_using_the_ai_chat.md#the-ai-chat-toolbar).
2. Select the **Agents** category.
3. Hover over the **Agents** row and click **+** (**Add Custom Agent**).
4. Enter an ID for the agent and press Enter. Studio creates the file <code>.agents/agents/&lt;id&gt;/agent.<span>md</span></code> with default content, and opens it in the editor.
5. In <code>agent.<span>md</span></code>, edit the fields at the top of the file, between the `---` lines, and write the agent's prompt below them. See [Agent Definition Fields](#agent-definition-fields).
6. Save the file (Ctrl+S).

> **Important:** Enter an ID that is not already used by another custom agent. If the ID exists, its <code>agent.<span>md</span></code> is overwritten with the default content, without a warning.

The new agent is immediately available in the AI Chat.

## Agent Definition Fields

The ID is the name of the agent's folder. All other fields are set in the agent's <code>agent.<span>md</span></code> file.

<table>
  <thead>
    <tr>
      <th>Field</th>
      <th>Required</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>ID</strong></td>
      <td>Yes</td>
      <td>A unique identifier used internally, entered when you create the agent. Use lowercase with hyphens (e.g., <code>my-agent</code>). Must not conflict with existing agent IDs. <code>k2-assistant</code> and <code>k2-worker</code> are reserved for the built-in agents: agent definitions under <code>.agents/agents/</code> with either ID are ignored.</td>
    </tr>
    <tr>
      <td><strong>Name</strong> (<code>name</code>)</td>
      <td>Yes</td>
      <td>The display name shown in the chat and in AI Configuration. This is also the <code>@Name</code> used to address the agent in the chat.</td>
    </tr>
    <tr>
      <td><strong>Description</strong> (<code>description</code>)</td>
      <td>Yes</td>
      <td>A one-line summary of what the agent does. Appears in the agent list and on the AI Chat welcome screen.</td>
    </tr>
    <tr>
      <td><strong>Prompt</strong></td>
      <td>Yes</td>
      <td>The text below the fields: the system prompt that defines the agent's behavior, persona, and knowledge. Use <code>{{variable}}</code> to insert a value, and <code>~{toolName}</code> to give the agent a tool. See <a href="07_ai_configuration_and_prompts.md">Customizing Agent Prompts</a>.</td>
    </tr>
    <tr>
      <td><strong>Default LLM</strong> (<code>defaultLLM</code>)</td>
      <td>Yes</td>
      <td>The model or model alias the agent uses. New agents are created with <code>default/universal</code>. If this line is missing, the agent is not loaded and does not appear in the Agents list.</td>
    </tr>
    <tr>
      <td><strong>Show in Chat</strong> (<code>showInChat</code>)</td>
      <td>No</td>
      <td>Whether the agent is offered in the chat's <code>@</code> list: <code>true</code> (default) or <code>false</code>. This is only the initial state. To change it later, use the <strong>Show in Chat</strong> toggle on the agent's page in AI Configuration.</td>
    </tr>
  </tbody>
</table>

## Where Custom Agents Are Stored

Custom agents are stored as files in the project workspace:

- <code>.agents/agents/&lt;id&gt;/agent.<span>md</span></code> - the default location for new agents.
- <code>.prompts/agents/&lt;id&gt;/agent.<span>md</span></code> - an older location, still read for backward compatibility. Older projects may also define agents in a `.prompts/customAgents.yml` file.

If the same ID exists in both folders, the agent in `.agents/agents/` is used.

> **Important:** The Studio AI Core Artifacts extension adds `.agents/` to the project's `.gitignore` file, and the line stays there after you uninstall the extension. In such a project, new agents under `.agents/agents/` are not committed to Git, so other team members do not get them. The extension does not add `.prompts/` to `.gitignore`, so agents under `.prompts/agents/` can be committed with the project.

Studio AI does not load custom agents from the user's home folder: there is no user-level (`~/.agents/agents/`) agent location that spans workspaces. This differs from skills, which are also read from `~/.agents/skills` (see [AI Features Settings](15_ai_features_settings.md#prompt-templates-and-skills)). To reuse an agent in another project, copy its folder into that project's `.agents/agents/`.

## Writing an Effective Custom Agent Prompt

The prompt is the most important part of a custom agent. A few guidelines:

**Start with identity and scope.** Tell the agent what it is and what it should focus on:

```
You are a specialized assistant for the customer_bank Logical Unit in this K2View project.
You help with designing and modifying tables, populations, enrichment functions, and globals
within this LU only.
```

**Include project-specific conventions.** If the agent should follow particular patterns:

```
Follow the project's coding standards:
{{prompt:coding-standards}}
Use try-with-resources for all database operations.
```

Here, `{{prompt:coding-standards}}` inserts the content of a prompt snippet: the file `.prompts/coding-standards.prompttemplate` in the project.

**Give the agent the tools it needs.** A `~{toolName}` reference makes a tool available to the agent. It does not insert the tool's result into the prompt:

```
Use ~{getFileContent} to read files and ~{searchInWorkspace} to search the project.
```

The available tools are listed in the **Tools** category of AI Configuration.

**Set boundaries.** Tell the agent what it should not do:

```
Do not modify any files outside the customer_bank LU directory. If a request requires
cross-LU changes, describe what is needed and ask the user to confirm.
```

**Use variables for dynamic context.** Inject the project path automatically:

```
The project is located at {{workspaceFolder}}.
```

In versions earlier than V8.5.6, `{{workspaceFolder}}` is filled in only while a project file is the active editor tab.

The available variables are listed in the **Variables** category of AI Configuration. Avoid variables that change often, such as `{{currentRelativeFilePath}}`, because they reduce prompt caching. See [Customizing Agent Prompts](07_ai_configuration_and_prompts.md#prompt-template-syntax).

## Example: A LU-Specific Coding Agent

Here is a complete example of a custom agent focused on a specific Logical Unit:

```yaml
---
name: CustomerBank-Dev
description: Coding assistant specialized in the customer_bank Logical Unit
defaultLLM: default/universal
showInChat: true
---
You are a senior K2View developer specializing in the customer_bank Logical Unit.

Your responsibilities:
- Writing and modifying Java functions (enrichments, populations, decision functions)
- Designing LU table schemas
- Reviewing code for correctness and K2View best practices

Conventions to follow in this project:
{{prompt:coding-standards}}

Current project: {{workspaceFolder}}

Use ~{searchInWorkspace} and ~{getFileContent} to find and read files.
Use ~{writeFileReplacements} to change existing files and ~{writeFileContent} to create new ones.

Only modify files within the customer_bank LU. For cross-LU work, propose the changes
and ask the user to confirm before proceeding.
```

## Editing and Deleting Custom Agents

To edit a custom agent, open its <code>agent.<span>md</span></code> file from the Project Tree (see [Where Custom Agents Are Stored](#where-custom-agents-are-stored)), change it, and save.

You can also click the pencil icon next to the prompt on the agent's page in AI Configuration. This saves your version of the prompt in a separate `prompt.prompttemplate` file in the agent's folder, which is used instead of the prompt in <code>agent.<span>md</span></code>.

To delete a custom agent, delete its folder, for example `.agents/agents/<id>`, from the Project Tree. AI Configuration has no delete option for agents.

To stop using an agent without deleting it, turn off **Enable Agent** on its page in AI Configuration. To only remove it from the chat's `@` list, turn off **Show in Chat**: other agents can still delegate tasks to it. Built-in agents cannot be deleted, only disabled or hidden.
