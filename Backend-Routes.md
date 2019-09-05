# Backend Routes

## HTML
* `GET` / `StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users` - returns all users and their information
* `GET /api/users/:id` - return information on a user
* `POST /api/users` - sign up
* `PATCH /api/users`- edit information on existing user's profile

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `posts`
* `GET /api/posts` - returns all posts posted by users the user is following
* `GET /api/posts/:id` - returns specific post
* `GET /api/users/:id/posts` - return all posts made by a specific user
* `POST /api/posts` - creates a post
* `PATCH /api/posts/:id` - edit a post
* `DELETE /api/posts/:id` - remove a post

### `likes`
* `POST /api/posts/:post_id/likes` - like a post
* `DELETE /api/posts/:post_id/likes/:like_id` - unlike a post

### `comments`
* `POST /api/posts/:post_id/comments` - comment on a post
* `DELETE /api/posts/:post_id/comments/:comment_id` - delete a comment on a post

