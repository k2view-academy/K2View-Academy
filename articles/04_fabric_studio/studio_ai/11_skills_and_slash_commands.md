# Skills and Slash Commands

Skills are reusable, structured instructions and domain knowledge that agents can draw on. They are named, and each skill's name doubles as a **slash command** you can type in the AI Chat input to invoke it directly.

> This article reflects the current <code>SKILL.<span>md</span></code>-based format, shipped via the **Studio AI Core Artifacts** extension. It replaces an earlier `.prompttemplate`-based format described in older versions of this article; if you have old-format skill files, they will not appear in the current Skills list.

## What Is a Skill?

A skill is a self-contained folder with a <code>SKILL.<span>md</span></code> entry point, plus any supporting reference files (and, in some cases, evaluation examples). <code>SKILL.<span>md</span></code> starts with a YAML frontmatter block and a markdown body:

```
---
name: my-skill
description: One or two sentences describing what this skill does and when to use it.
---

Detailed instructions for the task, written in markdown.
```

The fields at the top of the file must follow these rules:

<table>
  <thead>
    <tr>
      <th>Field</th>
      <th>Required</th>
      <th>Rules</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>name</code></td>
      <td>Yes</td>
      <td>Must be identical to the name of the skill's folder. Lowercase letters, digits and single hyphens only, for example <code>my-skill</code>.</td>
    </tr>
    <tr>
      <td><code>description</code></td>
      <td>Yes</td>
      <td>Up to 1024 characters. Agents use it to decide when to load the skill, so state both what the skill does and when to use it.</td>
    </tr>
    <tr>
      <td><code>allowedTools</code></td>
      <td>No</td>
      <td>A list of tool IDs, shown under <strong>Allowed tools</strong> in AI Configuration. It is informative only: Studio does not restrict the tools that the agent can use with the skill.</td>
    </tr>
  </tbody>
</table>

The instructions below the fields can be empty, but a skill without them gives the agent nothing to follow.

> **Important:** A skill that breaks one of these rules is not loaded, and Studio does not show an error. If a skill is missing from the **Skills & Slash Commands** category, check its `name`, its `description` and the name of its folder.

The skill's `name` is also its slash command trigger; the skill above would be invoked with `/my-skill`. Studio AI can also load a relevant skill automatically based on your request, without you typing the slash command yourself, when the addressed agent (such as `@k2-assistant`) is configured to do so.

## Using Slash Commands in the Chat

Type `/` in the chat input to see a list of available skills as slash commands. Select one, or type the full name. Then press **Shift+Enter** and write your request on a new line:

```
/fabric-commands
How do I deploy a Logical Unit?
```

> **Important:** Do not write the request on the same line as the name of the skill. Text on that line becomes part of the command and does not reach the agent, so the agent only loads the skill. You can also send the skill first, and your request in the next message.

Only the name of an existing command or skill is treated as a slash command. Text that merely starts with `/` - for example a file path such as `/opt/apps/fabric/workspace` - is sent as part of your message.

## Skills in AI Configuration

Every installed skill is listed, with its name and description, in the **Skills & Slash Commands** category of [AI Configuration](06_ai_configuration_and_settings.md#skills-and-slash-commands). Open a skill there to edit its <code>SKILL.<span>md</span></code>.

## Where Skills Are Stored

Studio looks for skills in the following locations, in this order:

1. `.prompts/skills/` in the project.
2. `.agents/skills/` in the project.
3. The folders listed in the **Skill Directories** setting, in the order they are listed.
4. The `skills` folder in the Studio's configuration folder.
5. `.agents/skills/` in the user's home folder.

Each skill is a folder directly under one of these locations, for example <code>.prompts/skills/my-skill/SKILL.<span>md</span></code>. Skills in deeper subfolders are not found.

If the same skill name exists in more than one location, only the first one found is loaded, and Studio does not show a warning. Open the skill in the Skills & Slash Commands category to see which file is used. Skills that come from an [Agent Plugin](12_mcp_servers.md) are listed under the plugin's name, so they do not collide with the others.

The Fabric skills are imported into `.agents/skills/` by the Studio AI Core Artifacts extension - from V8.5.2 the extension ships skills only, since @k2-assistant and @k2-worker are built into the Studio. Install it from the **Add the Studio AI core skills** step of the Get started with AI walkthrough, or from the K2 Exchange; see [Getting Started with Studio AI](01_getting_started_with_studio_ai.md#install-the-studio-ai-core-artifacts-extension).

### Skills and Git

The Studio AI Core Artifacts extension adds `.agents/` to the project's `.gitignore` file. As a result, **new skills that you create under `.agents/skills/` are not committed to Git**, and other team members do not get them. The line stays in `.gitignore` after you uninstall the extension.

Skills under `.prompts/skills/` are loaded in the same way, and the extension does not add this folder to `.gitignore`, so they can be committed with the project.

### Skill Directories

The **Skill Directories** setting, at the top of the Skills & Slash Commands category, adds folders to the list above.

- Enter the full path of the folder that contains the skill folders. A path can start with `~`, which stands for the user's home folder.
- The setting is saved in your user settings, not in the project. Each team member has to add the folder.
- The Studio AI Core Artifacts extension adds the project's `.agents/skills` folder to this setting. Studio already looks for skills in this folder, but adding it makes Studio find the imported skills right after the first installation. Keep this entry in the list.

## Skills Available in This Project

At the time of writing, this project's Skills & Slash Commands category listed the following (yours may differ):

<table>
  <thead>
    <tr>
      <th>Skill</th>
      <th>Slash Command</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>broadway-actor-builder</td><td><code>/broadway-actor-builder</code></td></tr>
    <tr><td>broadway-flow-builder</td><td><code>/broadway-flow-builder</code></td></tr>
    <tr><td>data-product-builder</td><td><code>/data-product-builder</code></td></tr>
    <tr><td>data-product-cowork</td><td><code>/data-product-cowork</code></td></tr>
    <tr><td>debug-broadway-flow</td><td><code>/debug-broadway-flow</code></td></tr>
    <tr><td>fabric-commands</td><td><code>/fabric-commands</code></td></tr>
    <tr><td>fabric-java-docs</td><td><code>/fabric-java-docs</code></td></tr>
    <tr><td>fabric-overview</td><td><code>/fabric-overview</code></td></tr>
    <tr><td>fabric-project-helper</td><td><code>/fabric-project-helper</code></td></tr>
    <tr><td>fabric-security-review</td><td><code>/fabric-security-review</code></td></tr>
    <tr><td>fabric-troubleshooting</td><td><code>/fabric-troubleshooting</code></td></tr>
    <tr><td>interface-builder</td><td><code>/interface-builder</code></td></tr>
    <tr><td>report-builder</td><td><code>/report-builder</code></td></tr>
    <tr><td>web-service-builder</td><td><code>/web-service-builder</code></td></tr>
    <tr><td>webapp-builder</td><td><code>/webapp-builder</code></td></tr>
  </tbody>
</table>

## Creating Custom Skills

The simplest way is to address `@CreateSkill` and describe the skill you want. State in your request whether to create it under `.agents/skills` or `.prompts/skills`; the default is `.agents/skills`. The choice affects whether the skill is committed to Git - see [Skills and Git](#skills-and-git). For its modes and limitations, see [Other Studio AI Agents](14_other_studio_ai_agents.md#createskill).

To create a skill manually, create a folder named after the skill in one of the [skill locations](#where-skills-are-stored), with a <code>SKILL.<span>md</span></code> file in the format shown above. The Project Tree has no option to create a folder. Instead, duplicate the folder of an existing skill and edit its files:

1. Right-click the folder of an existing skill in the Project Tree and duplicate it. The name you enter here cannot contain hyphens.
2. To use hyphens in the name, rename the new folder.
3. In the new folder's <code>SKILL.<span>md</span></code>, set `name` to the name of the folder, and update the description and the instructions.

The skill is available as soon as you save the file, without reloading the window. In versions earlier than V8.5.6, reload the window (**F1 > Developer: Reload Window**) if the `.prompts` or `.agents` folder itself did not exist when you opened the project.

> **Important:** Choose a name that no other skill uses, including the Fabric skills listed above. A skill with the same name can replace the existing one, or hide it, without a warning.

### Example: A Code Review Skill

```
---
name: k2review
description: Review a file for K2View best practices and common issues, such as JDBC resource management, SQL injection risks, exception handling, and naming conventions.
---

Review the file that the user names or attaches for the following issues:

1. JDBC resource management: ensure all connections, statements, and result sets are
   closed, preferably with try-with-resources.
2. SQL injection risks: verify that all SQL uses parameterized queries.
3. Exception handling: check that exceptions are caught at the appropriate level and
   logged correctly per our conventions.
4. Naming conventions: verify method and variable names follow our team standards.

For each issue found, explain the problem and provide a corrected version of the relevant code.
If no issues are found in a category, say so explicitly.
```

With this skill saved in a folder named `k2review` in one of the [skill locations](#where-skills-are-stored), type the following in the chat to review the file that is currently open:

```
/k2review
Review #_f
```

Variables such as `{{currentRelativeFilePath}}` are not replaced with their values inside a skill, so do not use them in its instructions.

## Slash Commands

A slash command is a prompt template that you run by typing `/` and its name. A skill gets one automatically. The other slash commands are listed separately, under **Slash Commands** in the Skills & Slash Commands category, with the agents that offer them. The built-in ones belong to specific agents, not to @k2-assistant:

- `/remember` - @Architect and @Coder.
- `/analyze-gh-ticket` - @Architect.
- `/fix-gh-ticket` and `/address-gh-review` - @Coder.
- The commands of @ClaudeCode, which is disabled by default.

The list that opens when you type `/` shows only the commands of the agent you are talking to, and the commands that are not limited to specific agents.

### Creating a Slash Command

Create a file named `<id>.prompttemplate` directly in the project's `.prompts` folder, with these fields at its top:

```
---
isCommand: true
commandName: review-flow
commandDescription: Review a Broadway flow
commandArgumentHint: <flow name>
commandAgents:
  - k2-assistant
---
Review the Broadway flow $ARGUMENTS. Check its error handling and its transactions.
```

- `commandAgents` lists the IDs of the agents that offer the command. Leave it out to offer the command in all agents.
- `$ARGUMENTS` is replaced with the text that the user writes after the command, on the same line. `$1`, `$2` and so on are replaced with the separate words. Unlike a skill, a command with one of these placeholders does receive that text.

In this example, `/review-flow CustomerFlow` asks @k2-assistant to review the flow CustomerFlow.

Use a slash command for a fixed request that you start yourself. Use a skill for instructions that the agent should also load on its own when they are relevant.

## Project Rules and Skills

From V8.5.4, @k2-assistant and @k2-worker also read a file named <code>AGENTS.<span>md</span></code> in the project's root folder. In V8.5.2 and V8.5.3 they read `.prompts/project-info.prompttemplate` instead.

- **<code>AGENTS.<span>md</span></code>** is part of every request. Use it for short rules that always apply, such as naming conventions and the project's structure.
- **A skill** adds only its name and description to every request. Its instructions are loaded when they are needed. Use it for detailed instructions for a specific task.

Do not define the same rule in both. If they contradict each other, the agents are instructed to follow <code>AGENTS.<span>md</span></code>. This is an instruction to the model and Studio does not enforce it, so the result is not guaranteed.
