# AI Fusion 3.x Release Notes

Release notes of the **aifusion** extension, versions 3.x. The newest version is listed first.

For compatibility with Fabric and with the other AI Fusion extensions, see [AI Versions](/articles/Product_Versions/AI_versions.md).

<ul>
<li><a href="#v3.1.1">3.1.1</a> — December 28, 2026</li>
<li><a href="#v3.1.0">3.1.0</a> — December 20, 2026</li>
<li><a href="#v3.0.12">3.0.12</a> — December 16, 2026</li>
<li><a href="#v3.0.11">3.0.11</a> — November 29, 2026</li>
<li><a href="#v3.0.10">3.0.10</a> — November 9, 2026</li>
<li><a href="#v3.0.9">3.0.9</a> — November 5, 2026</li>
<li><a href="#v3.0.8">3.0.8</a> — October 19, 2026</li>
<li><a href="#v3.0.7">3.0.7</a> — September 28, 2026</li>
<li><a href="#v3.0.5">3.0.5</a> — August 24, 2026</li>
<li><a href="#v3.0.4">3.0.4</a> — August 18, 2026</li>
<li><a href="#v3.0.0">3.0.0</a> — August 2026</li>
</ul>



<a id="v3.1.1"></a>
## Version 3.1.1

**Released:** December 28, 2026 · **Minimum Fabric version:** 8.5.5

### Upgrading

1. Install AI Fusion 3.1.1.
2. Redeploy the `aifusion` Data Product and its web files, and `k2_ws`. The deploy adds the average time to first token to the insights database.
3. Agent developers: install [AI Fusion Studio 3.1.1](/articles/AI_fusion/release_notes/aifusion_studio.md#v3.1.1).
4. Remove `?persistSession=off` from chat URLs (see Breaking Changes).
5. Review test cases that were evaluated on both levels (see Breaking Changes).
6. To show the new **Avg. Time to First Token** box for an existing agent, add it to the agent's `Observation/widgets.yaml`. See [Agent Scope](/articles/AI_fusion/05_observation/01_observation_dashboard.md#agent-scope).

### Chat Sessions

- **The chat survives reloads and follows the user across tabs.** A conversation is kept in the browser for 8 hours. Reopening the page, or switching back to the same customer, brings it back with its widgets and feedback, and tabs open on the same chat stay in step. On by default; each chat client can turn it off.
- **New conversation button** in the chat's top corner, for chats embedded without a header. Off by default.
- **Add context the user didn't type**, such as the current page, product or language, to every message. The user still sees only what they typed.
- **Fixed:** a chat opened for one customer could continue another customer's conversation.
- **Fixed:** a failed history load no longer blanks the chat, and messages sent from two tabs at once no longer get mixed up.

See [Keeping the Conversation](/articles/AI_fusion/02_agents/13_chat_clients.md#keeping-the-conversation) and [Adding Context to Every Message](/articles/AI_fusion/02_agents/13_chat_clients.md#adding-context-to-every-message).

### Evaluation

- **Simulated user.** A conversation-level test case now runs against a simulated user that pursues the goals of the recorded conversation and reacts to what the agent actually answers, instead of repeating the recorded questions. See [The Simulated User](/articles/AI_fusion/04_evaluation/01_authoring_test_cases.md#the-simulated-user).
- **Cost and latency of the whole conversation.** Conversation-level cases can now also check total tokens and time against the recorded conversation. See [Performance Dimensions](/articles/AI_fusion/04_evaluation/02_quality_criteria.md#performance-dimensions).

### Trace and Observation

- **Time to first token** shows how quickly the agent starts to answer: per step in the trace, as an **Avg. Time to First Token** box in the Observation dashboard, and as a sortable **Avg First Token** column in the conversations table. Chats analyzed before this version have no value. See [Observation Dashboard](/articles/AI_fusion/05_observation/01_observation_dashboard.md).

### Widgets and Chat

- **Turn an agent's widgets off and keep the list**, with `widgets_enabled: false` in `agent.yaml`. See [Giving an Agent Widgets](/articles/AI_fusion/02_agents/12_widgets.md#giving-an-agent-widgets).
- **Hidden requests don't name the chat.** A message the user didn't type, such as an opening request, is never used as the chat's name.
- **Fixed:** an embedded chat whose client has no text for a label now shows the chat's own text.

### Breaking Changes

- **The `?persistSession=off` URL parameter is removed.** To not keep conversations, set `features.persistSession: false` in the client's `ui.jsonc`.
- **A test case is evaluated on one level**, step or conversation. A case that was set to both levels now runs at step level only. To keep checking its conversation criteria, switch it to conversation level, or duplicate it and use one copy per level.



<a id="v3.1.0"></a>
## Version 3.1.0

**Released:** December 20, 2026 · **Minimum Fabric version:** 8.5.5

### Upgrading

1. Install AI Fusion 3.1.0.
2. Redeploy the `aifusion` Data Product and its web files, and every Data Product that has widgets or chat clients.
3. Agent developers: install [AI Fusion Studio 3.1.0](/articles/AI_fusion/release_notes/aifusion_studio.md#v3.1.0).
4. Replace `widget: true` in your agents with a list of widgets, and move chat clients off `widgets.json` (see Breaking Changes).

### Widgets Are Skills

- **Build your own widgets.** A widget (chart, table, card) is now a skill that describes its data, plus a JS file that draws it. The agent fills in the data, and the widget looks the same in the chat, the agent playground, Observation, Studio and your own web app. Create one in AI Fusion Studio with **New Widget...**.
- **Choose each agent's widgets** with a list in `agent.yaml`, for example `widget: [table, bar, kpi, profile-card]`, or in the Studio widget picker.
- **Ten built-in widgets:** table, bar, line, area, stacked bar, pie, KPI, link, single link and follow-up questions.
- **The agent's widget data is checked** before it is shown, so a bad widget is fixed by the agent instead of reaching the user broken.
- **Widgets come back with the chat.** A chat reopened in Studio or reviewed in Observation shows its widgets again, and the agent can answer questions about a widget it showed earlier.

See [Widgets and Follow-up Questions](/articles/AI_fusion/02_agents/12_widgets.md).

### Follow-up Questions

- **`followups: true`** ends every answer with two to four suggested next questions as clickable chips. You can use your own wording and a cheaper model for them. If they can't be made, the answer is shown without them. See [Follow-up Questions](/articles/AI_fusion/02_agents/12_widgets.md#follow-up-questions-after-every-answer).

### Chat Clients

- **One chat, styled per customer.** Each chat client sets its own look, texts and languages (including right-to-left), logo and icons, without code changes. Pick it with `?client=<name>` on the chat URL.
- **Embed the chat in a customer's site** in an iframe, and control it from the host page: send messages, add widgets, react to links and handoff.
- **Agent and inputs on the URL.** `?agent=<name>&lu=<LU>&in.<input>=<value>` opens the chat on any agent with its inputs, and can open with the agent's answer instead of a greeting.
- **Clients can draw widgets their own way** for their brand.
- **Client Preview**, a new page of the AI Data Fusion app, shows the chat as a customer's site embeds it and copies the embed URL.

See [Chat Clients](/articles/AI_fusion/02_agents/13_chat_clients.md).

### Output Stream Hooks

- **Transform the answer on its way to the chat (`hooks.output_stream`).** A hook can rewrite the agent's answer text before the user sees it, for example to unmask values such as `K2[CUST_17]` that the LLM only sees masked. Use a regex with a lookup flow, your own flow, or a log of the stream. Only the answer text is changed, and the chat history keeps what the LLM wrote. If the transform fails, the answer goes out unchanged. A sub-agent can use its own transform or its parent's. See [Transforming the Answer](/articles/AI_fusion/02_agents/07_hooks_and_inputs.md#transforming-the-answer-output_stream).
- **Add widgets after a reply.** `hooks.afterMessage` in a chat client names a web service called after each reply; the widgets it returns are shown under that reply.

### Chat History

- **A chat history panel** for pages that host the chat: the user's chats with search, pinning, renaming and tags.

### Breaking Changes

- **`widget: true` is deprecated**, and the `build_widget` tool is removed. List the agent's widgets instead, for example `widget: [table, bar, line, pie]`. See [Upgrading from AI Fusion 3.0](/articles/AI_fusion/02_agents/12_widgets.md#upgrading-from-ai-fusion-30).
- **Every widget needs its JS file.** Widget skills that still have a `layout:` don't load, and the data key is renamed from `data:` to `schema:`.
- **Chat clients no longer read `widgets.json`.** Move the widgets to the server as widget skills. Widget CSS uses new class names, and the chat's texts move from `ui.jsonc` to `translations.json`. See [Upgrading Clients](/articles/AI_fusion/02_agents/13_chat_clients.md#upgrading-clients-from-ai-fusion-30).
- The standalone `chat` entry is removed from `apps.json`.



<a id="v3.0.12"></a>
## Version 3.0.12

**Released:** December 16, 2026 · **Minimum Fabric version:** 8.5.1 (8.5.2 required for AI Fusion Studio 1.0.5)

### Upgrading

Follow this order:

1. Install AI Fusion 3.0.12.
2. Install version 3.1.6 of each LLM connector you use: anthropic, openai, aws-bedrock, google-genai, ollama. Older connectors count tokens the old way.
3. Redeploy the `aifusion` Data Product. The deploy adds the new columns to the insights tables (pinned chats and cache tokens) and corrects the token counts of older sessions.
4. Agent developers: install [AI Fusion Studio 1.0.5](/articles/AI_fusion/release_notes/aifusion_studio.md#v1.0.5).

### Pinned Chats

- **Pin a chat to keep it.** Pinned chats are never removed by the retention cleanup. A user can pin or unpin their own chats with the new `chats/{sessionId}/pin` web service, and `GET /chats` returns pinned chats even when they are older than the list's limit. See [Pin a Chat](/articles/AI_fusion/02_agents/09_invoking_agents.md#pin-a-chat).
- **Observation:** a star column pins and unpins a conversation, a **Pinned Conversations** filter finds pinned chats in any date range, and the conversations table sorts by any column except Summary. See [Conversation Details Table](/articles/AI_fusion/05_observation/01_observation_dashboard.md#conversation-details-table).

### LLM Usage and Tokens

- **Every LLM call is in the trace.** Besides the agent's own calls, the trace now shows chat naming, compaction, `LLMInvoke` calls inside tool and hook flows, the evaluation judge, embeddings and your own calls, each marked with its kind and its tokens. They are shown where they ran (under the tool call, or inside the agent) and counted next to the agent's own tokens, not inside them. They never enter the chat history. See [LLM Usage by Kind](/articles/AI_fusion/02_agents/08_sessions_and_context.md#llm-usage-by-kind).
- **Track your own LLM calls.** Give an `LLMInvoke`, `LLMToolInvoke` or `LLMAgentInvoke` actor a `kind`, or call the new `trackedLlmInvoke` function, and the call is recorded in the chat's usage and trace. See [Tracking Your Own LLM Calls](/articles/AI_fusion/02_agents/08_sessions_and_context.md#tracking-your-own-llm-calls).
- **Token totals by kind.** The new **UsageTotals** actor returns a chat's or step's tokens split into the agent's own, side calls, by kind and by step.
- **Same token counts for every provider.** Input tokens include cached tokens (cache read and cache write), output includes thinking, and total = input + output. Observation no longer shows negative "input without cache" numbers for Anthropic and Bedrock sessions. Requires connectors 3.1.6. See [Token Usage](/articles/AI_fusion/02_agents/10_llm_connectors.md#token-usage).
- **Fixed:** evaluation stats credited each step of a multi-step chat with the whole chat's tokens.

### Agents

- **Agents and skills over MCP.** The MCP server of each Data Product can now list, inspect and run its agents and read their skills, with the new `listAgents`, `getAgent`, `invokeAgent`, `listSkills` and `readSkill` tools. See [Agents and Skills over MCP](/articles/AI_fusion/02_agents/09_invoking_agents.md#agents-and-skills-over-mcp).
- **Chat tags.** `GET /chats` takes a new optional `tags` parameter (for example `tags=Topic,Sentiment`) and returns each chat's insight tags. See [Chats of the Current User](/articles/AI_fusion/02_agents/09_invoking_agents.md#chats-of-the-current-user).
- **A chat session stays with its agent.** A session can be continued only by the agent, in the Data Product, that started it. Other calls are refused with "This session can't be continued by this agent. Start a new session." See [Sessions](/articles/AI_fusion/02_agents/08_sessions_and_context.md#sessions).
- **Clear message when a reply is too long.** When a reply hits the interface's output-token limit, the chat shows the connector's message, which names the interface and the property to raise, instead of a generic error. Requires anthropic 3.1.4, openai 3.1.4, aws-bedrock 3.1.2 or google-genai 3.0.3 or later. See [Key Interface Properties](/articles/AI_fusion/02_agents/10_llm_connectors.md#key-interface-properties).



<a id="v3.0.11"></a>
## Version 3.0.11

**Released:** November 29, 2026 · **Minimum Fabric version:** 8.5.0 (8.5.2 required for AI Fusion Studio 1.0.4)

After upgrading, redeploy the `aifusion` Data Product and `k2_ws`. The deploy also adds any new columns to the existing Observation insights tables, on SQLite and Postgres.

### Agents

- **Plain-text answers from the API.** Clients that cannot read Server-Sent Events can now get the answer as plain text: pass `responseFormat=text` to `/api/v1/agent`, or call the new `/api/v1/chat` endpoint, which takes the same parameters. Only the answer text, questions to the user and error messages are sent. See [Invoking Agents](/articles/AI_fusion/02_agents/09_invoking_agents.md#plain-text-answers).
- **Linked sub-agents from another Data Product work on their own.** A sub-agent linked from another LU now finds its own hooks, tools, skills and sub-agents in its own LU. Before, they were looked up in the calling agent's LU, so its hooks and tools failed and its skills were not loaded. See [Linked Agents from Other Data Products](/articles/AI_fusion/02_agents/06_subagents_and_delegation.md#linked-agents-from-other-data-products).
- **Init params from API calls are saved** with the conversation, so test cases saved from such conversations, and conversations exported from Observation, keep the agent's inputs.

### Evaluation

- **Clearer failures.** If the judge returns an empty or invalid reply, or the case's snapshot cannot be prepared, the test case now fails with a clear message instead of getting a partial score or running on the original data.
- **New snapshot mode `last`**, which keeps only the last turn's snapshot. `first+last` now keeps only the first and last snapshots. See [Snapshots](/articles/AI_fusion/04_evaluation/04_snapshots_and_production_import.md#making-an-agent-snapshot-ready).
- Imported snapshots are never refreshed from live data during a run.
- Test cases that check only performance dimensions no longer call the judge.

### Breaking Changes

- The cleanup pipelines are renamed: `cleanupExecutor` is now `ObservationCleaner`, and `storageCleanupExecutor` is now `EvaluationCleaner`. Update any jobs or schedules that use the old names.
- The `each step` snapshot mode of the `Snap` actor is renamed to `all`. Change flows that use `each step`.



<a id="v3.0.10"></a>
## Version 3.0.10

**Released:** November 9, 2026 · **Minimum Fabric version:** 8.5.0

- **Choose who answers sub-agents' questions.** A new agent setting, `subagent_questions`, decides what happens when a sub-agent asks a question: pass it to the user (the default, as before), let the calling agent answer it itself so the turn keeps going, or not let the sub-agents ask at all. Use one of the last two for agents that have nobody to ask, such as agents called through an API — they now get a result instead of a question. See [Choosing Who Answers](/articles/AI_fusion/02_agents/06_subagents_and_delegation.md#choosing-who-answers-subagent_questions).



<a id="v3.0.9"></a>
## Version 3.0.9

**Released:** November 5, 2026 · **Minimum Fabric version:** 8.5.0 (8.5.2 required for AI Fusion Studio 1.0.2)

After upgrading, redeploy the `aifusion` Data Product (full deploy) and `k2_ws`.

### Agents

- **Sub-agents keep their progress.** When a sub-agent asks the user a question, for example "Which loan account?", the user's answer now goes back to that same sub-agent, which continues where it stopped. Previously, the answer went to the main agent, which started the sub-agent again from scratch, so the user could be asked the same question twice or get a reply about work that was never done. This applies to sub-agents at any level and to approving a plan. See [Sub-Agents and Delegation](/articles/AI_fusion/02_agents/06_subagents_and_delegation.md#when-a-sub-agent-asks-the-user).
- **Turn-specific context from hooks.** A `step_start` hook can now give the agent extra context for the current turn, for example "Customer 123 is a VIP and prefers Hebrew", without changing the user's message or the agent's instructions. The context applies to that turn only. The hook receives the previous turn's context, so it decides on each turn whether to keep it, replace it or drop it.
- **Hooks run when the user answers a question.** When the user answers a question the agent asked, the `step_start` hook now runs again, so setup work such as loading the customer's data is done before the agent continues. The agent keeps the context it had when it asked the question. See [Hooks and Agent Inputs](/articles/AI_fusion/02_agents/07_hooks_and_inputs.md#additional-context-for-the-turn).
- **Streaming from flows and nested agents.** Text that a flow streams to the chat, for example from a hook, a flow tool or an LLM call inside a flow, now appears in the chat as a proper message from the right agent and is not added to the agent's final answer. An agent called from inside a flow streams into the same chat without ending it. See [Invoking Agents](/articles/AI_fusion/02_agents/09_invoking_agents.md#the-event-stream).
- **Rename a chat.** A new web service sets a chat's name in place of the generated one. See [Invoking Agents](/articles/AI_fusion/02_agents/09_invoking_agents.md#rename-a-chat).

### Evaluation

- **Conversation-level evaluation.** A test case can now be judged on the whole conversation, not only turn by turn. You describe in plain sentences what the conversation must achieve, for example "The agent confirms the account before sharing the balance", and the results show which criteria were met, with the judge's explanation. Existing test cases are not affected. See [Evaluation](/articles/AI_fusion/04_evaluation/README.md).
- **Run flows before and after a test case.** A test case can run Broadway flows before and after it, for example to prepare test data, check that the agent actually updated a record, or clean up. If a preparation flow fails, the test case is not run; if a checking flow fails, the test case fails.
- Fixes to performance thresholds and evaluation input parameters.



<a id="v3.0.8"></a>
## Version 3.0.8

**Released:** October 19, 2026 · **Minimum Fabric version:** 8.4.0 (8.5.2 recommended)

The `aifusion` extension no longer depends on the AI Fusion Studio and Pipeline extensions; install them separately. The Pipeline extension is needed to run evaluations.

### Agents

- **Agent delegation.** A new `delegate` tool lets an agent hand the turn to a sub-agent. The sub-agent's reply goes straight to the user as the final answer, so the parent no longer restates it. To enable it, set `delegate: true` at the top level of the agent; it is off by default. Use the existing `task` tool when the parent needs the sub-agent's result to finish the work itself. See [Sub-Agents and Delegation](/articles/AI_fusion/02_agents/06_subagents_and_delegation.md).
- **Choose how each sub-agent is called.** Under `sub_agents:`, set `invoke:` to `task`, `delegate` or `both` (default) to control which tools can call that sub-agent.
- **`response_prompt`.** A new top-level key for the reply's tone and format, so it no longer has to sit inside `system_prompt`. When an agent delegates, the sub-agent answers in the calling agent's style.
- **`constraints`.** A new top-level key for rules the agent must always follow, for example "show only the last four digits of a card number". Unlike `response_prompt`, constraints are never dropped: when an agent delegates, the sub-agent follows the caller's constraints as well as its own. Put tone and format in `response_prompt` and must-follow rules in `constraints`.
- **Follow-up turns after a delegation.** The sub-agent's answer is saved in the conversation history, so the next turn sees what was answered. Before this, the agent could ask again or mix up the earlier request with the new one.
- **Saved test cases, exports and eval transcripts** record the turn's actual final answer, not the agent's in-progress narration.
- **Planning agents** get the plan-execution rules automatically (work the to-dos in order, resume from the first pending to-do after asking the user). You no longer need to write them into `system_prompt`.

### Observation

- **Per-agent Observation.** The Observation dashboard has an agent selector. Choosing an agent scopes the dashboard and the conversations table to that agent's sessions, and shows the agent's own widgets, defined in `<LU>/AI/Agents/<agent>/Observation/widgets.yaml`. See [Observation Dashboard](/articles/AI_fusion/05_observation/01_observation_dashboard.md).
- **Per-agent analyzer signals.** The general signals that drive the overall dashboard (`Resolution Status`, `Sentiment`, `Topic`) still apply to every agent. An agent can add its own use-case signals in `<LU>/AI/Agents/<agent>/Observation/signals.yaml`, which its `widgets.yaml` can read, and can redefine the values of `Topic`. The analyzer no longer drops the last signal of a batch. See [Configuring Observation](/articles/AI_fusion/05_observation/03_configuring_observation.md).
- **Feedback filter.** You can filter the conversations list by user feedback.
- **Conversation review.** New navigation between conversations and an improved conversations table. The thumbs and note icons show correctly on reviewed messages. Notes open as an overlay when there is no room beside the message, follow it on scroll, and close on an outside click.
- **Failed chat analysis is reported.** A session whose analysis fails is marked as failed instead of being left in an unclear state.

### Evaluation

- **Starting an agent evaluation** gives clear errors: if the Pipeline extension is not installed, the API returns 503; if the pipeline could not be started, it returns 409.

### Breaking Changes

- `Mtable/chat_signals.csv` is renamed to `Mtable/observation_signals.csv`. If you customized `chat_signals.csv`, move those rows to `observation_signals.csv`, or to an agent's `Observation/signals.yaml` for agent-specific signals.
- Removed: the `chatSummary` web service, and the `ChatAnalytics`, `SentimentQuery`, `runChatAnalyzePipeline` and `RetrieveBatchMessages` flows.



<a id="v3.0.7"></a>
## Version 3.0.7

**Released:** September 28, 2026 · **Minimum Fabric version:** 8.4.0

- **Planner and to-do list:** plans are saved, with one live to-do list that stays in place.
- `settings.llm_interface` in the agent's YAML file is honored.
- The aifusion deploy flow no longer fails on `ALTER TABLE` errors.
- Resuming after `ask_user` is more reliable.



<a id="v3.0.5"></a>
## Version 3.0.5

**Released:** August 24, 2026

### New Features

- **`AgentInvoke` actor.** Runs an AI Fusion agent turn from any flow in any Data Product and returns its final answer. Set `agent`, `luName` and `interface` on the actor; link `content`, `sessionId` and `initParams`. Leave `luName` empty for the `aifusion` Data Product and `interface` empty to use the agent's configured interface. The invoked agent runs a full turn — session state, history, hooks, tools and observability persist under `sessionId`, as for an API call. See [Invoking Agents](/articles/AI_fusion/02_agents/09_invoking_agents.md).
- **New thinking levels `xhigh` and `max`**, in addition to `off`, `low`, `medium` and `high`, for agent `settings.thinking`. Each connector maps the level to its provider's API. `xhigh` is usually the best choice for agentic, tool-using agents on Claude. Requires connector versions that support them (see [LLM Connectors](/articles/AI_fusion/02_agents/10_llm_connectors.md)); older connectors treat the new levels as `off`.
- The `thinking` dropdown of the `LLMInvoke`, `LLMAgentInvoke` and `LLMAgent` actors offers the two new levels.



<a id="v3.0.4"></a>
## Version 3.0.4

**Released:** August 18, 2026

### Changes

- The extension now ships complete folders (`common/ai`, `common/batch`, the aifusion Broadway and Java folders) instead of hand-maintained file lists.
- Vector pipeline flows moved to `Broadway/vectors`, and the `fileToEmbedding` flow to `Broadway/chunker`.
- Helpers shared with the LLM connectors moved to a new `common/llmprovider` package. The core extension and the connectors no longer ship any common file, so they can be installed and upgraded at different versions without overwriting each other.

### Removals

- Retired 1.x/2.x code is deleted: the legacy `Chat` implementation and the `ChatPromptBuilder`, `ChatSessionParams`, `SetChatSessionParam`, `WriteToOutputStream`, `PrependParamsToStream` and `SaveState` actors.
- **Breaking:** `SaveState` and `PrependParamsToStream` were still shipped in 3.0.0–3.0.3. Flows that call them no longer resolve. Version 3.0.3 is the last version that contains them.

### Fixes

- The `EvalRead` and `SuiteRead` actors now ship with their implementation. Previously, evaluation worked only when an LLM connector extension happened to supply these classes.
- The `LLMBatchStart` actor now ships with its implementation and resolves in all installations.



<a id="v3.0.0"></a>
## Version 3.0.0

**Released:** August 2026

The first release of the AI Fusion 3 agent platform: declarative agents (`agent.yaml`) with tools, skills, sub-agents, reference packs, planning, hooks and the streaming `agent` web service. See [What's New in AI Fusion 3](/articles/AI_fusion/02_whats_new_in_v3.md).

### Packaging

- The core extension no longer includes the vector ingestion and search pipelines, the vector example flows, the `fileToEmbedding` flow or the domain demos. (They first moved to a separate `aifusion-demo` extension; the banking demo now ships in **aifusion-banking-demo** — see [Version 3.0.9](#v3.0.9).)
- The chunker and its Flexmark dependency were removed from the extension.

### Deprecations

- The `Chat` actor and the `chat` web service are superseded by the agent platform. The `chat` web service is disabled, and the `Chat`, `ChatPromptBuilder`, `ChatSessionParams`, `SetChatSessionParam`, `WriteToOutputStream` and `PrependParamsToStream` actors are excluded from the extension.

### Breaking Changes

- The `Chat` actor and the `chat` endpoint are no longer available. Use the `agent` web service or the agent actors.
- Vector pipelines, the chunker and the domain demos are no longer part of `aifusion`.
- Agents built as Broadway agentic flows in 2.x must be re-implemented as declarative agents. See [Moving from AI Fusion 2.x](/articles/AI_fusion/02_whats_new_in_v3.md#moving-from-ai-fusion-2x).
