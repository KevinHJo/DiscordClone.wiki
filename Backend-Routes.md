# HTML
+ `GET /` `StaticPagesController#root`

# API Endpoints

### `users`
+ `GET /api/users` - returns the user information`
+ `POST /api/users` - create new user
+ `DELETE /api/users/:id` - delete user

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `servers`
+ `GET /api/servers` - returns all server information
+ `GET /api/servers/:id` - returns specific server
+ `POST /api/servers` - create a server
+ `PATCH /api/servers/:id` - edit a server
+ `DELETE /api/servers/:id` - remove a server

### `channels`
+ `GET /api/channels` - returns all channels
+ `GET /api/channels/:id` returns channel
+ `POST /api/channels` - create a channel
+ `PATCH /api/channels/:id` - edit a channel
+ `DELETE /api/channels/:id` - remove a channel

### `post`
+ `GET /api/posts` - returns relevant posts (filtered by `data`/`params`)
+ `GET /api/posts/:id` - returns post
+ `POST /api/posts` - creates a post
+ `PATCH /api/posts/:id` - edit a post
+ `DELETE /api/posts/:id` - remove a post
