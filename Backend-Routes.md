# HTML
+ `GET /` `StaticPagesController#root`

# API Endpoints

### `servers`
+ `GET /api/servers` - returns server information

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `post`
+ `GET /api/posts` - returns relevant posts (filtered by `data`/`params`)
+ `GET /api/posts/:id` - returns post
+ `POST /api/posts` - creates a chirp
+ `PATCH /api/posts/:id` - edit a chirp
+ `DELETE /api/posts/:id` - remove a chirp
