# Chat Clients

From AI Fusion 3.1.0, one chat serves every customer, and a **chat client** gives it each customer's look and wording: colors and fonts, logo and avatars, texts in any language (including right-to-left), which features are shown, and how widgets look. A client is a folder of configuration files, so a new client needs no code.

The chat runs at `/static/chat/index.html` on the Fabric server. It can be opened as a page or embedded in a customer's site in an iframe.

Design and preview a client in AI Fusion Studio with the **Client Designer**. See [Widgets and Client Designer](/articles/AI_fusion/03_studio/05_widgets_and_client_designer.md).



## The Client Folder

A client is a folder under a Data Product's web folder, `<Data Product>/web/chat_custom/clients/<client>/`:

<table>
<tbody>
<tr>
<td width="200pxl"><strong>File</strong></td>
<td><strong>Holds</strong></td>
</tr>
<tr>
<td><code>ui.jsonc</code></td>
<td>Behavior: the layout, text direction, light or dark theme, which features are shown (thinking, tool calls, feedback, copy, retry and more), and the assets. JSON with comments. Keys you leave out keep the default.</td>
</tr>
<tr>
<td><code>theme.css</code></td>
<td>The look: colors, fonts, sizes, corners and shadows, through the chat's <code>--aic-*</code> CSS variables, and any other CSS rule, including rules for widgets.</td>
</tr>
<tr>
<td><code>translations.json</code></td>
<td>Every text the chat shows, by key: the assistant's name, the greeting, the message box hint, the buttons and labels. Keys you leave out keep the chat's own text.</td>
</tr>
<tr>
<td><code>assets/</code></td>
<td>The logo, avatars and icons.</td>
</tr>
<tr>
<td><code>widgets/&lt;name&gt;.js</code></td>
<td>Optional: this client's own way of drawing a widget, used instead of the widget's own JS file.</td>
</tr>
</tbody>
</table>

Clients are registered in `aifusion/web/chatClients.json`. AI Fusion Studio's **New Client...** creates the folder and registers it.

All the words the chat shows are texts in `translations.json`; `ui.jsonc` holds behavior only. In a text or a setting, `{key}` shows another text by its key, so a label follows the client's language.



## Choosing the Client and the Agent

The client is chosen in this order:

1. `?client=<name>` on the chat URL.
2. `"client"` on the chat's entry in `k2_ws/web/apps.json`.
3. The app ID.

The client only sets the look. The agent that answers is set separately:

- `?agent=<name>&lu=<Data Product>` picks the agent.
- `?in.<input>=<value>` gives the agent's inputs, for example `?in.customerId=42947`. If a required input is missing, the chat asks for it in a small form before the conversation starts.

For example:

```
https://<fabric-host>/static/chat/index.html?client=libi&agent=banking&lu=customer_bank&in.customerId=42947
```

**Opening with the agent's answer.** With `opening` in `ui.jsonc`, the chat sends a request the user doesn't see when a conversation starts, for example `"Show the profile card of {{customerId}}."`, and the agent's answer, text or a widget, replaces the greeting. A message the user doesn't see is never used as the chat's name.



## Keeping the Conversation

From AI Fusion 3.1.1, the chat keeps each customer's conversation with an agent in the browser for 8 hours after its last use:

- Reopening the page, or switching back to the same customer, brings the conversation back with its widgets and feedback.
- Tabs open on the same chat stay in step: an answer in one tab appears in the others, and when a new conversation is started in one, the others follow it.

This is on by default. To turn it off, for example for shared computers, set it in the client's `ui.jsonc`:

```json
"features": { "persistSession": false }
```

Only `ui.jsonc` decides this. The `?persistSession=off` URL parameter of earlier versions is removed.

**New conversation button.** Set `features.newConversationButton` to `true` to show a small **+** button in the chat's top corner that starts a new conversation with the same customer. Use it when the chat is embedded without its header. It is off by default.



## Embedding the Chat in a Site

Embed the chat in an iframe, with the embedded layout:

```html
<iframe src="https://<fabric-host>/static/chat/index.html?client=libi&agent=banking&lu=customer_bank&layout=embedded"></iframe>
```

In the embedded layout, the chat fills its frame and draws its own header.

The host page can control the chat:

- On the same origin, through `iframe.contentWindow.AIChat`.
- From any origin, through `postMessage`. List the host's origin in `api.allowedOrigins` in the client's `ui.jsonc` first.

<table>
<tbody>
<tr>
<td width="220pxl"><strong>Method</strong></td>
<td><strong>What it does</strong></td>
</tr>
<tr><td><code>init(options)</code></td><td>Sets the configuration, context, widgets and suggestions at start.</td></tr>
<tr><td><code>setContext(context)</code></td><td>Sets the agent's inputs (<code>initParams</code>) and other context values. A changed input starts a new chat.</td></tr>
<tr><td><code>sendMessage(text, options)</code></td><td>Sends a message. With <code>{ hidden: true }</code>, the user sees only the answer.</td></tr>
<tr><td><code>injectWidget(frame, options)</code></td><td>Shows a widget, at the end of the chat, under a reply, or pinned under the header.</td></tr>
<tr><td><code>setMessageHook(fn)</code></td><td>Adds context to each message before it is sent (same origin only). See <a href="#adding-context-to-every-message">Adding Context to Every Message</a>. AI Fusion 3.1.1.</td></tr>
<tr><td><code>setSuggestions(items)</code></td><td>Shows suggestion chips.</td></tr>
<tr><td><code>updateConfig(config)</code>, <code>reset()</code>, <code>getState()</code></td><td>Changes the configuration, starts over, or reads the chat's state.</td></tr>
</tbody>
</table>

The chat sends events to the host page, such as `ready`, `message:done`, `widget:rendered`, `action` and `error`. With `links.target: "host_event"` in `ui.jsonc`, a click on a widget link is not opened; the host page gets an `action` event with the link instead. The header's handoff button (`handoff` in `ui.jsonc`) also sends an `action` event, for the host page to route the user to a person.

### Adding Context to Every Message

From AI Fusion 3.1.1, the chat can add text the user didn't type to every message, such as the page they are on, the product they are looking at or their language. The agent gets the added text; the user sees only what they typed.

<table>
<tbody>
<tr>
<td width="260pxl"><strong>To add</strong></td>
<td><strong>Use</strong></td>
</tr>
<tr>
<td>The same text for one client</td>
<td><code>"message": { "prefix": "...", "suffix": "..." }</code> in the client's <code>ui.jsonc</code></td>
</tr>
<tr>
<td>Text that changes as the user moves around the host page</td>
<td><code>updateConfig({ message: { prefix: "[User is on page: /accounts]" } })</code>, directly or through <code>postMessage</code></td>
</tr>
<tr>
<td>Text worked out for each message (same origin only)</td>
<td><code>AIChat.setMessageHook(fn)</code>, where <code>fn</code> returns <code>{ prefix, suffix }</code></td>
</tr>
</tbody>
</table>

For example:

```js
iframe.contentWindow.AIChat.setMessageHook(({ text, hidden }) =>
  hidden ? null : { prefix: `[User is on page: ${location.pathname}]` });
```

If the function fails or takes more than 5 seconds, the message is sent without its text.

The added text is part of the message on the server: it appears in the trace and counts toward tokens. It is set in the browser, where a user can change it, so never use it for anything that must be trusted, such as identity or permissions.

**Client Preview.** The Client Preview page of the AI Data Fusion app shows the chat as a customer's site embeds it. Pick the agent, its client and the panel's width, fill in the agent's inputs, and use **Copy embed URL** for the iframe's `src`.



## How Widgets Look in a Client

Widgets are defined on the server (see [Widgets](/articles/AI_fusion/02_agents/12_widgets.md)). A client can only change how they look:

- **CSS.** The client's `theme.css` can restyle any widget. Every widget sits in an element with `data-widget-type="<name>"`, so a rule can apply to one widget only. Widgets also follow the chat's colors and four widget colors: `--aic-widget-critical`, `--aic-widget-warning`, `--aic-widget-success` and `--aic-widget-info`.
- **Its own JS.** A `widgets/<name>.js` file in the client folder draws that widget the client's own way.
- **Switches.** `features.widgets` in `ui.jsonc` shows or hides widgets, and makes charts and tables foldable.

**Adding widgets after a reply.** `hooks.afterMessage` in `ui.jsonc` names a Fabric web service that the chat calls after every reply, with the chat ID, message ID, answer and customer ID. The widgets the web service returns are shown under that reply.



## Chat History

A page that hosts the chat can add a chat history panel: the user's chats with the agent, pinned chats first and the rest by date, with search. Options let users pin and unpin a chat, rename it, start a new chat, and see the chat's [insight tags](/articles/AI_fusion/02_agents/09_invoking_agents.md#chats-of-the-current-user) under its name. Picking a chat loads it into the chat.



## Upgrading Clients from AI Fusion 3.0

- `widgets.json` in the client folder is no longer read. Create each widget as a widget skill on the server, and, to draw it the client's own way, add `widgets/<name>.js` to the client folder.
- Widget CSS uses the widget classes and the `--aic-widget-*` colors. Rewrite rules that targeted the old card classes.
- The header title and subtitle, the welcome text and the message box hint are texts now. Move them from `ui.jsonc` to `translations.json`. Starter questions are removed: have the agent show a widget instead.
- Widget buttons only send a message or open a link.



**Next article:** [AI Fusion Studio Overview](/articles/AI_fusion/03_studio/01_studio_overview.md)
