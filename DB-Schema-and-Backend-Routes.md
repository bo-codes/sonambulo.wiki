# Database Schema and Backend Routes

<img width="858" alt="Screen Shot 2022-08-02 at 9 14 14 AM" src="https://user-images.githubusercontent.com/99310710/182462389-88a3c601-649a-44b9-8cc4-2554c049c35b.png">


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

#### Create Post

* Route: "/api/posts/"
* Method: "POST"

#### Upload Image

* Route: "/api/images/"
* Method: "POST"

#### Get Posts

* Route: "/api/posts/"
* Method: "GET"

#### Update Event

* Route: "/api/posts/:post_id"
* Method: "PUT"

#### Delete Event

* Route: "/api/posts/:post_id"
* Method: "DELETE"


### Comments

#### Update Comment

* Route: "/api/comments/:comment_id"
* Method: "PUT"

#### Delete Comment

* Route: "/api/comments/:comment_id"
* Method: "DELETE"


