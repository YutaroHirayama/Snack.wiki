# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the login page.
      * So that I can easily log out to keep my information secure.

## Channels
### Create Channels
* As a logged in user, I want to be able to create channels.
  * I want to have a “Create Channel” link/button in the “Channels” dropdown
  * I want to be taken to a form/window for channel creation
  * I want to be able to specify the channel’s name
  * I expect myself to be the channel owner in the channel’s details
### View Channels
* As a member of an existing channel, I want to be able to:
  * Navigate to a list of all members of the channel
  * Have access to the chat of the channel
* As a logged in user, I want to be able to:
  * Navigate to a list of existing channels
### Update Channels
* As an owner of an existing channel, I want to be able to update it:
  * Change the name of the channel
  * Add new members to the channel using a convenient form/window
  * Remove members from the channel
### Delete Channels
* As an owner of an existing channel, I want to be able to delete it. As a consequence:
  * All the members of the channel will no longer be its members.
  * All messages of the channel will be deleted and will not be accessible to its former members. 

## Messages
### Create Message
* As an authorized user, I want to be able to create a chat and send messages.
  * When I'm on my main page:
    * I can select a user and write messages to the user.
    * I can send messages to them live and engage in a conversation.
### Viewing Messages
* As a logged in user, I want to see the messages send to me by other users.
  * When I'm on my main page:
    * I can see all of the direct messages and channels I am a part of and see the messages as soon as I receive them.
      * So that I can engage in a live conversation with another user.
*** Updating Messages
* As a logged in user, I want to be able to edit my messages.
  * When I'm on any of my chats: 
    * I can edit the messages I have sent to other users or channels.
      * So that I can fix any typos or change what I have sent.
### Deleting Messages
* As a logged in user, I want to be able to delete my messages.
  * When I'm on any of my chats:
    * I can select any of my sent messages to delete from the chat.
      * So I can take back anything I have said if I change my mind.

## Threads
### Create Threads
* As a logged in User, I want to be able to...
  * See an option to reply when I hover over a message
   * Reply to a message and see my thread appear below the original message as well as any previous replies
    * See when every reply was created
### Delete Threads
* As a logged in User, I want to be able to...
  * See an option to remove my thread when I hover over it

##Reactions
### Creating reaction
* As a logged in user, I want to be able to add reaction to a message
  * When I’m on the /message/:messageId page:
    * I can choose reaction, and submit it to message
      * So that I can share my thoughts on message
### Deleting reaction
* As a logged in user, I want to be able to delete reaction
  * When I’m on the /message/:messageId page:
    * I can press on reaction, and delete it
      * So that I can share my thoughts on message