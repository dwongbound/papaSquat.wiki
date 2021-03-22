### Idea ###
- Workout tracker
  - Web app because you can update from any device with a login
    - Use google sign in api - OAuth
  - Use MySQL for storing data 
  - Search users and compare tasks 
  - Blog feed with upvotes/downvotes
-Look into:
  - Java Spring Boot (java backend framework)

### Concept ###
- Our group enjoys working out and exercising, but have struggled to find workout plans. We aim to make a workout blog planner database where anyone can share a workout they enjoy. Users will be able to vote for their favorite workouts and rank them based on votes. Implementing the workout database as a web application would allow for users to access and update from any device.

### Basic Features ###
- Users can post blogs about their workouts
- Workouts can be upvoted or downvoted
- Workouts can be viewed on the main page
- Logged in users can create workouts & upvote/downvote them
- Guest users can view workouts but cannot create/upvote/downvote them
- Upvotes and downvotes are updated live (multithreading)
- Workouts have tags (specified by us)
