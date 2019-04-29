### Frontend Routes
* `/signup`
* `/login`
* `/users/:id` - user show page
* `/main` - activities feed & homepage
* `/routes` - user's routes
* `/routes/new` - create route
* `/activities/new` - create activity

### Backend Routes

**Users**
* `GET /api/users` - returns all users (to be used for bonus newsfeed/friends feature)
* GET `/api/users/:id` - returns single user information
* POST `/api/users` - creates new user

**Routes**
* GET `/api/routes` - returns routes for current user
* POST `/api/routes` - create new route
* DELETE `/api/routes/delete/:id` - deletes specified route

**Activities**
* GET `/api/activities` - returns activities for current user
* POST `/api/activities` - create new route
* DELETE `/api/routes/delete/:id` - deletes specified activity

**Waypoints**
* GET `/api/waypoints` - returns waypoints for current user
* POST `/api/waypoints` - creates new waypoint for route

**Photos**
* GET `/api/photos` - returns photos for current user
* POST `/api/photos` - creates new photo for current user



