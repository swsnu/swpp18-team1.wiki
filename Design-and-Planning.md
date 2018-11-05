05/11/2018, version 1.1

## Document Revision History
```
Rev. 1.0 2018-10-22 - initial version
Rev. 1.1 2018-11-05 - update model & api

```

## System Architecture
The following is the MVC model.
<img width="789" alt="2018-10-21 9 35 11" src="https://user-images.githubusercontent.com/18095606/47267047-4dedf680-d579-11e8-8ab1-78e96baa0bb3.png">

In the basic MVC structure, an http request is exchanged with a view, and the view sends an http request to the django api server to receive the model data in a json format. Details of the controller will be discussed below.

The chatting system of this project uses web socket without using http used in existing MVC. For the chat service, the client and Django server communicate with websocket as shown in the figure below. The Django server will use Redis as a data server for broadcasting chats. Details of the Web Sockets protocol are described below.

<img width="416" alt="2018-10-21 9 35 29" src="https://user-images.githubusercontent.com/18095606/47267045-4af30600-d579-11e8-87fd-0a8a904e9648.png">

## Model
Below is the ER diagram showing the columns and relationships of the model.
<img width="651" alt="2018-11-05 1 34 00" src="https://user-images.githubusercontent.com/18095606/47978494-8d801b00-e101-11e8-8320-f5de58147a4c.png">

### Model column description

- User: Email and password are used to sign up as a manager. When not in the manager, channel_id is the id of the channel the user is connected to. image is used as the profile image address.
- Channel: Manager_id is the id of the user managing the channel. Title is the name of the channel, and duration is the duration of the channel.
- DirectChannel: Sender_id is the id of the user who sent the direct message and receiver_id is the id of the user who received the direct message.
- ChannelMessage: The channel_id is the ID of the channel to which the message belongs. sender_id is the ID of the user who sent the message. content is the content of the message.
- DirectMessage: direct_channel_id is the ID value of the Direct Channel to which the message belongs. sender and content are the same as ChannelMessage.

### Relationship description

- When the user is a manager (is_manager = true), it has a 1: 1 relationship with the channel.
- When the user is not a manager (is_manager = false), it is a 1: N relationship with the Channel.
- User is 1: N relationship with Direct Channel sent from sender's point of view.
- User is a 1: N relationship with Direct Channel received from the perspective of the receiver.
- User and Channel Message are in 1: N relationship.
- User and Direct Message are in 1: N relationship.s
- User model is User: User using Direct Channel model is M: N relationship.
- Channel and ChannelMessage are in 1: N relationship
- Direct Channel and Direct Message are in 1:N relationship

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
- get messages as user inputs
- after click 'Send' button 
  - messages are sent to public-message-board
- after click 'Logout' button 
  - move to Manager Sign in page
- after click user profile of user_list 
  - move to Channel-DirectMessage

#### 6'. Channel-DirectChannel ('/channel/:channel_hash')
- one to one chatting channel
- display activated user with highlight-box
- display direct messages with activated user
- same page of Channel-Default, but different in message-board
- after click user profile of user_list 
  - activate direct-message-board with that user
- after click 'Send' button 
  - messages are sent to direct-message-board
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

### Frontend design

#### Component
![image](https://user-images.githubusercontent.com/37106318/47268110-93b1bb80-d587-11e8-96d0-62fee10993c1.png)
1. ManagerSignIn
- ngOnInit(): Call SignIn page with 2 inputs(email, password) and 3 buttons(sing_in, sign_up, about_us).
- onClickSignInButton(email: string, password: string): Call signIn in UserService. If sign-in is accepted, redirect to NewChannel page or Main page along the existence of channel. If sign-in is rejected, alert the warning message.
- onClickSignUpButton(): Redirect to ManagerSignUp page.
- onClickAboutUsButton(): Redirect to AboutUs page.
2. ManagerSingUp
- ngOnInit(): Call SignUp page with 3 inputs(email, password, key) and 2 buttons(sign_up, about_us).
- onClickSignUpButton(email: string, password: string, key: string): Call signUp in UserService. If sign-up is accepted, redirected to SignIn page. If sign-up is rejected, alert the warning message.
- onClickAboutUsButton(): Redirect to AboutUs page.
3. AboutUs
- ngOnInit(): Call AboutUs page with 1 text(description) and 1 button(back). 
- onClickBackButton(): Redirect to previous SignIn page.
4. NewChannel
- ngOnInit(): Call NewChannel page with 2 inputs(channel_name, channel_duration) and 2 buttons(channel_create, sign_out).
- onClickChannelCreateButton(channel_name: string, channel_duration: string): Call createChannel in ChannelService. If channel-create is accepted, redirect to Main page. If channel-create is rejected, alert the warning message.
- onClickSignOutButton(): Sign out and redirect to SignIn page.
5. Main
- ngOnInit(): Call Main page with 3 inputs(to_qr, to_chat, sign_out). 
- onClickToQRButton(): Redirect to ShowQR page.
- onClickToChannelButton(): Redirect to Channel page.
- onClickSignOutButton(): Sign out and redirect to SignIn page.
6. ShowQR
- ngOnInit(): Call ShowQR page with 1 button(full_screen) and 1 text(description).
- onClickFullScreenButton(): Change ShowQR page into full screen.
7. Channel
- ngOnInit(): Call Channel page with 1 text(time_limit), 1 UsersList(users_list), 1 DirectMessagesList(dms_list), 1 input(message_content) and 2 buttons(message_send, sign_out).
- onClickMessageSendButton(message_content: string): Send a message to backend.
- terminateChannel(): When the time limit of the channel is over, it eliminates all the data of the channel and redirect to ExpiredChannel page.
- onClickSignOutButton(): Sign out and redirect to SignIn page.
8. UserAccess
- ngOnInit(): Call UserAccess page with 1 image(profile_picture), 1 input(nickname) and 1 button(user_access). 
- onClickUserAccessButton(profile_picture: image, nickname: string): Call signIn in UserService. If sign-in is accepted, redirect to Channel page. If sign-in is rejected, alert the warning message.
9. ExpiredChannel 
- ngOnInit(): Call ExpiredChannel page with 1 image(bomb) and 1 text(description).

#### Subcomponent
![image](https://user-images.githubusercontent.com/37106318/47264248-09009a80-d54e-11e8-9905-e59bfb500ade.png)
1. UsersList
- ngOnInit(): Call getUsers in UserService and show the list of users in the left side of Channel page at the initialization of the channel.
- getUsers(): Call getUsers in UserService.
- sortByAlarm(): Sort the list of users along alarms. Alarm means there are DMs between users and is shown by a green dot next to profile picture.
2. DirectMessagesList
- ngOnInit(): Call getDMByReceiver in DirectMessageService repeatedly and show alarms on the list of users.
- getDMsById(id: string): Call getDMByReceiver in DirectMessageService and show the list of messages in the right side of Channel page when a user clicks other users on the list of users.
- setDMType(type: string): Set the type of a DM. It will be a notice or not.

#### Service
![image](https://user-images.githubusercontent.com/37106318/47268657-6a485e00-d58e-11e8-9f6c-8e07526bd611.png)
1. UserService
- signUp(email: string, password: string, key: string) → Promise<boolean>: Call backend API, and return the result.
- signIn(email: string, password: string) → Promise<boolean>: Call backend API, and return the result.
- signOut()→ Promise<boolean>: Call backend API, and return the result.
- accessUser(profile_picture: image, nickname: string) → Promise<boolean>: Call backend API, and return the result.
- getUsers() → Promise<string[]>: Call backend API to get the list of users.
- getUserById(id: string) → Promise<User>: Call backend API to get a specific user. 
2. ChannelService
- createChannel(channel_name: string, channel_duration: date) → Promise<boolean>: Call backend API, and return the result.
- terminateChannel() → Promise<boolean>: Call backend API, and return the result. 
- showTimeLimit() → Promise<Date>: Call backend API, and return the result.
3. DirectMessageService 
- getDMBySender(id: string) → Promise<DirectMessage>: Call backend API to get a specific DirectMessage using the id of sender.
- getDMByReceiver(id: string) → Promise<DirectMessage>: Call backend API to get a specific DirectMessage using the id of receiver.
- existConnection(id: string, id: string) → Promise<boolean>: Call backend API, and return the result.

#### Frontend relations
![image](https://user-images.githubusercontent.com/37106318/47270513-cb306000-d5a7-11e8-822a-0c0d7469820f.png)

### Model column description

- User: Email and password are used to sign up as a manager. When not in the manager, channel_id is the id of the channel the user is connected to. image is used as the profile image address.
- Channel: Manager_id is the id of the user managing the channel. Title is the name of the channel, and duration is the duration of the channel.
- DirectChannel: Sender_id is the id of the user who sent the direct message and receiver_id is the id of the user who received the direct message.
- ChannelMessage: The channel_id is the ID of the channel to which the message belongs. sender_id is the ID of the user who sent the message. content is the content of the message.
- DirectMessage: direct_channel_id is the ID value of the Direct Channel to which the message belongs. sender and content are the same as ChannelMessage.

### Relationship description

- When the user is a manager (is_manager = true), it has a 1: 1 relationship with the channel.
- When the user is not a manager (is_manager = false), it is a 1: N relationship with the Channel.
- User is 1: N relationship with Direct Channel sent from sender's point of view.
- User is a 1: N relationship with Direct Channel received from the perspective of the receiver.
- User and Channel Message are in 1: N relationship.
- User and Direct Message are in 1: N relationship.s
- User model is User: User using Direct Channel model is M: N relationship.
- Channel and ChannelMessage are in 1: N relationship
- Direct Channel and Direct Message are in 1:N relationship







### Backend design

For functions other than chatting, the data exchange between the frontend and the backend using the HTTP protocol consists of the following restful APIs.

| Model          | API                                  | GET                                            | POST               | PUT  | DELETE   |
| -------------- | ------------------------------------ | ---------------------------------------------- | ------------------ | ---- | -------- |
| User           | /user                                | x                                              | create new user    | x    | x        |
|                | /session                             | x                                              | sign in            | x    | sign out |
| Channel        | /channel/:channel_hash               | get specific channel                           | x                  | x    | x        |
|                | /channel                             | x                                              | create new channel | x    | x        |
| ChannelMessage | /channel/channel_hash/message        | get messages by channel_hash                   | x                  | x    | x        |
| DirectChannel  | /channel/channel_hash/direct_channel | get specific direct channels of user & channel | x                  | x    | x        |
| DirectMessage  | /direct_channel/:id/message          | get messages by direct_channel_id              | x                  | x    | x        |


### Websocket protocol design

The requirements of the chat service of this project are as follows.
- If a user arrives at a channel and watches a channel, or when they send a chat, they will be informed that a chat has been created that they did not see on the channel.
- When another user C sends a DirectMessage (DM) to user A doing DM with user B or seeing the channel, it informs to user A that there is a new chat in DM with C.
- When user A is connected to the channel and is chatting with another user B, if B sends a DM, the chat contents can be checked in the DM window.
- If user A sends a DM to another user B when user A is connected to the channel, a new alarm is not generated for A.
- If a user fails to send a message, message is not send. but the user can resend the message.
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

## Implementation Plan

Divide the project implementation into the pages that fulfill the requirements of the project.
- Sign Up: A page that allows users to sign up and log in.
- Main: A page that allows you to create a channel and move it to a channel or to a QR Code view.
- Channel: A page that allows the user to interact with other users
- Channel New: Input form in which the administrator can create a new channel
- Direct Message: A sub page that allows users to talk on a one-to-one basis.
- User Access: A page with QR code to enter the channel

The distribution of the view by sprint is as follows.
- sprint 2: Main
- sprint 3: Channel, New Channel
- sprint 4: Direct Message, User Access
- sprint 5: Sign Up

The following table divides the implementation into functions and distributes them to the team members. Each row has a function to implement and an expected time to implement.

| page           | feature                                                      | difficulties | time(mins) | sprint | person                 | Challenge |
| -------------- | ------------------------------------------------------------ | ------------ | ---------- | ------ | ---------------------- | --------- |
| Main           | All page routing                                             | 1            | 60         | 2      | 이경환                 |           |
| Channel        | User can send message to the channel                         | 3            | 120        | 3      | 서동욱                |    django channel  setting    |
| Channel        | User can see other new user's or deleted user's info of the channel | 3            | 120        | 3      | 서동욱                 |           |
| Channel        | User can receive messages from the channel                   | 4            | 180        | 3      | 서동욱, 채경완         |     redis   |
| Channel        | Manager can send notice to the manager's channel             | 2            | 90         | 3      | 이경환                 |           |
| Channel        | User can see all messages of the channel                     | 2            | 90         | 3      | 이경환                 |           |
| Channel  New   | User can make an channel                                     | 2            | 90         | 3      | 채경완                 |           |
| Direct Message | User can make direct meesage with other user                 | 3            | 120        | 4      | 서동욱                 |           |
| Direct Message | User can send meesage in direct message                      | 2            | 90         | 4      | 이경환                 |           |
| Direct Message | User can receive meessage in direct message                  | 2            | 90         | 4      | 채경완                 |           |
| Direct Message | User can receive alram about new direct message or new message of channel | 4            | 180        | 4      | 서동욱, 이경환         |           |
| User Access    | User can change profile or name and access to channel        | 2            | 90         | 4      | 채경완                 |           |
| Sign Up        | User can make a manager account                              | 2            | 60         | 5      | 서동욱, 채경완 |           |
| Sign Up        | User can sign In as a manager                                | 2            | 60         | 5      |  채경완, 이경환 |           |

 ## Testing Plan

We would set up our testing from sprint 3, 

We except our testing coverage up to 90%. 

Details are below

### Unit Testing

- Tools 
  - Angular
    -  Jasmine: Javascript testing framework
    - Karma: Test specific elements in Jasmine
    - Travis CI: Test integration of project 
  - Django
    - Python unit test
- Testing type
  - Unit test
    - We would test every single components and modules
  - Functional test
    - We would test RESTful APIS in MVC pattern.
    - We would test WebSocket protocol in our Chat service
  - Integration test
    - Wr eould test our user stories.
    - By using Travis CI, the integration test will force the code to merge successfully.


