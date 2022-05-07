### 1. User Authentication
* Users will be able to sign up for a new account, log in to an existing account, and log out of their account.
* Users will have the option to log in to a demo account to try the application without creating a new account.
* Users will be able to browse activities while logged out, but will not be able to interact with other users or sign up  / save activities 
  without signing in.
* **Bonus:** Users will need to verify their account with Facebook, which will serve as a security measure on the site. 

### 2. User Profile (CRUD)
* Upon sign up, users will be asked to fill out a short form with their information and interests. This information will be public to other 
  users to allow them to determine whether or not they are a good match. Users will be able to update this information at any time from their 
  profile page.
* Users will have a list of activities they have been on or are going to. Users can save activities that they are interested in, but have not 
  yet requested to go. 
* Users will also receive a thumbs up or thumbs down after an activity to let other users know if they are respectful. There will also be a 
  button and form to report a user.
* **Bonus:** Users will be able to link their social media accounts to serve as extra verification.

### 3. Activities (CRUD)
* All activities will appear in the activity feed where users can browse, save, or select activities they are interested in. 
* Users will be able to create new activities and add them to the main feed. Activities will have a name, description, estimated cost, 
 estimated duration, location, a date, a group / person limit, and tags. 
* The creator of the activity will be able to approve other users to join, edit activity details, and close the activity when they have found 
  the people they want to come.
* Users will be able to click on an activity in the feed to bring up the activity show page. From the show page, users will be able to request 
  to join the activity or save the activity for later. The activity show details will be shown on a modal.  
* Each activity will keep track of the approved users and will no longer show up in feed when the user closes it, the date passes, or the 
  maximum number of group members has been reached. 
* Users will be able to exit the group and/or creators can cancel the activity.

### 4. Location Services and Filtering
* The app will use google maps API and location services to identify where the current user is located and show them relevant activities in 
  their area.
* Users should be able to search and filter for activities (both recommended by us or posted by other users) by a variety of metrics including 
  cost, location, duration, number of members, tags, etc. 

### 5. Messaging / Chat (CRUD)
* Users will be able to message users after requesting to join an activity. This is where users can ask each other questions and decide if 
  they should move forward.
* A group message will also be created automatically for approved group members.
* Users should be able to create new messages, edit messages, and delete messages. 
* Chat should be implemented using web sockets in order for messages to show up in real time for all users within the group.

### 6. Explore page
* The explore feed will be similar to the main activity feed except the activities presented will be suggestions based on popular events / 
  activities in the area (sourced via TripAdvisor / EventBrite) and suggestions from our team (i.e. playing basketball). This will serve as 
  inspiration for users who do not know what they want to do.
* Users should be able to select an activity from the explore feed and immediately be redirected to the create activity page where they can 
  create a group around the activity they selected.

### 7. Friends (Followers) (CRUD)
* Users will be able to send friend requests to other users. Friends will always be able to message one another and can follow the activities 
  they have saved, gone to, or plan to go to.
* This will serve as a good platform for users to stay in touch after a positive activity experience. 
* A user can make private activities with their friends that will not show up in the main feed. 
* **Bonus:** Users can also follow tags to see what is happening with those. 
