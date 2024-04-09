## User Authorization/Authentication

### Sign up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
* When I'm on the `/signup` page or when I click the "Create An Account" Button on the `/` Page:
  * I would like to be able to enter my email, username, first name, last name, preferred password and (optionally) location, bio, and profile picture on a clearly laid out form.
  * I would like the website to log me in upon successful completion of the sign-up form.
    * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass.
      * So that I can try again without needing to refill forms I entered valid data into.

### Log in 
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
* When I'm on the `/login` page or when I click the "Sign In With Email" Button on the `/` Page:
  * I would like to be able to enter my email and password on a clearly laid out form.
  * I would like the website to log me in upon successful completion of the login form.
    * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the login form:
    * I would like the website to inform me of the validations I failed to pass.
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on the `/`, `/signup`, and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
* When I'm on the `/`, `/signup`, or `/login` pages:
  * I can click on the 'Sign In As Demo User' button or the 'Sign In As Demo User 2' button to log me in and allow me access as a normal user.
    * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
* By clicking on the "Change" link on the top of the `/landing` page or by clicking the user profile pic and then the Log out button at the bottom of the `/main/servers/:serverId` page's Outer Navbar:
  * I can log out of my account and be redirected to the `/` page.
    * So that I can easily log out to keep my information secure.

## Servers

### View Servers
* As a logged in user, I want to be able to view all servers I have access to
* When I'm on the `/landing`, `/join-server`, or `/login` pages; the `/main/servers/:serverId` page's Outer Navbar; when I click on the "+" button displayed above my profile picture in the `/main/servers/:serverId` page's Outer Navbar and click "Join a Server"; or when I click on the "Join a Server" button on the `/landing` page:
  * I expect to see my list of available servers
* When I click on the server name button at the top of the `/main/servers/:serverId` page's Inner Navbar:
  * I expect to see the server name, server description, and server image of the server I'm in

### Create Server
* As a logged in user, I want to be able to create a server
* When I’m on the `/new-server` page, when I click on the "Create a Server" button on the `/landing` page, or when I click on the "+" button displayed above my profile picture in the `/main/servers/:serverId` page's Outer Navbar and click "Create a Server":
  * I expect to be brought to a form asking the following:
    * What’s the name of your company or team?
    * Describe your server (optional)
    * Upload an icon for your server (optional)
    * Create a channel for your new server
    * Add a description for your new channel (optional)
  * I expect to be navigated to the new Server Page (`/main/servers/:serverId`) upon successful completion of the server creation form.
    * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the server creation form:
    * I would like the website to inform me of the validations I failed to pass.
      * So that I can try again without needing to refill forms I entered valid data into.

### Update Server
* As a logged in user, I want to be able to update a server that I have created
* When I click the name of my server at the top of the `/main/servers/:serverId` page's Inner Navbar:
  * I expect to see a pop up modal displaying the Server name, description, and image
  * When I click 'Edit' to the right of the server attribute I want to update:
    * I expect to see a input field asking what the new Server name/description/image should be
    * When I enter new data into the input field and click 'Save': 
      * I expect to see the server details updated

### Delete Server
* As a logged in user, I want to be able to delete a server that I have created
* When I click the name of my server at the top of the `/main/servers/:serverId` page's Inner Navbar:
  * I expect to see a pop up modal displaying the Server name, description, and image
  * When I click 'Delete server' at the bottom of the pop up modal:
    * I expect to see another pop up modal asking to confirm the server deletion.
    * When I click 'Confirm Delete':
      * I expect to be navigated to the `/landing` page with my server no longer being available in the 'Open a server' list

## Channels

### View Channels
* As a logged-in user, I want to be able to view all channels available in the server I'm in.
* When I'm on the `/main/servers/:serverId` page's Inner Navbar:
  * I can view all channels available in the server I'm in, including the channel I'm currently in (signified by the channel being bolded).
  * When I click on the name of another channel:
    * I expect to be navigated to that specific Channel page (`/main/servers/:serverId/channels/:channelId`)

### Create Channels
* As a logged in user,, I want to be able to create new channels in the server I have created.
* When I click on the "+" button displayed to the right of 'Channels' in the `/main/servers/:serverId/channels/:channelId` page's Inner Navbar and click "Create a Channel":
  * I expect to be brought to a form asking the following:
    * Channel Name
    * Channel Description (optional)
    * Channel Topic (optional)
  * I expect to be navigated to the new Channel Page (`/main/servers/:serverId/channels/:channelId`) upon successful completion of the channel creation form.
    * So that I can seamlessly access the site's functionality

### Update Channels
* As a logged in user,, I want to be able to update the channels that I have created.
* When I click the name of my channel at the top of the `/main/servers/:serverId/channel/:channelId` page':
  * I expect to see a pop up modal displaying the Channel topic and description
  * When I click 'Edit' to the right of the channel attribute I want to update:
    * I expect to see a input field asking what the new channel topic/description should be
    * When I enter new data into the input field and click 'Save': 
      * I expect to see the channel details updated

### Delete Channels
* As a logged in user, I want to be able to delete a channel that I have created
* When I click the name of my channel at the top of the `/main/servers/:serverId/channel/:channelId` page':
  * I expect to see a pop up modal displaying the Channel topic and description
  * When I click the 'Settings' tab and the 'Delete this channel' button at the bottom of the pop up modal:
    * I expect to see another pop up modal asking to confirm the channel deletion.
    * When I click 'Confirm Delete':
      * I expect to be navigated to another available Channel page in my Server

## Messages

### View Messages
* As a logged in user, I want to be able to view all messages in any channels I have access to
* When I’m on the `/main/servers/:serverId/channels/:channelId` page:
  * I can view 25 messages in the channel starting with the most recent
  * I can scroll up to view more messages (older)

### Create Messages
* As a logged in user, I want to be able to submit a message to any channel I have access to
* When I’m on the `/main/servers/:serverId/channels/:channelId` page:
  * I have access to a large text box, with text styling buttons
    * The textbox has placeholder text “Message :channelName”
    * In the bottom right of the text box, there is a submit button to send my message to the channel
      * So I can share a message with everyone in the channel
  * I can see messages I submit immediately in the channel, appearing at the bottom as most recent
  * Other users should also (immediately) be able to see any messages I’ve posted

### Delete Messages
* As a logged in user, I should be able to delete any messages of which I am the owner, within any channels I have access to
* When I’m on the `/main/servers/:serverId/channels/:channelId` page:
  * Any messages that I have sent will have a trash can icon as part of the tooltip when hovered over
  * When I click the trash can icon, a modal pops up prompting me whether I’m sure I want to delete the message
  * When I click "Confirm Delete" the modal closes and immediately the message is deleted from the channel
  * When I move my mouse away from the trash can icon, the modal closes and the message remains unchanged
  * Other users should not be able to see any messages that I have deleted

## Reactions

### View Reactions
* As a logged in user, I want to be able to view a sum of each Reaction on any given Message 
* When I’m on the `/main/servers/:serverId/channels/:channelId` page:
  * I can see the sum of each Reaction that has already been added to a Message
    * So that I can view and interact with the thoughts and memes of my friends, and add my own thoughts and memes in the Messages.

### Create Reactions
* As a logged in user, I want to be able to post new reactions on any Message I am able to view
* When I hover over a Message in the `/main/servers/:serverId/channels/:channelId` page and click “😉”:
  * I expect to see a popup list of Emojis 
  * When I click on an emoji:
    * I expect the emoji Reaction I selected to be added to the bottom of the Message
* When I click on a Message’s Reaction that I have not already added to:
  * I expect to increase the total amount of that specific Reaction to the Message
    * So that I can express myself with my friends and colleagues

### Delete Reactions
* As a logged in user, I want to be able to remove my Reactions by clicking on the Reaction anywhere that Reaction on a Message appears.
* When I’m on the `/main/servers/:serverId/channels/:channelId` page and click on a Reaction I have previously added to a Message:
  * I expect the count for that specific Reaction to either decrease by 1 or be removed altogether from the Message (if the Reaction count was 1 prior to deletion)
    * So that when I realize I don’t like how I publicly reacted to something, I can easily remove it.
