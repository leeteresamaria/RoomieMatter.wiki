# Firebase Backend Functions
RoomieMatter's backend is built with Firebase Functions. Firebase functions can only be called from an app registered with Firebase because every Firebase function expects a Firebase authentication token (different than a Google oAuth token). 

These functions fall into one of the following categories:
- [Chat API](https://github.com/leeteresamaria/RoomieMatter/wiki/_new#chat-api) (includes interactions with OpenAI API) ([source code](https://github.com/leeteresamaria/RoomieMatter/blob/f3e71b3203c7f28b767173bfc7f4fae5533e8f2c/Server/functions/chat.js))
- Calendar API (includes interactions with Google Calendar API) ([source code](https://github.com/leeteresamaria/RoomieMatter/blob/f3e71b3203c7f28b767173bfc7f4fae5533e8f2c/Server/functions/calendar.js))
- Room API ([source code](https://github.com/leeteresamaria/RoomieMatter/blob/f3e71b3203c7f28b767173bfc7f4fae5533e8f2c/Server/functions/rooms.js))
- Status API ([source code](https://github.com/leeteresamaria/RoomieMatter/blob/f3e71b3203c7f28b767173bfc7f4fae5533e8f2c/Server/functions/status.js))

## Chat API
The Chat API is responsible for handling what happens after the user sends a chat or gets the chat history
- Send Chat ([source code](https://github.com/AlexMaskeny/RoomieMatter/blob/b8c5986f33beeeb7ca176cf653651f03121e94a9/Server/functions/chat.js#L717-L924))
- Get Chats ([source code](https://github.com/AlexMaskeny/RoomieMatter/blob/b8c5986f33beeeb7ca176cf653651f03121e94a9/Server/functions/chat.js#L926-L1036))

### Send Chat
The Send Chat Firebase function is called when a user sends a chat. It has the following logical structure:
1. Insert the user's chat into Firestore
2. If the user's chat does NOT contain @housekeeper, this function exits. Otherwise, it calls OpenAI API with the user's message and a list of functions that can be triggered by the user via GPT. The functions that can be called are defined [here](https://github.com/leeteresamaria/RoomieMatter/blob/f3e71b3203c7f28b767173bfc7f4fae5533e8f2c/Server/functions/chat.js#L55-L662). They contain information about how GPT should respond and what action to trigger upon that response.
3. Parse OpenAI's response and store it in Firestore. It will tell us what function its calling (or no function) with some parameters. 
4. Trigger the appropriate function (or trigger no function) and store the result in Firestore.
5. If no function was called, exit. Otherwise, send the result to OpenAI API again to summarize it. Insert that response into Firestore as a chat.

Function Identifier: `sendChat`

#### Request Parameters
| Key        | Type   | Description      | Required? |
| ------------------ | ------ | ---------------- | ----- |
| `userId` | Firebase Document Id | The userId of the sender | Required |
| `roomId` |  Firebase Document Id | The room the user is sending a message to | Required |
| `content` |  String | The content of the message | Required |
| `token` |  Google oAuth token | Used to trigger Google Calendar API | Required |

#### Response Codes
| Code              | Description            |
| ----------------- | ---------------------- |
| `200 OK`     | Success                |
| `400 Bad Request` | Invalid parameters     |
