### View
![beforesunrise_view_1019_chae_imgae_1 001](https://user-images.githubusercontent.com/26604035/47231335-91285800-d407-11e8-82b5-e41eccda4ce1.png)
![beforesunrise_view_1019_chae_image_2 001](https://user-images.githubusercontent.com/26604035/47231331-908fc180-d407-11e8-9901-f20394dc1302.png)
![beforesunrise_view_1019_chae_image_3 001](https://user-images.githubusercontent.com/26604035/47231333-91285800-d407-11e8-9390-6196355a3457.png)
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
![controller](https://user-images.githubusercontent.com/26604035/47256496-7106a080-d4bc-11e8-9ad4-9632b69d0d7c.png)

Controller connect View and Model via APIs
Left side is lists of View Pages, and Right Side is lists of Models
Right arrow means API calls in View. API request sent to Controller with request parameters, and it described in right arrow
Left arrow means response of Controller. According to API request, controller conduct logics and it sent response back to views. Left arrow means this response and response data is described