# AI Fusion 1.x Release Notes

Release notes of the **aifusion** extension, versions 1.x. The newest version is listed first. Documentation for this version is in the [legacy section](/articles/AI_fusion/legacy_v1_v2/README.md).

For compatibility with Fabric and with the other AI Fusion extensions, see [AI Versions](/articles/Product_Versions/AI_versions.md).

<ul>
<li><a href="#v1.0.18">1.0.18</a> — December 7, 2026</li>
<li><a href="#v1.0.17">1.0.17</a> — October 13, 2026</li>
<li><a href="#v1.0.16">1.0.16</a> — October 5, 2026</li>
<li><a href="#v1.0.15">1.0.15</a> — 2026</li>
<li><a href="#v1.0.13">1.0.13</a> — June 17, 2026</li>
<li><a href="#v1.0.12">1.0.12</a> — May 5, 2026</li>
<li><a href="#v1.0.11">1.0.11</a> — April 24, 2026</li>
<li><a href="#v1.0.10">1.0.10</a> — April 14, 2026</li>
<li><a href="#v1.0.9">1.0.9</a> — April 9, 2026</li>
<li><a href="#v1.0.8">1.0.8</a> — January 12, 2026</li>
<li><a href="#v1.0.5">1.0.5</a> — November 18, 2025</li>
<li><a href="#v1.0.3">1.0.3</a> — September 23, 2024</li>
<li><a href="#v1.0.2">1.0.2</a> — September 14, 2024</li>
<li><a href="#v1.0.1">1.0.1</a> — August 13, 2024</li>
<li><a href="#v1.0.0">1.0.0</a> — August 2024</li>
</ul>



<a id="v1.0.18"></a>
## Version 1.0.18

**Released:** December 7, 2026 · **Minimum Fabric version:** 8.3.0

After upgrading, redeploy the `aifusion` Data Product.

### Chat

- **Copy a message.** A new Copy button on each message copies its text to the clipboard.
- **Stay in sync across tabs.** The active conversation is kept in the browser for up to 8 hours. Reopening the chat restores it, and other open tabs of the same customer update automatically when the conversation moves on.
- **New conversation button inside the chat**, for when the chat is embedded without the app header. It is hidden by default; show it with the `--chat-new-conversation-display` CSS variable. See [Display Toggle Variables](/articles/AI_fusion/legacy_v1_v2/02_agent_framework/13_chat_playground_customize.md#display-toggle-variables).
- **Feedback on restored messages.** You can now rate and comment on messages restored from history, including the first message, and the feedback is saved on the right message.
- The notes pop-up is now placed correctly when there is no room beside the chat, such as on the Observation conversation page.

### Agents

- Intermediate tool-calling steps are no longer shown in the agent's answer; only the final answer is streamed to the user. The tool steps are still available in the trace.



<a id="v1.0.17"></a>
## Version 1.0.17

**Released:** October 13, 2026 · **Minimum Fabric version:** 8.3.0

- **Observation:** the conversations table shows feedback counts (positive, negative and notes), and a new Feedback filter finds conversations by the feedback they received.
- **Observation:** Conversation Review lets you move between sessions.



<a id="v1.0.16"></a>
## Version 1.0.16

**Released:** October 5, 2026 · **Minimum Fabric version:** 8.3.0

- Fixed how notes are displayed on mobile screens.
- Fixed a security library version issue.



<a id="v1.0.15"></a>
## Version 1.0.15

**Released:** 2026 · **Minimum Fabric version:** 8.3.0

- Fixed feedback on the Observation dashboard.



<a id="v1.0.13"></a>
## Version 1.0.13

**Released:** June 17, 2026 · **Minimum Fabric version:** 8.3.0

- Planner, Refiner and Reflector improvements.
- Support for small screens.
- Fixes in the Evaluation trace view, the Session Monitor and more.



<a id="v1.0.12"></a>
## Version 1.0.12

**Released:** May 5, 2026 · **Minimum Fabric version:** 8.3.0

- The `entity_id` deep link to the chat works again.



<a id="v1.0.11"></a>
## Version 1.0.11

**Released:** April 24, 2026 · **Minimum Fabric version:** 8.3.0

- Supports Fabric 8.4.



<a id="v1.0.10"></a>
## Version 1.0.10

**Released:** April 14, 2026 · **Minimum Fabric version:** 8.3.0

- Fixed a path issue.
- Pipeline suites: in `suite.csv`, the `flowName` column is renamed to `caseFlowName`. Update existing suites.



<a id="v1.0.9"></a>
## Version 1.0.9

**Released:** April 9, 2026 · **Minimum Fabric version:** 8.3.0

- Export and import of multiple LUIs, when the instance ID is the same across the LUs.
- Flexible tool naming: a bare name for an internal flow, `LU__<lu>__<tool>` for a tool in another LU, or `MCP__<tool>` for an MCP server tool. Requires the MCP Client extension.
- The Trace panel is now filled in the Evaluation test workspace.
- Fixed time zone handling in the Trace, Observation and Evaluation views.
- The Save panel now opens when creating a new evaluation test.
- Bug fixes.



<a id="v1.0.8"></a>
## Version 1.0.8

**Released:** January 12, 2026 · **Minimum Fabric version:** 8.3.0

### Orchestrator Improvements

- The **Reflector** has a 4th routing option, **Clarify**, to ask the user for clarification when needed.
- The **Refiner** is activated only on the sub-agent path, where it refines sub-agent goals.
- New **Responder** component that crafts and formalizes the final response on all four paths, so organizations can define rules and instructions for response formatting. The Orchestrator actor accepts a `responderPrompt`.
- **Planner:** plans and procedures are no longer mandatory.

### General

- The GenAI Testing LU was merged into the `aifusion` LU.
- General tuning, cleanup and reorganization for improved usability.
- Added vector-based example flows.
- Fixed evaluation issues in non-development environments.



<a id="v1.0.5"></a>
## Version 1.0.5

**Released:** November 18, 2025 · **Minimum Fabric version:** 8.3.0

- Unified apps.
- New Orchestrator and Planner architecture.



<a id="v1.0.3"></a>
## Version 1.0.3

**Released:** September 23, 2024 · **Minimum Fabric version:** 8.1.0

- General availability (preview tag removed).
- Updated the link to the license file.



<a id="v1.0.2"></a>
## Version 1.0.2

**Released:** September 14, 2024 · **Minimum Fabric version:** 8.1.0

- UI customization using CSS and texts.
- New LLM query Refiner actor.
- Bug fixes and improvements.



<a id="v1.0.1"></a>
## Version 1.0.1

**Released:** August 13, 2024 · **Minimum Fabric version:** 8.0.0

- Fixed duplicate queries during the user story.
- Switched to the product-supplied `LLMConst` and `LLMAppend` actors.



<a id="v1.0.0"></a>
## Version 1.0.0

**Released:** August 2024 · **Minimum Fabric version:** 8.0.0

- Initial release (preview).
