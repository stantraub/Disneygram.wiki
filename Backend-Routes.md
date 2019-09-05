# Backend Routes

## HTML
* `GET` / `StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users` - returns the user information of displayed pics and for the User Search feature
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `pics`
* `GET /api/pics` - returns relevant pics (filtered by data/params)
* `GET /api/pics/:id` - returns pic
* `POST /api/pics` - posts a pic
* `PATCH /api/pics/:id` - edit a pic
* `DELETE /api/pics/:id` - remove a pic

### `likes`
* `POST /api/pics/:pic_id/likes` - like a pic
* `DELETE /api/pics/:pic_id/likes` - unlike a pic