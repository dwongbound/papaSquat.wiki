## Tasks to complete: ##
### Server _(5 hour)_ ###
  - The website will be hosted on AWS.
### Web Interface (Front-end, 15 hours) ###
  - Explore page 
    - Allow users to view workouts sorted in the order of upvotes. The upvotes/downvotes will be updated live. Only logged in users will be able to upvote or downvote.
    - Each workout post shows the title, category, author, votes, and description. Logged in users can upvote posts, but guests cannot. 
    - At the corner of the screen, there will be a “Create Workout” button. If the user is logged in, they are prompted to the Create Workout page, where they can fill out a form to create a workout. If the user is not logged in, they are prompted to create an account via a popup through OAuth.
    - Use JavaScript to create workout event nodes and dynamically add them to the page.
  - Login screen (OAuth) (2 hours)
    - Allows the user to sign in with their Google account; if they don’t have one they can create one in the pop-up page. 
  - Workout Detail
    - Clicking on a workout from the Explore page will open up a new description page that will display, in addition to the title, the category, author, votes, description (under the title) and a thorough description of the workout. This page will also include a return button to return to the Explore page on the top left corner.
  - Create Workout
    - This workout page will have empty fields where the user can create a workout. The fields will be: Title, description, category, and caption. (Caption will have a character cap of around 50, description has no limit)
    - The data will be validated, and they will not be able to create the workout until they fill out required fields.
### Backend (11 hours) ###
- Login Functionality (Back-end/Front-end, 3 hours)
  - We will use OAuth to implement the login functionality.
  - Everytime a user logs in, the backend will check if the user is in our table. If it is, it will return that user object. If it isn’t, it will create a new user and return that object.
  - The frontend will store that user object as a state, and pass it as a parameter every time the user does a POST request.
- Workout Creation (Back-end, 3 hours)
  - Workouts will be created through the form for logged-in users on the Create Workout page. 
  - The page will be connected to a back-end function that adds the workout to the database (with Java Spring Boot).
- Workout Listing (Back-end, 5 hours)
  - Depending on the query parameters, will return:
    - A list of workout events in descending order (can be by a specific category, gender, or both)
    - A list of all the workout events by the current user
