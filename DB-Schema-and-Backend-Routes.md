# Database Schema and Backend Routes

## Database Schema

## Backend Routes

### Users

#### Log In

* Route: "/api/auth/login"
* Method: "POST"

#### Log Out

* Route: "/api/auth/logout"
* Method: "GET"

#### Update User

* Route: "/api/auth/dashboard/:user_id"
* Method: "PUT"

#### Delete Account

* Route: "/api/auth/dashboard/:user_id"
* Method: "DELETE"

### Posts

#### Create Event

* Route: "/api/events/"
* Method: "POST"

#### Upload Image

* Route: "/api/images/"
* Method: "POST"

#### Get Events

* Route: "/api/events/"
* Method: "GET"

#### Update Event

* Route: "/api/events/:event_id"
* Method: "PUT"

#### Delete Event

* Route: "/api/events/:event_id"
* Method: "DELETE"


### Comments

PUT /api/comments/:id

* Edits a comment

DELETE /api/comments/:id

* Deletes a comment


