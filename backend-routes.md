# Backend Routes

## HTML
`GET / StaticPagesController#root`

## API Endpoints

### `users`
* `GET /api/users` - returns the user information of displayed chirps and for the User Search feature
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `posts`
* `GET /api/posts` - returns relevant posts (filtered by data/params)
* `GET /api/posts/:id` - returns post
* `POST /api/posts` - creates a post
* `PATCH /api/posts/:id` - edit a post
* `DELETE /api/posts/:id` - remove a post

### `comments`
* `POST /api/posts/:id/comments` - creates a comment
* `DELETE /api/posts/:id/comments/:comment_id` - remove a comment

### `pictures`
* `POST /api/pictures` - creates a picture
* `DELETE /api/pictures/:id` - remove a picture

### `likes`
* `POST /api/likes` - like a post
* `DELETE /api/likes/:id` - unlike a post

***

Notes:
* Comments are nested within posts
* No views for comments, pictures, and likes, as they will all be tied to post
