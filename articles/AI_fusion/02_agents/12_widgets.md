# Widgets and Follow-up Questions

A **widget** is a chart, table or card that the agent shows next to its text answer. From AI Fusion 3.1.0, every widget is a **skill** that describes its data, plus a **JS file** that draws it. The agent decides when to show a widget and fills in its data; the JS draws it the same way in every place the chat appears: a chat client, the agent playground, Observation, AI Fusion Studio and your own web application.

This article explains how to give an agent widgets, how to build your own, and how to end every answer with suggested follow-up questions.



## Giving an Agent Widgets

List the widgets the agent may show under `widget:` in its `agent.yaml`:

```yaml
widget: [table, bar, kpi, profile-card]
```

In AI Fusion Studio, pick them in the **Widgets** card of the [Agent Editor](/articles/AI_fusion/03_studio/02_agent_editor.md#widgets).

Each name is a widget skill, `widget-<name>.md`. A name is looked up in the agent's own folder, then its parent agent's, then the Data Product's `AI/Skills/` folder, and then the shared `SharedObjects/AI/Skills/` folder. So a project widget with the same name as a built-in widget replaces it.

<table>
<tbody>
<tr>
<td width="300pxl"><strong>Value</strong></td>
<td><strong>Meaning</strong></td>
</tr>
<tr>
<td><code>widget: [table, bar, kpi]</code></td>
<td>The agent may show these widgets. The list is strict: an unknown or invalid widget fails the run, with a message that names the agent and the widget.</td>
</tr>
<tr>
<td><code>widget: table</code></td>
<td>A single widget.</td>
</tr>
<tr>
<td><code>widget: false</code> (or <code>disabled</code>, <code>off</code>, <code>no</code>, <code>none</code>, or no key)</td>
<td>No widgets.</td>
</tr>
<tr>
<td><code>widget: true</code> (or <code>enabled</code>)</td>
<td><strong>Deprecated.</strong> The eight widgets of earlier versions: <code>table</code>, <code>area</code>, <code>bar</code>, <code>stackedbar</code>, <code>line</code>, <code>pie</code>, <code>link</code> and <code>simplelink</code>. A warning is logged. Replace it with a list.</td>
</tr>
</tbody>
</table>

When the agent has widgets, AI Fusion adds the widget tools and lists the widgets in the agent's prompt, under **Available Widgets**, with one line per widget. Do not add the widget tools to `tools:`.

From AI Fusion 3.1.1, `widgets_enabled: false` turns the agent's widgets off without removing the list, so you can turn them back on as they were. The agent then shows no widgets, and is told not to draw charts as text.

A sub-agent has its own `widget:` list; it does not inherit its parent's. Its widgets are shown to the user directly, so a sub-agent with widgets also follows the turn's `constraints`.



## Built-in Widgets

These widgets are available to every Data Product:

<table>
<tbody>
<tr>
<td width="140pxl"><strong>Widget</strong></td>
<td><strong>Shows</strong></td>
</tr>
<tr><td><code>table</code></td><td>Records the user scans row by row (up to 100 rows).</td></tr>
<tr><td><code>bar</code></td><td>A number across categories (up to 60 rows), vertical or horizontal.</td></tr>
<tr><td><code>line</code></td><td>A measure over time or another ordered sequence (up to 120 rows).</td></tr>
<tr><td><code>area</code></td><td>A volume or level over time (up to 120 rows).</td></tr>
<tr><td><code>stackedbar</code></td><td>Two or more measures stacked per category (up to 60 rows).</td></tr>
<tr><td><code>pie</code></td><td>Each category's share of a whole (up to 30 slices).</td></tr>
<tr><td><code>kpi</code></td><td>One to six headline numbers.</td></tr>
<tr><td><code>link</code></td><td>A short list of links (up to 20).</td></tr>
<tr><td><code>simplelink</code></td><td>One link.</td></tr>
<tr><td><code>followups</code></td><td>Two to four follow-up questions as clickable chips. See <a href="#follow-up-questions-after-every-answer">Follow-up Questions</a>.</td></tr>
</tbody>
</table>



## How the Agent Shows a Widget

The agent works with three tools, which are added automatically:

<table>
<tbody>
<tr>
<td width="220pxl"><strong>Tool</strong></td>
<td><strong>What it does</strong></td>
</tr>
<tr>
<td><code>show_widget(widget, data, title)</code></td>
<td>Shows a widget. The data is checked against the widget's schema before it is shown. If it doesn't match, the agent gets the list of problems (for example <code>/accounts/0/last4: must be at most 4 characters</code>) and corrects the data, so a broken widget never reaches the user.</td>
</tr>
<tr>
<td><code>load_skill("widget-&lt;name&gt;")</code></td>
<td>Reads a widget's guidance and its data schema, before the agent fills it in.</td>
</tr>
<tr>
<td><code>load_widget_data(widget_id)</code></td>
<td>Reads back the data of a widget shown earlier in the chat, so that a question such as "what was the biggest slice in the pie chart?" is answered from the widget's data.</td>
</tr>
</tbody>
</table>

Every widget the agent shows is stored with the conversation. A chat reopened in AI Fusion Studio, or reviewed in [Observation](/articles/AI_fusion/05_observation/02_conversation_review.md), shows its widgets again.

The client receives each widget as a `widget` event that carries the widget's name, title and data. See [Invoking Agents](/articles/AI_fusion/02_agents/09_invoking_agents.md).



## Building Your Own Widget

A widget has two files:

- **The skill**, `widget-<name>.md`: what the widget is for, and the schema of the data the agent sends.
- **The JS file**, `<Data Product>/web/chat_custom/widgets/<name>.js`: how the widget is drawn, and sample data for the previews.

The easiest way to create both is **New Widget...** in AI Fusion Studio. See [Widgets and Client Designer](/articles/AI_fusion/03_studio/05_widgets_and_client_designer.md).

### The Skill

```markdown
---
kind: widget
description: Loan offer — the amount and terms of a loan the customer can take
schema:
  type: object
  required: [title, amount]
  properties:
    title: {type: string}
    amount: {type: number, description: Loan amount in the account's currency}
    currency: {type: string, description: ISO 4217 code}
---
Show this widget when the customer asks how much they can borrow.
Take the amount from the getLoanOffer tool. Never round it.
```

- The file name gives the widget its name: `widget-loan-offer.md` is the widget `loan-offer`.
- `kind: widget`, a one-line `description` and a `schema` are required. The description is shown to the agent and in the Studio widget picker.
- `schema` is a JSON Schema for the widget's data, with the root `type: object`. Supported keywords: `type`, `properties`, `required`, `items`, `enum`, `additionalProperties`, `minItems`, `maxItems`, `minLength`, `maxLength`, `minimum` and `maximum`, plus `description`, `title`, `format`, `examples` and `default`, which are not checked. Other keywords are not supported.
- The body tells the agent when to use the widget and where each field comes from.

Where to put the skill:

- In the agent's `Skills/` folder, for a widget that only this agent uses.
- In the Data Product's `AI/Skills/` folder, for a widget every agent of the Data Product may list.
- In `SharedObjects/AI/Skills/`, for a widget every Data Product may use.

### The JS File

```js
// Sample data for the previews in Studio. The chat never uses it.
export const example = { title: 'Personal loan', amount: 25000, currency: 'EUR' };

// Draws the widget's data into el.
export default function (el, data, ctx) {
  el.append(ctx.html`
    <div class="offer">
      <strong>${data.title}</strong>
      <span>${ctx.format(data.amount, 'currency', { currency: data.currency })}</span>
      <button type="button" data-send="I'd like this loan">Apply</button>
    </div>`);
}

// Optional: the widget's own CSS, applied only to this widget.
export const css = `.offer { border: 1px solid var(--aic-border); border-radius: 12px; padding: 12px; }`;
```

- Draw only the fields the data has: a field the schema does not require may be missing.
- `ctx.html` builds HTML safely: every value is inserted as text, so data can never become markup. Never put data into `innerHTML`.
- `data-send="text"` on an element sends that text as the user's next message when it is clicked.
- `ctx.format` formats `number`, `currency`, `percent` (a fraction, so 0.25 shows as 25%) and `date` values in the chat's language.
- `ctx.renderBlocks(el, layout, data)` draws the standard building blocks inside your widget: `card`, `stack`, `fields`, `table`, `chart`, `kpi`, `badge`, `list`, `chips`, `link` and `text`. The built-in widgets are written with them.
- Use the chat's `--aic-*` CSS variables for colors and fonts, so the widget follows each chat client's look and dark mode.

All Data Products' web folders are deployed to one place, so a widget name can have its JS file in one Data Product only. Studio's **New Widget...** checks this.

Deploy the Data Product (for the skill) and its web files (for the JS) for the chat to use them. Then add the widget to the agent's `widget:` list.



## Follow-up Questions After Every Answer

`followups: true` ends every answer with two to four suggested next questions, shown as chips under the answer. When the user clicks one, it is sent as the next message.

```yaml
followups: true

# or:
followups:
  skill: bank-followups     # optional: your own widget for the wording and look (default: followups)
  interface: haiku          # optional: a cheaper LLM interface for the questions
```

In AI Fusion Studio, set it in the **Follow-up chips** card of the Agent Editor.

- The questions are written by one short LLM call after the answer is final. It is recorded in the chat's usage with the kind `followups`.
- To change how the questions are written, copy the `widget-followups.md` skill to your Data Product's `AI/Skills/` folder and edit it.
- Follow-up questions are shown only for top-level agents. They are not shown when the turn ends with a question to the user, fails or is stopped.
- If the questions cannot be made, the answer is shown without them; the turn never fails because of them.
- Follow-up questions are not stored with the conversation, so they are not shown when a chat is reopened.



## Upgrading from AI Fusion 3.0

- Replace `widget: true` (or `widget: enabled`) with a list, for example `widget: [table, bar, line, pie]`.
- The `build_widget` tool and the widget sub-agent are removed. If an agent's prompt mentions `build_widget`, change it to say that the agent can show one of its widgets.
- A widget skill must not have `layout:` or `clientRenderer:`, and its data schema is under `schema:` (it was `data:`). Every widget needs its JS file; without it, the chat shows a small box with the raw data.
- Conversations stored before the upgrade still show their widgets.



**Next article:** [Chat Clients](/articles/AI_fusion/02_agents/13_chat_clients.md)
