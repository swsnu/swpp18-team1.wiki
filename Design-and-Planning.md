## System Architecture
The following is the MVC model.
<img width="789" alt="2018-10-21 9 35 11" src="https://user-images.githubusercontent.com/18095606/47267047-4dedf680-d579-11e8-8ab1-78e96baa0bb3.png">

In the basic MVC structure, an http request is exchanged with a view, and the view sends an http request to the django api server to receive the model data in a json format. Details of the controller will be discussed below.

The chatting system of this project uses web socket without using http used in existing MVC. For the chat service, the client and Django server communicate with websocket as shown in the figure below. The Django server will use Redis as a data server for broadcasting chats. Details of the Web Sockets protocol are described below.

<img width="416" alt="2018-10-21 9 35 29" src="https://user-images.githubusercontent.com/18095606/47267045-4af30600-d579-11e8-87fd-0a8a904e9648.png">


## Model 
Below is the ER diagram showing the columns and relationships of the model.
<img width="486" alt="2018-10-19 10 43 54" src="https://user-images.githubusercontent.com/18095606/47221908-7f878600-d3f0-11e8-8c03-c22b6d6906c9.png">

(In fact, the snippetable_id is one. In the ERDPlus tool, we can only express it as two.)

### Model column description
- User: Email and password are used to sign up as a manager. When not in the manager, channel_id is the id of the channel the user is connected to. image is used as the profile image address.
- Channel: Manager_id  is the id of the user managing the channel. name is the name of the channel, and duration is the duration of the channel.
- DirectMessage: Sender_id is the id of the user who sent the direct message and receiver_id is the id of the user who received the direct message.
- Snippet: The snippet_type is a column that identifies whether the snippet_type is an manger's announcement or a general conversation. snippetable_id is the id of the table referenced by the snippet, and snippetable_type is the name of the referencing table. User_id is the id of the user who sent the snippet. content is the content of the conversation entered by the user.

### Relationship description
- When the user is a manager (is_manager = true), it has a 1: 1 relationship with the channel.
- When the user is not a manager (is_manager = false), it is a 1: N relationship with the Channel.
- User is 1: N relationship with Direct Message sent from sender's point of view.
- User is a 1: N relationship with Direct Message received from the perspective of the receiver.
- User and Snippet are in 1: N relationship.
- User model is User: User using Direct Message model is M: N relationship.
- Channel and Snippet are 1: N if snippetable_id = channel_id and snippetable_type = Channel.
- Direct Message and Snippet are 1: N if snippetable_id = direct_message_id and snippetable_type = Direct Message.



## View
![beforesunrise_view_1019_chae 001](https://user-images.githubusercontent.com/26604035/47265518-090b9500-d564-11e8-9553-19235e8bd982.png)
![beforesunrise_view_1019_chae 002](https://user-images.githubusercontent.com/26604035/47265519-090b9500-d564-11e8-86e0-2f8503835f34.png)
![beforesunrise_view_1019_chae 003](https://user-images.githubusercontent.com/26604035/47265520-09a42b80-d564-11e8-8e5c-e5aa2387847d.png)
--------
#### The functionality and the requirement for each page are described as below, We separate view into Manager and User by user type.

### Manager views
#### 1. Manager Sign up ('/sign_up')
- sign up a new user (manager)
- get e-mail, password, validation key as user inputs
- can sign only validation key is valid
- validation key is hash key we provided in advance
- after click 'Sign up' button
  - if success -> move to Manager Sign in page
  - if fail -> stay in Manager Sign up page
- if user is not logged in, user forced to this page
- About us: describe about Before Sunrise service by text

#### 2. Manager Sign in ('/sign_in')
- sign in user (manager)
- get e-mail, password key as user inputs
- after click 'Sign in' button
  - if success -> 
      - if user has channels -> move to Main page
      - else (don't have channels) -> move to Generate page
  - else (fail) -> stay in manager Sign in page
- after click 'Sign up' button
 - move to Sign up page

#### 3. Generate ('/generate')
- generate channels
- get channel_name, duration as user inputs
- after click 'Gererate' button
  - move to Main page

#### 4. Main ('/')
- after click 'QR' button 
  - move to Show QR page
- after click 'Channel' button 
  - move to Channel-Default page

#### 5. Show QR page ('/qr/:channel_hash')
- displaying QR code 
- when user enter this page, user enforced to fullscreen mode
- this page is for device using only for displaying QR code (e.g. Ipad)

#### 6. Channel-Default ('/channel/:channel_hash')
- public chatting channel
- display current user name
- display list of users available for chatting
- display users conversation
- display duration of channels
- display user whose message is yet not read with green light besides profile
- get snippets as user inputs
- after click 'Send' button 
  - snippets are sent to public-snippet-board
- after click 'Logout' button 
  - move to Manager Sign in page
- after click user profile of user_list 
  - move to Channel-DirectMessage

#### 6'. Channel-DirectMessage ('/channel/:channel_hash')
- one to one chatting channel
- display activated user with highlight-box
- display snippets with activated user
- same page of Channel-Default, but different in snippet-board
- after click user profile of user_list 
  - activate direct-snippet-board with that user
- after click 'Send' button 
  - snippets are sent to direct-snippet-board
- after click 'Public' button
  - move to Channel-Default

### User views
#### 1. Show QR ('/qr/:channel_hash')
- user enter into service via only QR in this page
- after picture QR 
  - move to User Access Page 

#### 2. User Access ('/access')
- after click 'Access in' button
  - move to Channel-Default

#### 3. Expired ('/expired')
- showing when duration is over
- user should access via other QR to use service

## Controller

![beforesunrise_view_1019_chae 005](https://user-images.githubusercontent.com/26604035/47265532-3c4e2400-d564-11e8-8c90-3169c42a9a45.png)
Controller connect View and Model via APIs
Left side is lists of View Pages, and Right Side is lists of Models
Right arrow means API calls in View. API request sent to Controller with request parameters, and it described in right arrow
Left arrow means response of Controller. According to API request, controller conduct logics and it sent response back to views. Left arrow means this response and response data is described

## Implementation Deatils

### backend design
For functions other than chatting, the data exchange between the frontend and the backend using the HTTP protocol consists of the following restful APIs.

| Model         | API                | GET                                           | POST               | PUT  | DELETE |
| ------------- | ------------------ | --------------------------------------------- | ------------------ | ---- | ------ |
| User          | /user            | x                                             | create new user    | edit user info   | x      |
|               | /session           | x                                             | sign in            | x    | sign out     |
| Channel       | /channel/:channel_hash       | get specific channel                          | x                  | x    | x      |
|               | /channel           | x                                             | create new channel | x    | x      |
| DirectMessage | /dm/:channel_hash            | get specific direct message (giver, receiver) | x                  | x    | x      |
| Snippet       | /snippet/:type/:id | get snippets by snippet able type & id        | x                  | x    | x      |

### Websocket protocol design

The requirements of the chat service of this project are as follows.
- If a user arrives at a channel and watches a channel, or when they send a chat, they will be informed that a chat has been created that they did not see on the channel.
- When another user C sends a DirectMessage (DM) when the user A is connected to the channel and another user B is in the whole chat mode, the DM with the C informs that there is a new chat.
When user A is connected to the channel and is chatting with another user B, if B sends a DM, the chat contents can be checked in the DM window.
- If the user sends a DM to another user B when user A is connected to the channel, a new alarm for B is not generated for A.
- If a user fails to send a message, a button is created next to the message to allow the user to resend or cancel the message.
- When user A is connected to the channel, when new user B accesses, the information of B is added to the list of connected users and displayed to A.
- When user A is connected to the channel, when user B logs out, information B is removed from the list of connected users and displayed to A.
- When user A logs out while performing DM with user B, information of user A is removed from user A's list, and a message indicating that user A has logged out is displayed in DM.

To satisfy the above requirements, the type and protocol of the data to be used in the Web socket are as follows.
```
{event: integer,
data: object,
status: integer (It exists only when the user sends a message and there is a response about the success of the message.)}
```
The event determines which request or response is sent. Data contains the result value of the event or reference value. The following list is the event list for the request or response.

#### Client -> Server events (Request)
1. SendChannelMessage: When the user sends a message from the channel. User's id and the content of the conversation are included in the data.
2. SendNewDirectMessage: This is when user A sends a message to user B who did not have a direct message with the user A. The data includes the user A's id, the user B's id, and the conversation contents.
2. SendDirectMessage: User A sends a message to user B who was doing direct message with user A. The direct message's id and the content of the conversation are included in the data.

#### Server -> Client events (Response)
1. ReceiveChannelMessage: When user A is connected to the channel and another user B enters a conversation on the channel, A is the packet received. The data contains the contents of the received message and the user who sent the message.
2. ReceiveDirectMessage: User A who has already done direct message with user B receives direct message from user B. data contains the contents of the message received and the ID of the direct message.
3. ReceiveNewDirectMessage: User A who did not direct message with user B received user A's direct message. The data contains the contents of the received message and the Id of the user sending the direct message.
4. MessageResult: This indicates whether the message sent by the user is successful or not. The data contains the event of the request that the user sent, the content of the conversation sent, and the status.
The message state is the message data parsing error, server connection error (redis), And so on.
5. NewUserConnect :This indicate that a new user has connected to the channel. The data contains information about the newly connected user.
6. UserDelete : This indicate that the user connected to the channel has left the channel. data contains the logged out information.
7. EndChannel: This indicate that the channel has expired. data contains channel information.

