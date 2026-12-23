# Working with the Chat History

### Overview

The Dataplease Assistant keeps the history of each conversation with the Dataplease AI Agent as a chat.

Use the chat history to find a previous conversation. You can continue the conversation, or use the data that the agent generated in that session again without re-generating the data.

### Using Chat History

#### Opening the Chat History

To open the chat history, click the **Chat history** icon in the header of the Dataplease Assistant panel. The header of the panel also includes a **New chat** icon to start a new chat.

#### Searching the Chats

To find a chat in the list, type text in the **Search chats** box. The list shows only the chats that contain this text in the chat name, the interface name or the schema name.

#### Loading Chat Details

The list of chats are displayed  sorted by their creation date in descending order. When one or more chats are pinned, the pinned chats are displayed at the top of the list. 

Each chat in the list shows the following:

* The chat name with a generation status icon. The icon shows if the agent generated data in the chat:
  * **Blue icon** - Data was generated in the chat.
  * **Grey icon** - Data was not generated in the chat.
* Below the chat name, the interface name and the schema name of the session show. This data gives context and helps the user find the necessary session.
* **Time stamp** - The date and the time of the chat. For a chat of the current day, only the time shows. For a chat of a previous day, the date shows.

To open a chat, click it. The Assistant panel loads the previous conversation. The step that the Dataplease App opens depends on the session:

* If data was generated in the session, the Dataplease App opens the **Preview generated data** step. Refer to [Reviewing the Generated Data](/articles/Dataplease/dataplease_app/06_data_preview.md).
* If no data was generated, the Dataplease App opens the **Select your datasets** step. Refer to [Choosing the Datasets for Generation](/articles/Dataplease/dataplease_app/04_selecting_the_datasets.md).

<img src="../images/chat_history_list.jpg" style="zoom:100%;" />

### Hover Actions

When the user moves the pointer over a chat, two icons appear above the chat title:

* **Rename** (pencil) - to update the chat name. 
  * Click the icon to start.
  * Edit the name and press *Enter* to apply your change or *Esc* to cancel it.
* **Pin** - to move the chat to the **PINNED CHATS** group. 
  * Click the icon to pin the chat. Then the pinned chat is moved to the top of the list, to the PINNED CHATS group.
  * When the chat is already in the PINNED CHATS group, click the **Unpin** icon to move it back to the list, in time order.
