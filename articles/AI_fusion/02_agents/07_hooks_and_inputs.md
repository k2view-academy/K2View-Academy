# Hooks and Agent Inputs

**Hooks** are Broadway flows that the runtime runs at defined points of a turn. They let you prepare the context, enforce rules around tool calls, validate the answer and control error messages — with the full power of Broadway and Fabric, and without changing the agent's prompt.

Hook flows also define the agent's **inputs**: the values a client must provide when it starts a conversation, such as the customer ID.



## Hook Points

![Where hooks run in a turn](images/hook_points.svg)

```yaml
hooks:
  step_start: Banking_CustomerStory
  step_end: CheckAnswer
  pre_tool_call: GuardTools
  post_tool_call: AuditTools
  on_error: FriendlyError
  output_stream: UnmaskAnswer     # AI Fusion 3.1.0: rewrites the answer text, see below
```

Each value is the name of one Broadway flow in the agent's Data Product, or `LU__<lu>__<flow>` for a flow in another Data Product. `output_stream` works differently from the other hooks: see [Transforming the Answer](#transforming-the-answer-output_stream).

<table>
<tbody>
<tr>
<td width="140pxl"><strong>Hook</strong></td>
<td width="200pxl"><strong>Runs</strong></td>
<td width="230pxl"><strong>Flow receives</strong></td>
<td><strong>Flow returns</strong></td>
</tr>
<tr>
<td><code>step_start</code></td>
<td>Before the LLM sees the user's message. Also at the start of a turn that answers a pending <code>ask_user</code> question — see <a href="#step_start-on-an-answer-turn">step_start on an Answer Turn</a>.</td>
<td><code>query</code> (the user message), <code>step_id</code>, <code>sessionId</code>, <code>agentName</code>, <code>previous_additional_context</code></td>
<td><code>result</code>: a rewritten message for the LLM. Empty leaves the message unchanged.<br><code>additional_context</code>: context for the model on this turn only, added to the system prompt. See <a href="#additional-context-for-the-turn">Additional Context for the Turn</a>.</td>
</tr>
<tr>
<td><code>step_end</code></td>
<td>After the final answer. Not run when the turn paused on a question to the user.</td>
<td><code>final_answer</code>, <code>query</code>, <code>step_id</code>, <code>sessionId</code>, <code>agentName</code></td>
<td><code>result</code>: when not empty, the agent continues working with this text as a follow-up instruction (up to <code>max_step_continuations</code>, default 3).</td>
</tr>
<tr>
<td><code>pre_tool_call</code></td>
<td>Before every tool call.</td>
<td><code>tool_name</code>, <code>arguments</code>, <code>tool_call_id</code>, <code>iteration</code></td>
<td><code>decision</code>: <code>ALLOW</code> (default) or <code>BLOCK</code>.</td>
</tr>
<tr>
<td><code>post_tool_call</code></td>
<td>After every tool call.</td>
<td><code>tool_name</code>, <code>tool_call_id</code>, <code>result</code>, <code>duration_ms</code></td>
<td><code>stop: true</code> ends the run; the optional <code>result</code> becomes the answer. The hook cannot change the tool result seen by the LLM.</td>
</tr>
<tr>
<td><code>on_error</code></td>
<td>When the agent run fails (not for tool errors, which are returned to the LLM).</td>
<td><code>error</code> (<code>message</code>, <code>type</code>, <code>stackTrace</code>), <code>default_error_message</code>, <code>agentName</code>, <code>sessionId</code>, <code>step_id</code>, <code>iteration</code></td>
<td><code>result</code>: the message shown to the user. Empty keeps the default message.</td>
</tr>
</tbody>
</table>

In addition, every hook flow receives the agent inputs as externals.

![Agent Editor Hooks card of the banking agent](images/07_hooks_card.png)

Per-tool `before` and `after` hooks, configured on a single entry of `tools:`, use the `pre_tool_call` and `post_tool_call` contracts. See [Tools](/articles/AI_fusion/02_agents/03_tools.md#per-tool-hooks).

### Failure Behavior

Hooks fail closed: if a hook flow fails, the turn fails. A failing `pre_tool_call` hook blocks the tool call rather than allowing it. The exception is `on_error`: if the `on_error` flow itself fails, the failure is logged and the default error message is shown. Keep hook flows simple and fast, and handle expected conditions inside the flow.

### Additional Context for the Turn

From AI Fusion 3.0.9, a `step_start` hook can give the model extra context for the turn without rewriting the user's message. The text the hook returns in `additional_context` is added to the system prompt under an `## Additional Context` heading, before the response guidelines and constraints. It never replaces the prompt.

- The context applies to **this turn only**. On the next turn, the hook receives it back as `previous_additional_context`. To keep it, return it again — for example, compute a customer synopsis only when `previous_additional_context` is empty, and otherwise pass it through.
- `previous_additional_context` is empty on the first turn, when the previous turn returned none, or when `observability` is off (nothing is stored).
- When several `step_start` hooks return context, all of it is added under the same heading.
- The context of each turn is stored with the session. The Studio Trace does not show it.

Prefer `additional_context` over rewriting `result` when you only want to inform the model: the user's message stays as the user wrote it.

### step_start on an Answer Turn

When the user answers a pending `ask_user` question, the turn continues the paused work instead of starting a new request. From AI Fusion 3.0.9, `step_start` still runs at the start of that turn, once for each agent in the paused chain, so per-request setup such as a `FabricGet` runs on every request. On that turn:

- `query` is the user's answer.
- A rewritten `result` and any `additional_context` are ignored; the turn keeps the context it already had.
- A failing hook fails the turn.

See [Sub-Agents and Delegation](/articles/AI_fusion/02_agents/06_subagents_and_delegation.md#when-a-sub-agent-asks-the-user).



## Building a Hook Flow

Each hook type has a pair of Broadway actors, found under the **agent_hooks** tag:

<table>
<tbody>
<tr>
<td><strong>Hook</strong></td>
<td><strong>First actor (inputs)</strong></td>
<td><strong>Last actor (outputs)</strong></td>
</tr>
<tr>
<td><code>step_start</code></td>
<td><code>StepStartHookInput</code></td>
<td><code>StepStartHookOutput</code> — <code>message</code> → external <code>result</code>; <code>additional_context</code> → external <code>additional_context</code> (both optional). <code>StepStartHookInput</code> also provides <code>previous_additional_context</code>.</td>
</tr>
<tr>
<td><code>step_end</code></td>
<td><code>StepEndHookInput</code></td>
<td><code>StepEndHookOutput</code> — <code>continuation</code> → external <code>result</code></td>
</tr>
<tr>
<td><code>pre_tool_call</code></td>
<td><code>PreToolCallHookInput</code></td>
<td><code>PreToolCallHookOutput</code> — <code>decision</code> → external <code>decision</code></td>
</tr>
<tr>
<td><code>post_tool_call</code></td>
<td><code>PostToolCallHookInput</code></td>
<td><code>PostToolCallHookOutput</code> — <code>stop</code>, <code>result</code> → matching externals</td>
</tr>
<tr>
<td><code>on_error</code></td>
<td><code>OnErrorHookInput</code></td>
<td><code>OnErrorHookOutput</code> — <code>message</code> → external <code>result</code></td>
</tr>
</tbody>
</table>

Place the input actor first and the output actor last, and map the output actor's ports to the flow's output externals as shown.

![Broadway editor of the Banking_CustomerStory flow](images/07_step_start_flow.png)



## Transforming the Answer: output_stream

From AI Fusion 3.1.0, the `output_stream` hook rewrites the agent's **answer text** on its way to the user. The typical use is unmasking: the LLM only ever sees code words such as `K2[CUST_17]`, and the transform replaces them with the real values before the user sees the answer.

```yaml
hooks:
  output_stream:
    type: regex
    regex: 'K2\[(.*?)\]'
    group: 1               # the part of the match sent to the flow; the whole match is replaced
    flow: UnmaskValue      # gets the input `value` and returns the replacement as output `value`
```

<table>
<tbody>
<tr>
<td width="120pxl"><strong>Key</strong></td>
<td width="140pxl"><strong>Default</strong></td>
<td><strong>Meaning</strong></td>
</tr>
<tr>
<td><code>type</code></td>
<td><code>custom</code></td>
<td><code>regex</code>: each match of <code>regex</code> is replaced by the result of <code>flow</code>, called once for each different match in the turn.<br><code>custom</code>: your own hook flow builds the transform. <code>output_stream: MyFlow</code> is short for a custom flow.<br><code>log</code>: logs the answer stream and changes nothing, for debugging.</td>
</tr>
<tr>
<td><code>flow</code></td>
<td>—</td>
<td>For <code>regex</code>, the flow that returns the replacement (input <code>value</code>, output <code>value</code>). For <code>custom</code>, the hook flow.</td>
</tr>
<tr>
<td><code>regex</code>, <code>group</code></td>
<td>—, <code>0</code></td>
<td>For <code>regex</code>: a Java regular expression, and the group sent to the flow.</td>
</tr>
<tr>
<td><code>max_hold</code></td>
<td><code>200</code></td>
<td>For <code>regex</code>: the most characters held back while a match may still be forming.</td>
</tr>
<tr>
<td><code>from</code></td>
<td><code>own</code></td>
<td><code>parent</code>: a sub-agent uses its parent's transform. Other keys are then ignored.</td>
</tr>
</tbody>
</table>

How it behaves:

- **Only the answer text** goes through the transform. Thinking, tool calls and other events don't.
- **A match split across tokens is still found.** Text that could still become a match is held back until it is complete, and the text is always sent in order.
- **The stored answer is the original.** The chat history, and everything the LLM sees on the next turn, keep the text the LLM wrote. A chat reopened from history shows that text.
- **Fails open.** If the transform fails, a warning is logged and the answer is sent unchanged.

**A custom flow.** The flow runs once per turn, before the answer is sent. It gets the answer stream as the `stream` external and returns the stream to use, also as `stream`. Build it with the actors under the **agent_hooks** tag: `RegexStreamTransform`, `SegmentStreamTransform` (replaces each segment of text, cut at separator characters, with a flow's result), `JavaStreamTransform` (runs your own Java class from the flow's Data Product) and `LogOutputStream`. Each takes a `stream` and returns a `stream`, so you can chain them in one flow, for example to unmask two kinds of code words. The flows they call can read the agent's context with the `AgentInitParams` actor.

In AI Fusion Studio, set the transform in the **Hooks** card of the [Agent Editor](/articles/AI_fusion/03_studio/02_agent_editor.md#hooks).



## Agent Inputs

There is no input-parameter list in `agent.yaml`. Instead, the **external inputs declared by the agent's hook flows are the agent's inputs**:

- An external marked **mandatory** becomes a **required** input. A request without it fails ("Missing required input(s)").
- The inputs are listed by the `agents` web service (`input_params`), shown in the Studio **New chat** dialog (**Agent inputs**).
- Clients pass them as the `initParams` JSON object when calling the agent, for example `{"customerId":"1001"}`.
- They are injected as externals into every hook flow and every tool flow the agent calls, and forwarded to sub-agents.

![Studio Preview New chat dialog for the banking agent](images/07_new_chat_inputs.png)

Do not declare an external with a reserved name — `query`, `step_id`, `sessionId`, `agentName`, `final_answer`, `tool_name`, `arguments`, `tool_call_id`, `iteration`, `result`, `duration_ms`, `error`, `default_error_message`, `previous_additional_context`, `additional_context`. Such inputs are ignored, with a warning in the log.

### Trusted Inputs: the AgentInitParams Actor

For a sub-agent, an input may also be supplied by the calling LLM in the `task` or `delegate` arguments, so hook externals are not a trustworthy source for authorization scope. The **`AgentInitParams`** actor returns the inputs that the client passed to the top-level agent, which the model can never change:

- `initParams` — the full map; add an output named after a key (for example `customerId`) to read it directly.
- `sessionId`, `stepId`, `agentName`, `luName`.

Use `AgentInitParams` in any hook or tool flow that needs the customer identity for data access. It works in flows that the runtime calls directly, not in their inner flows.



## Example: Loading the Customer in step_start

The most common hook loads the entity the conversation is about, so the `query` tool works on its data. In the banking demo:

- The main agent's `step_start` flow, `Banking_CustomerStory`, declares the mandatory external `customerId`, loads the customer instance with the `GetWithSnap` actor (which also supports evaluation snapshots), builds a short customer profile, and on the first turn returns it together with the user's message as `result`. (A new flow can return such a profile as `additional_context` instead.)
- Each sub-agent's `step_start` flow, `LoadCustomerScope`, declares the mandatory `customerId` and loads the instance with `FabricGet`.

Because both flows declare `customerId` as mandatory, the client must choose the customer before the first message, and the main agent's sub-agent catalog shows `inputs: customerId` for every specialist.

> To make conversations reproducible in [Evaluation](/articles/AI_fusion/04_evaluation/README.md), load the entity in the main agent's `step_start` hook with `GetWithSnap`, so that snapshots of the data are captured with the test case.



## More Hook Examples

- **Guard a privileged tool** — a `pre_tool_call` flow returns `BLOCK` when `tool_name` is `fabric` and the command is not on an allow list.
- **Audit operations** — an `after` hook on `updateCreditCardLimit` writes the arguments and result to an audit table.
- **Check the answer** — a `step_end` flow verifies that the answer does not contain account numbers and, if it does, returns "Rewrite the answer without account numbers" as a continuation.
- **Friendly errors** — an `on_error` flow returns a localized message with a reference number.



**Next article:** [Sessions and Context](/articles/AI_fusion/02_agents/08_sessions_and_context.md)
