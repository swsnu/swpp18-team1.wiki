# System Architecture
The following is the MVC model.
<img width="789" alt="2018-10-21 9 35 11" src="https://user-images.githubusercontent.com/18095606/47267047-4dedf680-d579-11e8-8ab1-78e96baa0bb3.png">

In the basic MVC structure, an http request is exchanged with a view, and the view sends an http request to the django api server to receive the model data in a json format. Details of the controller will be discussed below.

The chatting system of this project uses web socket without using http used in existing MVC. For the chat service, the client and Django server communicate with websocket as shown in the figure below. The Django server will use Redis as a data server for broadcasting chats. Details of the Web Sockets protocol are described below.

<img width="416" alt="2018-10-21 9 35 29" src="https://user-images.githubusercontent.com/18095606/47267045-4af30600-d579-11e8-87fd-0a8a904e9648.png">


# Model 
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



# View
![beforesunrise_view_1019_chae 001](https://user-images.githubusercontent.com/26604035/47265518-090b9500-d564-11e8-9553-19235e8bd982.png)
![beforesunrise_view_1019_chae 002](https://user-images.githubusercontent.com/26604035/47265519-090b9500-d564-11e8-86e0-2f8503835f34.png)
![beforesunrise_view_1019_chae 003](https://user-images.githubusercontent.com/26604035/47265520-09a42b80-d564-11e8-8e5c-e5aa2387847d.png)
--------
#### The functionality and the requirement for each page are described as below, We separate view into Master and User by user type.

## Master views
### 1. Master Sign up ('/sign_up')
- sign up a new user (master)
- get e-mail, password, validation key as user inputs
- can sign only validation key is valid
- validation key is hash key we provided in advance
- after click 'Sign up' button
  - if success -> move to Master Sign in page
  - if fail -> stay in Master Sign up page
- if user is not logged in, user forced to this page
- About us: describe about Before Sunrise service by text

### 2. Master Sign in ('/sign_in')
- sign in user (master)
- get e-mail, password key as user inputs
- after click 'Sign in' button
  - if success -> 
      - if user has channels -> move to Main page
      - else (don't have channels) -> move to Generate page
  - else (fail) -> stay in Master Sign in page
- after click 'Sign up' button
 - move to Sign up page

### 3. Generate ('/generate')
- generate channels
- get channel_name, duration as user inputs
- after click 'Gererate' button
  - move to Main page

### 4. Main ('/')
- after click 'QR' button 
  - move to Show QR page
- after click 'Channel' button 
  - move to Channel-Default page

### 5. Show QR page ('/qr/:channel_hash')
- displaying QR code 
- when user enter this page, user enforced to fullscreen mode
- this page is for device using only for displaying QR code (e.g. Ipad)

### 6. Channel-Default ('/channel/:channel_hash')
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
  - move to Master Sign in page
- after click user profile of user_list 
  - move to Channel-DirectMessage

### 6'. Channel-DirectMessage ('/channel/:channel_hash')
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

## User views
### 1. Show QR ('/qr/:channel_hash')
- user enter into service via only QR in this page
- after picture QR 
  - move to User Access Page 

### 2. User Access ('/access')
- after click 'Access in' button
  - move to Channel-Default

### 3. Expired ('/expired')
- showing when duration is over
- user should access via other QR to use service

### Controller

![Uploading BeforeSunrise_view_1019_chae.005.png…]()

Controller connect View and Model via APIs
Left side is lists of View Pages, and Right Side is lists of Models
Right arrow means API calls in View. API request sent to Controller with request parameters, and it described in right arrow
Left arrow means response of Controller. According to API request, controller conduct logics and it sent response back to views. Left arrow means this response and response data is described



# Django restful API 
For functions other than chatting, the data exchange between the frontend and the backend using the HTTP protocol consists of the following Restful APIs.

| Model         | API                | GET                                           | POST               | PUT  | DELETE |
| ------------- | ------------------ | --------------------------------------------- | ------------------ | ---- | ------ |
| User          | /user            | x                                             | create new user    | edit user info   | x      |
|               | /session           | x                                             | sign in            | x    | sign out     |
| Channel       | /channel/:channel_hash       | get specific channel                          | x                  | x    | x      |
|               | /channel           | x                                             | create new channel | x    | x      |
| DirectMessage | /dm/:channel_hash            | get specific direct message (giver, receiver) | x                  | x    | x      |
| Snippet       | /snippet/:type/:id | get snippets by snippet able type & id        | x                  | x    | x      |

# Websocket Protocol
