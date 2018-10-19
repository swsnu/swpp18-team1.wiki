The functionality and the requirement for each page are described as below, We separate view into Master and User by user type.

Master views
1. Master Sign up
- sign up a new user (master)
- get e-mail, password, validation key as user inputs
- can sign only validation key is valid
- validation key is hash key we provided in advance
- after click 'Sign up' button
 - if success -> move to Master Sign in page
 - if fail -> stay in Master Sign up page
- About us: describe about Before Sunrise service by text

2. Master Sign in
- sign in user (master)
- get e-mail, password key as user inputs
- after click 'Sign in' button
 - if success -> move to Main page
 - if fail -> stay in Master Sign in page
- after click 'Sign up' button
 - move to Sign up page

3. Main 
- after click 'QR' button 
 - move to QR page
- after click 'Chat' button 
 - move to Chat-Default page

1. Sign up page ('/sign_up')
- sign up a new user
- Get 'nickname', 'password' as user inputs
- check if the user is robot by CAPTCHA API

2. Main page('/')
- Sign in
- About us: Describe about the Plane Plain service

5. Photo list page('/photo')
- Show photos
-Sort photos by color / 
if click~~