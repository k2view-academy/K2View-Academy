# Working with the Chat History

### Overview

The Dataplease Assistant keeps the history of each conversation with the Dataplease AI Agent as a chat.

Use the chat history to find a previous conversation. You can continue the conversation, or use the data that the agent generated in that session again. You do not have to generate the data again.

### Opening the Chat History

To open the chat history, click the **Chat history** icon in the header of the Dataplease Assistant panel.

The header of the panel also includes:

* **New chat** - Starts a new chat.
* **Expand** - Makes the panel larger.

### Chat Details

The chat history shows the pinned chats at the top. These are the chats that the user pinned. The **PINNED CHATS** group shows only when one or more chats are pinned. Below this group, all the other chats show, sorted by their creation date in descending order.

Each chat in the list shows this data:

* The chat name with a generation status icon. The icon shows if the agent generated data in the chat:
  * **Blue icon** - Data was generated in the chat.
  * **Grey icon** - Data was not generated in the chat.
* Below the chat name, the interface name and the schema name of the session show. This data gives context and helps the user find the necessary session.
* **Time stamp** - The date and the time of the chat. For a chat of the current day, only the time shows. For a chat of a previous day, the date and the time show, for example *26 Nov, 14:24*.

To open a chat, click it. The Assistant panel loads the previous conversation. The step that the Dataplease App opens depends on the session:

* If data was generated in the session, the Dataplease App opens the **Preview generated data** step. Refer to [Reviewing the Generated Data](/articles/Dataplease/dataplease_app/06_data_preview.md).
* If no data was generated, the Dataplease App opens the **Select your datasets** step. Refer to [Choosing the Datasets for Generation](/articles/Dataplease/dataplease_app/04_selecting_the_datasets.md).

<img src="../images/chat_history_list.jpg" style="zoom:100%;" />

### Searching the Chats

To find a chat, type text in the **Search chats** box. The list shows only the chats that contain this text in the chat name, the interface name or the schema name.

### Hover Actions

When the user moves the pointer over a chat, two icons replace the time stamp on the right side of the chat:

* **Rename** (pencil) - Changes the chat name.
* **Pin** / **Unpin** - Moves the chat to the **PINNED CHATS** group, or back to the list.

#### Renaming a Chat

The Dataplease AI Agent gives the initial name to the chat automatically during the session. To change the name:

1. Click the **Rename** icon. The chat name changes to a text field.
2. Type the new name and do one of these steps:
   * To save the name, press **Enter** or click outside the name text box.
   * To cancel the change, press **Esc**.

The chat name cannot be empty.

#### Pinning / Unpinning a Chat

Pin a chat to keep it at the top of the chat history. To pin a chat, click the **Pin** icon. The chat moves to the **PINNED CHATS** group.

To unpin a chat, move the pointer over the chat in the **PINNED CHATS** group and click the **Unpin** icon. The chat moves back to the list, in time order.
