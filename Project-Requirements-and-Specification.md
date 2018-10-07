# Before Sunrise

**Requirements and Specification Document**

**07/10/2018, version 1.0**


## Project Abstract
'Before Sunrise' is a place based volatile chat service. The only way for users to participate in a channel, created by the manger, is to scan the QR code. This means that the scope of this service can be restricted to a specific place only where users can scan the QR code. The manager can set the time limit of the channel, and the channel is initialized after a predetermined time limit. This ensures that all conversations within the channel are volatile. The fact that chats are no longer maintained after the time limit and that those who use the chat service are in the same space provides users with 'secret' and 'friendly' experience. These characteristics are not common in widely used services such as 'Kakao Talk' and 'Facebook Messenger.' On the contrary, when people want to communicate with others in a specific space only, they will be more interested in 'Before Sunrise' than those services. The NEW chat service, 'Before Sunrise,' is ATTRACTIVE to users in that it makes users experience further with the place, and this also is BENEFICIAL to the manager in that it would be a factor in bringing more people to the place.


## Document Revision History
```
Rev. 1.0 2018-10-07 - initial version
```


## Customer
### Manager
- A person who wants to open a chat service at the place where he or she operates to support communication between users.
### Users
- People who want to communicate with other users by using the chat service in the place where they are.


## Competitive Landscape
### 'Muel'
- It is a self-developed chat application in the pub 'Muel,' which is based on Sinchon.
- They provide their iPads for each table, and users can register their profiles.
- Users can check profiles of other users and send a request to chat with people they like.
- There is a service that users send coupons worth 1,000 won.

### Distinctions
- 'Muel' is an internal application.
    - It is used only in the chain of bars called 'MUEL,' it can not be used in other bars.
- 'Muel' is an installing application.
    -  iPads with the application installed is essential.
    - The service is not available when leaving the pub.
- 'Before Sunrise' is not tied to a particular site.
    - It is widely applicable to other services that hope to run a similar service as 'Muel'.
- 'Before Sunrise' is a web application.
    - It can be used on all devices that can access the browser.
    - Users can access it through their own mobile phone, so providers have more chances related to UX.

## User Stories
### User story of Manager
1. The manager uses the service for the purpose of opening a chat channel.
2. The manager can access the service by entering the url of the channel.
3. The manager can register by entering the name, mail, and authentication key.
    - We can join as the manager only when the authentication key is valid.
4. After logging in, the manager can create a channel by pressing Create button.
5. When creating a chat channel, the manager should write down name, description, duration of channel.
6. After the channel is created, press the 'QR Code' button to display the QR screen connected to the channel.
    - After the button is pressed, 'QR Code' page automatically switches to full screen and this page exists to simply show the QR code to the users.
7. Press ESC to exit full screen.
8. Press 'Channel' button to move to the created channel.
9. After moving to a channel, the manager acts same as a general user on the channel.
    - The entire chat room takes place through the channel.
    - The manager can create a 1:1 chat room with the users.

### User story of Users
1. Users can access the service by scanning the QR code displayed in front of the place.
2. The entire chat room is connected immediately after scanning QR code.
3. Users should register the profile picture and nickname to be used in the chat service.
4. Users can enter the group chat and chat with other users.
5. Users can check the list of connected users.
6. Users can send a Direct Message to other users when he wants to cotact.
7. The user who receives the Direct Message can participate in the conversation.
8. If users do not want to contact with a specific user, users can block him. (+)
9. When the channel is closed, it is removed entirely from the service.

## User Interface Requirements
![image](https://user-images.githubusercontent.com/37106318/46522698-765dcb80-c8be-11e8-99a8-637113fc69ce.png)