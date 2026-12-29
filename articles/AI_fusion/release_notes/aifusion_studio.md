# AI Fusion Studio Release Notes

Release notes of the **aifusion-studio** extension (AI Fusion - Studio). The newest version is listed first. See [AI Fusion Studio](/articles/AI_fusion/03_studio/README.md) for the documentation.

For compatibility with Fabric and with the other AI Fusion extensions, see [AI Versions](/articles/Product_Versions/AI_versions.md).

<ul>
<li><a href="#v3.1.1">3.1.1</a> — December 28, 2026</li>
<li><a href="#v3.1.0">3.1.0</a> — December 20, 2026</li>
<li><a href="#v1.0.5">1.0.5</a> — December 16, 2026</li>
<li><a href="#v1.0.4">1.0.4</a> — November 30, 2026</li>
<li><a href="#v1.0.3">1.0.3</a> — November 9, 2026</li>
<li><a href="#v1.0.2">1.0.2</a> — November 6, 2026</li>
<li><a href="#v1.0.1">1.0.1</a> — September 29, 2026</li>
<li><a href="#v1.0.0">1.0.0</a> — September 28, 2026 (GA)</li>
<li><a href="#preview">0.0.x</a> — June–September 2026 (preview)</li>
</ul>



<a id="v3.1.1"></a>
## Version 3.1.1

**Released:** December 28, 2026 · **Minimum Fabric version:** 8.5.5 · **Requires:** aifusion 3.1.1

### Evaluation

- **One level per test case.** A case is evaluated at step level or at conversation level. Switching one on switches the other off. Cases that used both levels are now step-level cases. See [Choosing the Evaluation Level](/articles/AI_fusion/04_evaluation/01_authoring_test_cases.md#choosing-the-evaluation-level).
- **Choose the level when you save a chat.** The **Save as test case** dialog has a **Step** / **Conversation** switch. Conversation is the default.
- **Simulated user.** Studio writes a simulation script for each conversation-level case, and a simulated user follows it when the case runs. The script is written when you save the chat, or before the run if the case has none. See [The Simulated User](/articles/AI_fusion/04_evaluation/01_authoring_test_cases.md#the-simulated-user).
- **Cost & latency evaluation** has its own on/off section and its own box in the results, for both levels. See [Performance Dimensions](/articles/AI_fusion/04_evaluation/02_quality_criteria.md#performance-dimensions).
- **Stop** also cancels a run that is still being prepared.

### Trace and Observation

- **Time to first token** is shown on each step of the trace, for example `first token 850ms`.
- A new agent's Observation dashboard has an **Avg. Time to First Token** box.

### Widgets and Client Designer

- **Build widgets with Studio AI.** The new `chat-widget-builder` skill creates, changes or restyles a chat widget and adds it to the agent. See [AI-Assisted Agent Development](/articles/AI_fusion/03_studio/04_ai_assisted_development.md).
- **Show widgets** switch in the Agent Editor: turn an agent's widgets off and keep its widget list.
- With **Show widgets** off for a client, the Client Designer preview shows the greeting instead of a widget example.
- A client's own version of a built-in widget is listed under its Data Product.
- Fixed: the Client Designer's Settings tab lost the widget picked for the preview.
- Fixed: **Show widgets** in the Client Designer did not follow the client's settings file.



<a id="v3.1.0"></a>
## Version 3.1.0

**Released:** December 20, 2026 · **Minimum Fabric version:** 8.5.5 · **Requires:** aifusion 3.1.0

From this version, AI Fusion Studio follows the AI Fusion version numbers: Studio 3.1.x works with AI Fusion 3.1.x.

### Widgets

- **New Widget...** creates a widget (its skill and JS file) in one step and adds it to the agent.
- **Widget Preview** shows a widget beside its files while you edit them, in any client's look, light or dark, left-to-right or right-to-left.
- **Widgets picker** in the Agent Editor, and settings for **follow-up questions**.
- Widgets in Preview look as they do in the chat, and come back when a chat is reopened.

See [Widgets and Client Designer](/articles/AI_fusion/03_studio/05_widgets_and_client_designer.md).

### Hooks

- **Output stream** row in the Agent Editor's Hooks section, to set up the answer transform.
- The **?** on the Hooks section explains each hook and how to build its flow.

### Client Designer

- **Design a chat client in Studio**, with a live preview: its settings, its texts in any language, its stylesheet and how each widget looks.
- **New**, **Duplicate** and **Delete** chat clients from the AI Explorer.

See [Client Designer](/articles/AI_fusion/03_studio/05_widgets_and_client_designer.md#client-designer).

### AI Explorer and Editors

- The AI Explorer follows the editor you're in, and its shared and category folders start collapsed.
- One tab style across the Agent, Eval and Client Designer editors, and "Data Product" instead of "LU" throughout.



<a id="v1.0.5"></a>
## Version 1.0.5

**Released:** December 16, 2026 · **Minimum Fabric version:** 8.5.2 · **Requires:** aifusion 3.0.12

### Trace

- **All LLM calls are shown.** Chat naming, compaction, `LLMInvoke` calls inside tools and hooks, and your own tracked calls appear where they ran, marked "side · &lt;kind&gt;". The trace total counts the agent's own tokens and shows the rest as "+N side".
- **Totals include everything inside.** An entry's tokens (marked Σ) and time cover its nested LLM calls and tools, including a tool's pre- and post-tool hooks.
- **Usage report.** Click any token count for a breakdown of token types, calls and LLM time. The trace header shows the whole chat's time and tokens, with the same report.
- **A card per step.** Each chat step is a "Step N" card with its LLM and tool calls, tokens and time. The agent's name is in the trace header, next to a button that collapses or expands all steps.
- Tools name the sub-agent they ran, for example `Tool — task → credit-card`.
- Fixed: the collapsed trace bar counted the agent's tokens and time once per step.

See [The Trace Drawer](/articles/AI_fusion/03_studio/03_preview_and_trace.md#the-trace-drawer).

### Preview

- **Reopened chats keep their inputs.** Opening a chat from history restores the init params it started with, including chats started through the API. They are sent with new messages and included in **Save as test case**, **Share** and **Analyze**.

### Agent and Eval Editors

- Right-click shows **Cut / Copy / Paste / Select All**.
- **Ctrl+A** selects only the field or text you are in, not the whole page.
- Fixed: on long prompts, the Outline panel beside prompt fields stopped short.



<a id="v1.0.4"></a>
## Version 1.0.4

**Released:** November 30, 2026 · **Minimum Fabric version:** 8.5.2 · **Requires:** aifusion 3.0.11

- **Stop Evaluation.** Right-click a running test case or suite in the AI Explorer and choose **Stop Evaluation**, even if the run is still queued. See [Running Evaluations](/articles/AI_fusion/04_evaluation/03_running_and_results.md#running-from-studio).
- While a case or suite is running, the commands that would conflict with the run (**Run Evaluation**, **Rename**, **Move to Suite**, **Enable / Disable**) are disabled.
- "Couldn't start the evaluation" now appears only when the run fails to start; later errors show their own message.
- **Preview:** the inputs you enter for a chat are saved with the conversation and shown again when you reopen it.



<a id="v1.0.3"></a>
## Version 1.0.3

**Released:** November 9, 2026 · **Minimum Fabric version:** 8.5.2 · **Requires:** aifusion 3.0.10

- **Questions from subagents.** A new choice in the Subagents section of the Agent Editor: **Pass to the user** (default), **Answer them myself** or **Don't let them ask**. A **?** explains each choice. Sub-agent files get the same choice in a section of their own. See [Agent Editor](/articles/AI_fusion/03_studio/02_agent_editor.md#subagents).
- The new-agent template includes the setting, commented out.



<a id="v1.0.2"></a>
## Version 1.0.2

**Released:** November 6, 2026 · **Minimum Fabric version:** 8.5.2 · **Requires:** aifusion 3.0.9

- **Conversation-level evaluation.** In the Eval Editor, choose whether a test case is evaluated turn by turn, on the whole conversation, or both. For the conversation level, write the criteria the conversation must meet, or let **Ask AI** suggest them. The Evaluation tab shows which criteria were met, with the judge's explanation and links to the relevant turns.
- **Run hooks.** Add Broadway flows that run before and after a test case, and see the result of each one in the Evaluation tab.
- **Analyze** in the Eval Editor and the AI Explorer markers now also cover unmet conversation criteria and failed hooks.
- The Agent Editor describes the new turn-specific context of `step_start` hooks.
- Fix: a customized performance threshold is kept after saving.



<a id="v1.0.1"></a>
## Version 1.0.1

**Released:** September 29, 2026 · **Minimum Fabric version:** 8.4.7 · **Requires:** aifusion 3.0.8 for the new agent keys

- **Response guidelines** field in the Agent Editor, beside System prompt (`response_prompt`) — house style for the user-facing reply, which also travels to a sub-agent the agent hands a whole turn to.
- **Constraints** field (`constraints`) below Response guidelines — non-negotiable domain rules. Both sections have a **?** that opens a matrix showing what happens to each on `task`, on `delegate`, and when the agent answers itself.
- The Subagents section has an **Allow handing a turn to a subagent** toggle (`delegate`, off by default) and a route dropdown per sub-agent — **Both** / **Task only** / **Delegate only** (`invoke`).
- Saved test cases, shared chats and eval transcripts now contain the agent's reply alone, without the narration streamed before it.
- **Observation in new agents.** The new-agent template includes sample `Observation/signals.yaml` and `Observation/widgets.yaml` files, and the Agent Builder skill can create Observation signals and widgets for an agent.
- **Preview:** hover over one of your prompts to copy it, or edit it and send it again as a new turn. **Share**, **Save as test case** and **Analyze** are disabled while the chat is empty. After you fill in the **New chat** dialog, the cursor moves to the message box.
- **Test cases:** **Go to test case** opens the new case and selects it in the AI Explorer. **New Test...** and **New Eval Suite...** also select the new row in the AI Explorer.
- **Agent Editor:** all drop-downs look and behave the same. The ignored `search_reference.dir` field is removed.
- **Evaluation:** a clear *Couldn't start the evaluation* message when the evaluation pipeline fails to start.
- **Setting removed:** the `aifusion.fabricBaseUrl` setting is gone; Studio reaches Fabric on localhost. To use a Fabric server on another host, set the `FABRIC_BASE_URL` environment variable.



<a id="v1.0.0"></a>
## Version 1.0.0

**Released:** September 28, 2026 · **Minimum Fabric version:** 8.4.7

First GA release.

### New Features

- **Test auto-generator in the Agent Builder.** Builds an agent's eval suite end-to-end: each business question is run through the agent to capture a real answer, then saved as a runnable test case. See [AI-Assisted Development](/articles/AI_fusion/03_studio/04_ai_assisted_development.md).
- **Studio AI researcher.** An **Analyze** action on a Preview note diagnoses a bad agent answer, applies the fix, re-runs to verify, and offers a regression test — each step with your approval.
- **Planner plans from written procedures.** The planner reads the agent's `References/Procedures/` pack instead of searching earlier, unreviewed plans, and falls back to planning from the agent's capabilities when nothing matches.
- The Agent Builder is delivered as a Studio AI skill.

### Improvements

- The feedback **Note** pop-up opens upward when there is no room below, so its buttons are always reachable.
- **Save as test case** has a suite drop-down and other refinements.



<a id="preview"></a>
## Preview Versions (0.0.x)

**Released:** June–September 2026

- **0.0.16** (August 24, 2026) — the Thinking drop-down offers `xhigh` and `max`.
- **0.0.8** — React-based Agent Editor: collapsible form view, Monaco-based Source view and a chat tab for testing agents; calls go to the Fabric server hosting Studio using the browser session, with no URL or credential settings.
- **0.0.7** — Agent Editor UI refresh: card-based sections, agent / sub-agent badge, side-by-side Planning and Reference search on wide screens.
- **0.0.6** — the Agent Editor works in K2view Web Studio; AI Explorer and the New Agent / New Sub-Agent commands open agent definitions directly in the editor.
- **0.0.4** — first form-based Agent Editor for `agent.yaml` and sub-agent files: system prompt, tools, MCP interfaces, hooks, planning, reference search, skills and settings, with comment-preserving YAML writes.
