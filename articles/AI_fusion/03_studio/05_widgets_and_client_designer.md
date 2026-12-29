# Widgets and Client Designer

From AI Fusion Studio 3.1.0, you create an agent's widgets, preview them while you edit them, and design the chat clients your customers see, all inside Studio. Studio works on the project's files directly, so nothing needs to be downloaded or copied.

For what widgets and chat clients are, see [Widgets and Follow-up Questions](/articles/AI_fusion/02_agents/12_widgets.md) and [Chat Clients](/articles/AI_fusion/02_agents/13_chat_clients.md).



## Creating a Widget

1. In the AI Explorer, right-click the agent and select **New Widget...**, then type a name, for example `loan-offer`. You can also start from the Data Product, or its `AI/Skills` folder for a widget every agent of the Data Product may use.
2. Studio creates:
   - the skill `widget-loan-offer.md`, with a commented template: its description, its data schema and when the agent should use it;
   - the JS file `<Data Product>/web/chat_custom/widgets/loan-offer.js`, with a template that draws the widget and sample data (`example`);
   - `loan-offer` in the agent's widget list.
3. Edit the skill and the JS file. The Widget Preview opens beside them.
4. Deploy the Data Product and its web files.

Choose **Shared: all agents** to put the skill in Shared Objects, for every Data Product. You then pick the Data Product that holds its JS file, and add the widget to each agent yourself.

A widget name can have its JS file in one Data Product only, so Studio refuses a name that another Data Product already uses.

From AI Fusion Studio 3.1.1, you can also ask Studio AI to create, change or restyle a widget, with the `chat-widget-builder` skill. See [AI-Assisted Agent Development](/articles/AI_fusion/03_studio/04_ai_assisted_development.md).



## Widget Preview

Opening a widget's skill opens the **Widget Preview** beside it. On a widget's JS file, right-click and select **Preview Widget**. The preview draws the widget with the `example` data of its JS file, and is redrawn as you type. Edit `example` to change what the preview shows. A load or drawing error is shown in the preview.

The preview's toolbar sets:

- the chat client whose look the widget is drawn in;
- the width: phone, side panel or wide;
- dark mode and right-to-left.

These settings are for the preview only and are not saved. **Edit Schema** and **Edit Code** open the widget's skill and JS file, and **Copy sample data** copies the widget's data.

The AI Explorer follows the file you're editing, so the widget's skill is selected in the tree.

![Widget Preview of the profile-card widget beside its skill](images/s05_widget_preview.png)



## Client Designer

The Client Designer edits a chat client with a live preview of the chat beside it. Open it with **Open Client Designer**, or by opening a client's `ui.jsonc` file. To edit `ui.jsonc` as text, use **Open With... › Text Editor**.

Chat clients are listed in the AI Explorer. Right-click to create one with **New Client...**, or to **Duplicate...** or **Delete** one. A new client starts with only its assistant's name and greeting; everything else comes from the chat's defaults until you change it. The client is registered so that the chat can find it.

The designer has three tabs, saved together:

<table>
<tbody>
<tr>
<td width="120pxl"><strong>Tab</strong></td>
<td><strong>What you set</strong></td>
</tr>
<tr>
<td><strong>Settings</strong></td>
<td>Switches for the common settings in <code>ui.jsonc</code>: the layout, theme and direction, which parts of the answer are shown, feedback, copy, retry, the conversation's opening request and more. Each switch has a tooltip, and switches that depend on another are locked until it is on. A change rewrites only that setting and keeps the file's comments.</td>
</tr>
<tr>
<td><strong>Texts</strong></td>
<td>Every text the chat shows, by key, saved in the client's <code>translations.json</code>. Type a text to set it for the client, or clear it (↺) to go back to the chat's own text, shown greyed. Type <code>{key}</code> to show another text; the box shows what the chat will display.</td>
</tr>
<tr>
<td><strong>Widgets</strong></td>
<td>The widgets of the client's agents (<strong>Widgets of</strong>), or of the whole project (<strong>Show all available</strong>), grouped into built-in, Data Product and chat elements. Pick one to see it in the preview, drawn in the client's look. <strong>Edit style</strong> adds starter CSS for that widget to the client's <code>theme.css</code>.</td>
</tr>
</tbody>
</table>

![Client Designer, Settings tab](images/s05_client_designer_settings.png)

![Client Designer, Texts tab](images/s05_client_designer_texts.png)

![Client Designer, Widgets tab with a widget selected](images/s05_client_designer_widgets.png)

**Edit theme.css** opens the client's stylesheet, and the preview follows as you type. The look is plain CSS, through the chat's `--aic-*` variables and any other rule.

Deploy the Data Product's web files for the chat to use the client. To see it embedded in a site, use the Client Preview page of the AI Data Fusion app. See [Embedding the Chat in a Site](/articles/AI_fusion/02_agents/13_chat_clients.md#embedding-the-chat-in-a-site).



**Next article:** [Evaluation in Studio](/articles/AI_fusion/04_evaluation/README.md)
