#### The functionality and the requirement for each page are described as below, We separate view into Master and User by user type.

TODO: url 적기

## Master views
### 1. Master Sign up
- sign up a new user (master)
- get e-mail, password, validation key as user inputs
- can sign only validation key is valid
- validation key is hash key we provided in advance
- after click 'Sign up' button
 - if success -> move to Master Sign in page
 - if fail -> stay in Master Sign up page
- About us: describe about Before Sunrise service by text

### 2. Master Sign in
- sign in user (master)
- get e-mail, password key as user inputs
- after click 'Sign in' button
  - if success -> 
      - if user has channels -> move to Main page
      - else (don't have channels) -> move to Generate page
  - else (fail) -> stay in Master Sign in page
- after click 'Sign up' button
 - move to Sign up page

### 3. Generate 
- generate channels
- get channel_name, duration as user inputs
- after click 'Gererate' button
 - move to Main page

### 4. Main 
- after click 'QR' button 
 - move to Show QR page
- after click 'Channel' button 
 - move to Channel-Default page

### 5. Show QR page
- displaying QR code 
- when user enter this page, user enforced to fullscreen mode
- this page is for device using only for displaying QR code (e.g. Ipad)

### 6. Channel-Default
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

### 6'. Channel-DirectMessage 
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
### 1. Show QR
- user enter into service via only QR in this page
- after picture QR 
 - move to User Access Page 

### 2. User Access
- after click 'Access in' button
 - move to Channel-Default

### 3. Expired
- showing when duration is over
- user should access via other QR to use service
