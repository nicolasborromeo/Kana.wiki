# API-Routes
* This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.
* Backend uses the following api routes, each route should be proceeded with '/api'

## Users

### Get Current User:

* Method: GET
* URL: /api/auth
* Returns information about the current logged-in user or null if no user is logged in.

### Log In User:

* Method: POST
* URL: /api/auth/login
* Requires credential (email or username) and password in the request body.
* Returns user information upon successful login.

### Logout a User
* Method: GET
* URL: /api/auth/logout
* Logouts the current User 

### Sign Up User:

* Method: POST
* URL: /api/signup
* Creates a new user and logs them in.
* Requires firstName, lastName, email, username, and password in the request body.


## Avatars
User must be logged in

### Get User's Avatar
* Method: GET
* URL: /api/avatars/current
* Returns the current user's Avatar

### Create Users Avatar Upon Sign Up
* Method: POST
* URL: /api/avatars
* Creates a new user and logs them in.
* Requires Body, Head, Eye, Mouth, Antennae, Neck, Ear, and Nose choices in the request body.

### Updates User's Avatar
* Method: PUT
* URL: /api/avatars
* Edits the current user's Avatar

### Deletes User's Avatar
* Method: Deletes
* URL: /api/avatars
* Deletes the current user's Avatar


## Avatar Parts

### Get all Body options
* Method: GET
* URL: /api/parts/bodies
* Gets all the body options to build the avatar

### Get all Head options
* Method: GET
* URL: /api/parts/heads
* Gets all the head options to build the avatar

### Get all Eyes options
* Method: GET
* URL: /api/parts/eyes
* Gets all the eyes options to build the avatar

### Get all Mouth options
* Method: GET
* URL: /api/parts/mouths
* Gets all the mouth options to build the avatar

### Get all Antennae options
* Method: GET
* URL: /api/parts/antennas
* Gets all the antennas options to build the avatar

### Get all Neck options
* Method: GET
* URL: /api/parts/necks
* Gets all the neck options to build the avatar

### Get all Ear options
* Method: GET
* URL: /api/parts/ears
* Gets all the ear options to build the avatar

### Get all Nose options
* Method: GET
* URL: /api/parts/noses
* Gets all the nose options to build the avatar

### Get all Background options
* Method: GET
* URL: /api/parts/background
* Gets all the backgrounds options to build the avatar


## Habits
### Get All User's Habits:
User must be logged in

* Method: GET
* URL: /api/habits/current
* Returns all the habits of the current user.


### Create New Habit:
User must be logged in

* Method: POST
* URL: /api/habits
* Creates a new habit for the current user. 
* Requires a title


### Edit a Habit:
User must be logged in

* Method: PUT
* URL: /api/habits/:habitId
* Edits a new habit for the current user. 
* Requires a title


### Delete a Habit:
User must be logged in

* Method: DELETE
* URL: /api/habits/:habitId
* Deletes a habit for the current user. 



## Dailies

### Get All User's Dailies:
User must be logged in

* Method: GET
* URL: /api/dailies/current
* Returns all the dailies of the current user.


### Create New Daily:
User must be logged in

* Method: POST
* URL: /api/dailies
* Creates a new daily for the current user. 
* Requires a title


### Edit a Daily:
User must be logged in

* Method: PUT
* URL: /api/dailies/:dailyId
* Edits a new daily for the current user. 
* Requires a title


### Delete a Daily:
User must be logged in

* Method: DELETE
* URL: /api/dailies/:dailyId
* Deletes a daily for the current user. 




## To-Dos

### Get All User's To-Dos:
User must be logged in

* Method: GET
* URL: /api/todos/current
* Returns all the current user's to-dos.


### Create New To-Dos:
User must be logged in

* Method: POST
* URL: /api/todos
* Creates a new todos for the current user. 
* Requires a title


### Edit a To-Do:
User must be logged in

* Method: PUT
* URL: /api/todos/:todoId
* Edits a new To-Do for the current user. 
* Requires a title


### Delete a To-Do:
User must be logged in

* Method: DELETE
* URL: /api/todos/:todoId
* Deletes a To-Do for the current user. 

## Inventory

### Get User's Inventory
User must be logged in

* Method:GET
* URL: /api/inventory/current
* Returns all the current user's items.

### Post Item to User's Inventory
User must be logged in

* Method:POST
* URL: /api/inventory
* Creates an item for current user.

### Update Item to User's Inventory
User must be logged in

* Method:Update
* URL: /api/inventory/:itemId
* Updates an item for current user.

### Delete Item From User's Inventory
User must be logged in

* Method:Delete
* URL: /api/inventory/:itemId
* Deletes an item for current user.

## Rewards

User must be logged in

### Get User's Rewards
User must be logged in

* Method:GET
* URL: /api/rewards/current
* Returns all the current user's rewards.

### Create Reward For User
User must be logged in

* Method:POST
* URL: /api/rewards
* Creates a reward for current user.

### Update Reward For User
User must be logged in

* Method:Update
* URL: /api/rewards/:rewardId
* Updates a reward for current user.

### Delete Reward For User
User must be logged in

* Method:Delete
* URL: /api/rewards/:rewardId
* Deletes a reward for current user.


