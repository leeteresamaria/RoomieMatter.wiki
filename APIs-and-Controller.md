# Firebase Backend Functions
RoomieMatter's backend is built with Firebase Functions. Firebase functions can only be called from an app registered with Firebase because every Firebase function expects a Firebase authentication token (different than a Google oAuth token). 

These functions fall into one of the following categories:
- [Chat API](https://github.com/leeteresamaria/RoomieMatter/wiki/APIs-and-Controller#chat-api) (includes interactions with OpenAI API) ([source code](https://github.com/leeteresamaria/RoomieMatter/blob/f3e71b3203c7f28b767173bfc7f4fae5533e8f2c/Server/functions/chat.js))
- Calendar API (includes interactions with Google Calendar API) ([source code](https://github.com/leeteresamaria/RoomieMatter/blob/f3e71b3203c7f28b767173bfc7f4fae5533e8f2c/Server/functions/calendar.js))
- Room API ([source code](https://github.com/leeteresamaria/RoomieMatter/blob/f3e71b3203c7f28b767173bfc7f4fae5533e8f2c/Server/functions/rooms.js))
- Status API ([source code](https://github.com/leeteresamaria/RoomieMatter/blob/f3e71b3203c7f28b767173bfc7f4fae5533e8f2c/Server/functions/status.js))

## Chat API
The Chat API is responsible for handling what happens after the user sends a chat or gets the chat history
- [Send Chat](https://github.com/leeteresamaria/RoomieMatter/wiki/APIs-and-Controller#send-chat) ([source code](https://github.com/leeteresamaria/RoomieMatter/blob/a5782fb84b3cfe28f9cfd8844e4991d01248258e/Server/functions/chat.js#L717-L924)
- [Get Chats](https://github.com/leeteresamaria/RoomieMatter/wiki/APIs-and-Controller#get-chats) ([source code](https://github.com/leeteresamaria/RoomieMatter/blob/a5782fb84b3cfe28f9cfd8844e4991d01248258e/Server/functions/chat.js#L926-L1036))

### Send Chat
Function Identifier: `sendChat`

The Send Chat Firebase function is called when a user sends a chat. It has the following logical structure:
1. Insert the user's chat into Firestore
2. If the user's chat does NOT contain @housekeeper, this function exits. Otherwise, it calls OpenAI API with the user's message and a list of functions that can be triggered by the user via GPT. The functions that can be called are defined [here](https://github.com/leeteresamaria/RoomieMatter/blob/f3e71b3203c7f28b767173bfc7f4fae5533e8f2c/Server/functions/chat.js#L55-L662). They contain information about how GPT should respond and what action to trigger upon that response.
3. Parse OpenAI's response and store it in Firestore. It will tell us what function its calling (or no function) with some parameters. 
4. Trigger the appropriate function (or trigger no function) and store the result in Firestore.
5. If no function was called, exit. Otherwise, send the result to OpenAI API again to summarize it. Insert that response into Firestore as a chat.

#### Request Parameters
| Key        | Type   | Description      | Required? |
| ------------------ | ------ | ---------------- | ----- |
| `userId` | Firebase Document Id | The userId of the sender | Required |
| `roomId` |  Firebase Document Id | The room the user is sending a message to | Required |
| `content` |  String | The content of the message | Required |
| `token` |  Google oAuth token | Used to trigger Google Calendar API | Required |

#### Returns
An object stating whether the operation was successful or not with an error or success code.

Example success response: `{success: true, message: "NO_GPT_CALL"}`

| Success Code             | Description            |
| ----------------- | ---------------------- |
| `NO_GPT_CALL`     | The chat didn't contain @housekeeper, so it was just inserted                |
| `GPT_CALL_NO_FUNCTION` | The chat contained @housekeeper, so it called the OpenAI API, but no function call was detected   |
| `GPT_CALL_FUNCTION` | The chat contained @housekeeper, so it called the OpenAI API, detected a function call, and executed the function |  

#### Example
As stated previously, Firebase functions must be called from a registered app. 

The [ChatStore.swift](https://github.com/leeteresamaria/RoomieMatter/blob/a5782fb84b3cfe28f9cfd8844e4991d01248258e/Client/RoomieMatter/Sources/Screens/Chat/ChatStore.swift) file contains a few examples of using this function.

### Get Chats
Function Identifier: `getChats`

The Get Chats Firebase function is used to get a well-formatted chat history from the room. It filters out _function chats_, orders the history as expected, and implements pagination.
> **Function Chats**: Each chat in the Firestore database is assigned a role. There are five roles listed below:
> | Chat Role   | Displayed To User? | Description |
> | ----------  | ----------- | ----------- |
> | `roommate`  | Displayed | Assigned to chats from users that did _not_ invoke the Housekeeper |
> | `user`      | Displayed | Assigned to chats from users that _did_ invoke the Housekeeper |
> | `assistant` | Displayed | Assigned to plain chats (not function calls) that the Housekeeper created | 
> | `assistant-function` | Hidden | Assigned to responses from the Housekeeper that invoked a function |
> | `function` | Hidden | Assigned to responses from a invoked function that are passed to the Housekeeper | 
>
> In order to be compatible with the OpenAI API, chats with the role assistant-function or function are kept in the database, only to be used to format the context that is sent to OpenAI.

#### Request Parameters
| Key        | Type   | Description      | Required? |
| ------------------ | ------ | ---------------- | ----- |
| `roomId` |  Firebase Document Id | The room to get the chat history for | Required |
| `maxTimestamp` |  Date | Used for pagination. The function gets a maximum of 20 chats that are older than this time | Required |
| `minTimestamp` |  Date | Used for pagination. The function gets all chats that are newer than this time | Required |

#### Returns 
An object of the following form:
| Key | Type | Description |
| --- | ---- | ----------- |
| `olderHistory` | [Chat] | The (maximum of) 20 chats before the maxTimestamp |
| `newerHistory` | [Chat] | All chats after the minTimestamp |

A **Chat** consists of the following:
| Key | Type | Description |
| --- | ---- | ----------- |
| `content` | String | The content of the chat |
| `createdAt` | Date | The time the chat was sent |
| `role` | Enum | The role of the chat. Always one of ["roommate", "user", "assistant"] |
| `id` | Firebase Document Id | The Id of the chat |
| `userId` | Firebase Document Id | The Id of the sender (null if role is assistant) |
| `displayName` | String | The display name of the sender (null if role is assistant) | 
| `profilePicture` | URL | A link to the sender's profile picture (or a link to a Block M if the role is assistant) |

#### Example
The [ChatStore.swift](https://github.com/leeteresamaria/RoomieMatter/blob/a5782fb84b3cfe28f9cfd8844e4991d01248258e/Client/RoomieMatter/Sources/Screens/Chat/ChatStore.swift) file contains a few examples of using this function.

## Calendar API 
The Calendar API is how RoomieMatter communicates with the Google Calendar API. Functions in this API are called by both the client (in the case of a manual invocation of a Google Calendar function) or by the server (in the case that GPT decides to call a Google Calendar function)

There are two main ways that RoomieMatter uses Google Calendar: Chores and Events. Below are their corresponding Firebase functions.

**Chores**
- Get Chore ([source code](https://github.com/leeteresamaria/RoomieMatter/blob/a5782fb84b3cfe28f9cfd8844e4991d01248258e/Server/functions/calendar.js#L514-L535))
- Get Chores ([source code](https://github.com/leeteresamaria/RoomieMatter/blob/a5782fb84b3cfe28f9cfd8844e4991d01248258e/Server/functions/calendar.js#L545-L618))
- Add Chore ([source code](https://github.com/leeteresamaria/RoomieMatter/blob/a5782fb84b3cfe28f9cfd8844e4991d01248258e/Server/functions/calendar.js#L631-L711))
- Edit Chore ([source code](https://github.com/leeteresamaria/RoomieMatter/blob/a5782fb84b3cfe28f9cfd8844e4991d01248258e/Server/functions/calendar.js#L722-L801))
- Complete Chore ([source code](https://github.com/leeteresamaria/RoomieMatter/blob/a5782fb84b3cfe28f9cfd8844e4991d01248258e/Server/functions/calendar.js#L810-L870))
- Delete Chore ([source code](https://github.com/leeteresamaria/RoomieMatter/blob/a5782fb84b3cfe28f9cfd8844e4991d01248258e/Server/functions/calendar.js#L877-L912))

**Events**
- Get Events ([source code](https://github.com/leeteresamaria/RoomieMatter/blob/a5782fb84b3cfe28f9cfd8844e4991d01248258e/Server/functions/calendar.js#L922-L961))
- Add Event ([source code](https://github.com/leeteresamaria/RoomieMatter/blob/a5782fb84b3cfe28f9cfd8844e4991d01248258e/Server/functions/calendar.js#L971-L1029))
- Edit Event ([source code](https://github.com/leeteresamaria/RoomieMatter/blob/a5782fb84b3cfe28f9cfd8844e4991d01248258e/Server/functions/calendar.js#L1039-L1115))
- Delete Event ([source code](https://github.com/leeteresamaria/RoomieMatter/blob/a5782fb84b3cfe28f9cfd8844e4991d01248258e/Server/functions/calendar.js#L1122-L1143))

### Get Chore 
#### Request Parameters
| Key        | Type   | Description      | Required? |
| ---------- | ------ | ---------------- | --------- |
| token | Google oAuth Token | Used to trigger the Google Calendar API | Required | 
