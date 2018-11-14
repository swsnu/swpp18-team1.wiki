# Before Sunrise

**Requirements and Specification Document**

**14/11/2018, version 1.1.1**


## Project Abstract
'Before Sunrise' is a volatile chat service based on a place. The only way for users to participate in a channel, created by the manger, is to scan the QR code. This means that the scope of this service can be restricted to a specific place only where users can scan the QR code. The manager can set the time limit of the channel, and the channel is initialized after a predetermined time limit. This ensures that all conversations within the channel are volatile. The fact that chats are no longer maintained after the time limit and that those who use the chat service are in the same space provides users with 'secret' and 'friendly' experience. These characteristics are not common in widely used services such as 'Kakao Talk' and 'Facebook Messenger.' On the contrary, when people want to communicate with others in a specific space only, they will be more interested in 'Before Sunrise' than those services. The NEW chat service, 'Before Sunrise,' is ATTRACTIVE to users in that it makes users experience further with the place, and this also is BENEFICIAL to the manager in that it would be a factor in bringing more people to the place.


## Document Revision History
```
Rev. 1.0 2018-10-07 - initial version
Rev. 1.1 2018-10-21 - update user stories & customers 
```


## Customer
- A person who wants to open a chat service at the place where he or she operates to support communication between users.
- A person who want to communicate with other users by using the chat service in the place where they are.


## Competitive Landscape
### 'MUEL'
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
    - It is widely applicable to other services that hope to run a similar service as 'MUEL'.
- 'Before Sunrise' is a web application.
    - It can be used on all devices that can access the browser.
    - Users can access it through their own mobile phone, so providers have more chances related to UX.

## User Stories
1. User can move to sign up page 
- Given: User who is not logged in is on the login page
- When: The user click the sign up button
- Then: The user can go to the main page.
- Exception: When the logged in user tries to go to the sign up page, it goes to the main page.

2. User can sign up for a manager
- Given: User who is not logged in is on the sign up page
- When: The user enter email and password, press the submit button, and the user is successfully created.
- Then: The user go to the main page.
- Exception: If the entered value does not match the format and the user can not be created, the user will stay on the sign up page and inform the user what is wrong.

3. User can log in as a manager
- Given: User who is not logged in is on the login page
- When: Successful login after entering email and password
- Then: The user go to the main page.
- Exception: If the input value is not correct, notify the user and stay on the login page.

4. Manager can log out.(Manager is a user who is sign in as manager)
- Given: The manger is on the main page after logging into the site.
- When: The manager press the Logout button.
- Then: The user go to the sign in page.

5. Manager can access to new channel page
- Given: The manager is on the main page after logging into the site.
- When: The manager press the channel creation button.
- Then: The manager go to the channel creation window with the input form to create the channel.
- Exception: If a user who is not logged in or a user who is not an manager tries to connect, the login page is displayed.

6. Manager can make channel
- Given: The logged in manager is on the channel creation page.
- When: The manager enters the name and duration of a channel and presses the submit button.
- Then: The channel is successfully created and the administrator goes to the main page.
- Exception: The channel is not created when a user who is not an manager attempts to create a channel. The manager is correct, but can not create if the channel creation data is not correct, and notifies the manager of the error.

7. Manager can access to his channel
- Given: Manager has successfully created the channel and is on the main page
- When: The manager press channel access button
- Then: The manager go to the channel page with manager privileges.
- Exception: If the manager try to connect to a channel that is not created or has no authority, it informs the manager "you are not authorized" and the manager goes to the main page.

8. Manager can make notice snippet
- Given: Manager is on his channel page
- When: The manager check the announcement checkbox, enter a message, press the submit button, and if there is no problem with the input value
- Then: A notice is generated on the channel page.
- Exception: If there is a problem with the input value, the manager is notified and the message is not transmitted. If the manger send an announcement to the channel that has no authority, the manager will be informed that "you are not authorized" and will be directed to the main page.

9. Manager can access to his channel's qr code view
- Given: When the manager has successfully created the channel and is on the main page
- When: The manager press the QR code button
- Then: The manager go to the view with the QR code that can be accessed by the channel.
- Exception: When there is no channel created, the manager try to connect with QR code view, the manager will be informed that there is no channel created and does not move the channel page.
 
10. User can connect to channel access view via QR code
- Given: There is a QR code that can be connected to a channel that has not expired.
- When: User read QR code in the user's reader
- Then: The user go to the page where can enter his user profile before entering the channel page.
- Exception: If user try to connect with an expired channel or a QR code over a period of time, the user will go to an error page that tells you that it does not exist.

11. User can access channel
- Given: User is on a channel access page that has not expired
- When: The user inputs the profile picture and name appropriately and then presses the submit button
- Then: The user can access the channel page to see past chats.
- Exception: If the size of the picture is too big or the name is not correct, it shows the error to the user and it stays on the channel access page. If the expired channel is found, it will go to the error page informing it that it does not exist.

12. User can send message to the channel
- Given: User is on a channel page that has not expired
- When: The User Enter the conversation and press the send button
- Then: The conversation the user sent appears in the chat window.
Exception: If the content of the conversation is inappropriate, it notifies the user and does not send a message. If the message is not sent due to a server error, it notifies the user and the input value does not appear in the chat window.

13. User can receive message from the channel
- Given: The user(A) is on a channel page that has not expired
- When: Another user(B) sends a message to the channel
- Then: The other user's(B) message appears in the chat room(A).
Exception: If the user(A) are doing 'direct message', it indicates that a new message(from B) has arrived on the channel.

14. User can access direct message view
- Given: User is on a channel page that has not expired
- When: The user(A) click on a different user(B) profile
- Then: The user(A) go to the direct message view where the user(A) can talk to other user(B).
- Exception: If the other user(B) is disconnected, notify the user(A) and keep it on the channel.

15. User can send message to other user via direct message
- Given: User is in direct message View.
- When: The user enter a message and click the submit button.
- Then: The message content appears in the direct message view.
- Exception: When a message is not transmitted due to a server error, it is notified to the user and it can be retransmitted.

16. User can receive message from other user via direct message
- Given: User (A) is in direct message view.
- When: Another user (B) connected with direct message(A-B connection) sends a message
- Then: The message content appears in the direct message view.
- Exception: If the user(A) is doing a direct message with a third party (C) or is watching a channel, it indicates that a new message has arrived.

17. User can get info about new user
- Given: User(A) is connected to the channel.
- When: Another user(B) connects.
- Then: Other user's information(B) is added to the user list(A).

18. User can get info about deleted user
- Given: User(A) is connected to the channel.
- When: Another user(B) disconnects.
- Then: The information of the disconnected user(B) is removed from the user list(A).
- Exception: The message submit button disappears so that you can no longer talk to the user(A) if doing direct message(A-B connection).

19. User can sign out
- Given: User is connected to the channel.
- When: The user click sign out button
- Then: The user move to channel access view

## User Interface Requirements
![image](https://user-images.githubusercontent.com/37106318/46522698-765dcb80-c8be-11e8-99a8-637113fc69ce.png)