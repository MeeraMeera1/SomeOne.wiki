# User Stories

- [Authorization](https://https://github.com/MeeraMeera1/SomeOne/wiki/User-Stories#authorization)
- [Sign Up](https://github.com/https://github.com/MeeraMeera1/SomeOne/wiki/User-Stories#sign-up)
- [Nav Bar](https://https://github.com/MeeraMeera1/SomeOne/wiki/User-Stories#nav-bar)
- [Search](https://https://github.com/MeeraMeera1/SomeOne/wiki/User-Stories#search)
- [Create a Post](https://https://github.com/MeeraMeera1/SomeOne/wiki/User-Stories#Create-a-post)
- [Messaging](https://https://github.com/MeeraMeera1/SomeOne/wiki/User-Stories#messaging)
- [Likes/Comments](https://https://github.com/MeeraMeera1/SomeOne/wiki/User-Stories#Likes-and-Comments)

# User Story Stretch Goals

- [ChatRoom](https://https://github.com/MeeraMeera1/SomeOne/wiki/User-Stories#ChatRoom-instant-messaging)


## Authorization

As an unauthorized user, I want to be able to login to the website via a form, so that I can access my private information.

### Questions

- How will a user login?
  - User will login via email or username and password
- What routes should we use for login?
  - POST: log in user
  - DELETE: log out user
  - GET: restore session user
- Where should the user be redirected after login?
  - Splash Page 
- What will be different on the home view for the logged in user vs not logged in?
  - Navbar will give user access to view user stats
- What happens if the user doesn't exist/enters bad credentials?
  - Display the message "Invalid credentials. Please try again."
- How will we protect from cross-site request forgery?
  - We will use the `csurf` package
- Will we allow OAuth authentication via a third party?
  - Not yet -- maybe in a future story
- Should this story include allowing a user to reset their password?
  - Not yet -- maybe in a future story

### Acceptance Criteria

**Given** that I'm a logged-out user and

1. **When** I'm on the `/` route and click "Log In"
   - **Then** there will be a login form with an email or username and password field and a "Log In" button to submit the form.
2. **When** I try to fill out the form with an invalid email and password combination and the "Login" button
   - **Then** at the bottom of the form, I will see a message "Invalid credentials. Please try again."
3. **When** I try to fill out the form with a valid email and password and press the "Log In" button
   - **Then** I will be rerouted to my personal profile stats
4. **When** I try to click "get started"
   - **Then** I will be redirected to create a displayName. 
5. **When** I try to click "connect"
   - **Then** I will be redirected to logIn or SignUp
6. **When** I try to click on another user to view stats
   - **Then** I will be redirected to logIn or SignUp  
7. **When** I try to create a post 
   - **Then** I will be redirected to signup or login 
 

**Given** that I am a logged-in user

1. **When** I refresh a page
   - **Then** I will still be logged in and stay on that page
2. **When** I want to access past displayNames used 
   - **Then** I can view them on my profile stats 
3. **When** I want to direct Message/connect with another user
   - **Then** other user has to accept that connection. 
4. **When** I create a post 
   - **Then** my posts will be maintained.  



## _Sign Up_

As an **unauthorized user**, I want to **be able to sign up for the website via a signup form**, so that I can **access my personal stats**.

### Questions

- Will the user enter a username and an email address to signup?
  - User will enter a username and email address to signup.
- Will we confirm their password during signup?
  - User will confirm the password through a confirm password field.
- What route should we use for signup?
  - The form will use a method of `POST` with an action of `/api/user`
- Where should the user be redirected after signup?
  - Profile/Stats Page
- What happens if the user with the username or email already exists?
  - Display error
- What happens if the user enters the wrong password confirmation?
  - Display error
- How will we protect from cross-site request forgery?
  - We will use the `csurf` package
- How will we protect from cross-site request forgery?
  - We will use the `csurf` package
- Will any extra information be requested?
  - We will request user location (city and state)
- Will any extra information be requested?
  - We will request user location (city and state)
- When will a user have to sign-up?
  - When user is attempting to directly message another user.



### Acceptance Criteria

**Given** that I'm a logged-out user and

1. **When** I'm on the `/` route and click "Sign Up"
   - **Then** there will be a sign-up form with an email or username and password field and a "Sign-Up" button
2. **When** I try to fill out the form with any invalid or non-unique information
   - **Then** at the bottom of the form, I will see corresponding errors.
3. **When** I try to fill out the form with a valid username, email and password and press the "Sign-Up" button
   - **Then** I will be redirected to my profile page, the modal login form will disappear, and the nav bar will update.

## _Nav Bar_

As a **logged-in or logged-out user**, I want to **see a Nav Bar** at the top of the page, so I can **navigate between pages and logout**.

### Questions

- What will the nav bar allow the user to do?
  - Navigate between pages and logout
- What links will there be in the nav bar?
  - Logged in:
    - Search, Messages, ChatRoom, Profile
  - Logged out:
    - Search, Messages, ChatRoom
- What will be displayed on the user profile dropdown?
  - Username, email, messages, notifications, logout
- How will the nav bar allow a user to logout?
  - There will be an option to logout on the profile dropdown
- When a user clicks the logout button, what page will they be redirected to?
  - Splash Page

### Acceptance Criteria

**Given** that I am a **logged-in user**

1. **When** I click logout
   - **Then** the navbar will be updated, and I will be redirected to the Splash Page
2. **When** I click on "Search"
   - **Then** I will be redirected via the href on the anchor tag to `/search`.
3. **When** I click on "Profile" 
   - **Then** I will be redirected via the href on the anchor tag to `/users/:UserId(\\d+)`
4. **When** I click on "Messages" in the profile dropdown
   - **Then** I will be redirected via the href on the anchor tag to `/messages` where the id is the current user
   - I will see a list of the people I have messaged 
5. **When** I click on a users name in the list of people messaged
   - **Then** I will be directed to `/messages/:UserId(\\d+)` where userId is the other user I am messaging.

## _Search_

As a **logged in or logged out user** I want to **see a list of all the current site users and any topic related to a given question**

### Questions

- How many users or topics will be visible on screen at a time?
  - All users and topics will be listed by time username was created
- How will users narrow down the search criteria?
  - filter search by topic  
- What information will users be able to see on users list?
  - that users current displayName
- What route is used to view users?
  - A `GET` request to `/api/users`

### Acceptance Criteria

**Given** that I am a **logged-in or logged out user**

1. **When** I use the option to view users
   - **Then** a list of all users shows up ordered by creation date until you add a filter near me.
2. **When** I click on a specific user
   - **Then** I will be redirected to a create connection page

## _Create a Post_

As a **registered user or non-registered user**, I want to **create posts**, so that I and others can **view and answer that question**.

### Questions

- What route will be used to get to the "Post" form?
  - User will be directed to a "Create a Post" form via the `/posts/new` route
  - The form will use a method of `POST` with an action of `/api/posts`
- What fields will be shown on the form?
  - text input field
  - tag input field 
  - optional image input field 
- What happens when a user enters invalid credentials?
  - Display errors
- Where will we redirect a user after creating a post?
  - main feed dashboard 
- How will we protect from cross-site request forgery?
  - We will use the `csurf` package
- What is the difference between logged in and non-logged in users post abilities?
  - logged in users have the option to post anonymously with a chosen display name or post as themselves with chosen username. 
- How long will posts be accessible?
  - if user is logged in user can access posts forever through profile stats
  - as future functionality user can have option to set a duration for how long they want a certain post visible. 

## _ Direct Messaging_

As a **logged-in-user** I want to be able to **message/connect** with another user, so that I can **create a lasting connection**.

### Questions

* Who can a user message?
  * any user they want ?
* How would the user see messages they have already sent/received
  * Via the message tab
* How will the user know who is also a fellow logged in user?
  * Via the profile dropdown menu

### Acceptance Criteria

**Given** I am a user that’s signed in.
  1. **When** I message another user. 
      * **Then** that message will appear in the other users messages.

## _Likes and Comments_

As a **user** I want to be able to **comment and like** another users posts.

### Questions

* How long will comments and likes last?
  * as long as the post lasts 
* Who can create comments and likes?
  * all users 

# User Stories Stretch Goals
## _ChatRoom instant messaging_

As a **user** I want to be able to create chatrooms that other users can join. 


