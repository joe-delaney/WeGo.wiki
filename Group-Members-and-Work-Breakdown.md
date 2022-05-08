#### Group Members
* Joe Delaney - Technical Lead
* Janice Shih - Frontend Lead
* Nicholas Angleton - Backend Lead
* Harrison Israel - Flex (Frontend / Backend) Engineer

#### Work Breakdown
1. **User Authentication (0.5 days - 1 day)**

   a) Backend
      * User model and validations
      * Login, signup, logout routes

   b) Frontend
      * Frontend routes for login and signup
      * Session actions and reducer
      * Login / Signup components
      * Navigation bar
      * Styling

2. **User Profile (1 day)**

   a) Backend
      * Get a user and update a user in the model
      * Connecting and saving social media accounts

   b) Frontend
      * Frontend route for user profile
      * User actions and user reducer
      * User profile page
        * Main user information
        * Upcoming activities, past activities, and saved activities
        * This could be one component that we update information based upon what the user 
          selects

3. **Activities (1 - 1.5 days)**

    a) Backend
      * Activity model and validations
         * Name, creator_id, description, estimated cost, estimated duration, location, a 
           date, a group / person limit.
         * An activity belongs to a creator.
         * An activity has many group members and has many tags through a joins table with 
           the Tag model.
         * A user has many activities (past and upcoming which we can filter on frontend), 
           saved activities, created activities.
      * Fetch all activities, create an activity, fetch an activity, update an activity, 
         delete an activity

    b) Frontend

      * Frontend routes (‘/’ and potentially ‘/activities/:activityId’)
      * Activity actions and reducer
      * Components
          * Activity index
             * Grid view of activity ‘cards’ that will be shown on the main splash page
          * Activity show modal
             * Will include general information about the activity
             * Will have user information for the activity creator and will allow users to 
               request to join.
             * It will also show a list of all users who have been approved so far.
             * The activity creator should be able to edit the activity details and approve 
               requests from this component.
          * Activity lists and list items on User profile page
             * We should now be able to populate the past, upcoming, and saved activities 
               list on the user profile page.

4. **Location and Filtering (1 day)**

    a) Backend
      * Searching for activities from the model based on filters and queries sent from the 
        frontend. Should have a searching function that takes in various parameters for 
        each filter we have available.
      * Tag model and Joins table
        * We probably want to have a table of possible tags that just have an id and a 
          name. Then we can make these belong to many activities with some sort of joins 
          table, so an activity can have many tags and a tag can also belong to many 
          activities.
        * Will need routes for creating a row in the joins table to subscribe a tag to an 
          activity.
      * Google Maps API implementation, saving activity location to the model and being 
        able to search by location when creating an activity. 

    b) Frontend
      * Search bar component with filters
      * Search actions and updates to activity reducer to reflect the current search 
        results in the activity feed.

5. **Messaging (1 day)**

    a) Backend
      * Message Model
        * Id, group_id (belongs to a message group), text, and timestamps
        * A message belongs to a specific message group
      * Routes for creating a message, fetching messages, updating messages, and deleting messages.
      * Chat group Model
        * Id, timestamps.
        * A chat group has many messages and has many users.
        * A user has many group chats. 
        * We will need a subscription joins table to connect users with chat groups.
      * Routes for creating a group message and deleting a group message. 
      * Websocket implementation for live chat updates.

    b) Frontend
      * Message actions and reducer
      * Chat group actions and reducer
      * Chat group list component 	
      * Chat group show with message feed and message composer

6. **Explore Page (0.5-1 days)**
    * This MVP should not be too bad since we should have all of the activity styling and backend in place.
    * We just need to pull the correct information from APIs and populate our own recommendations.
    * We can create a model for these items that mirrors the activity model.

7. **Friends (1 day)**

    a) Backend
      * Friendship model
        * This will be a joins table to connect users to other users.
        * A user has many friends. 
      * Routes for creating and deleting a friendship

    b) Frontend
      * Add a friends list component to the user profile page.
      * Users should be able to message their friends. 














