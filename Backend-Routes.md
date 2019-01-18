# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users/:id` - returns the user's information
+ `POST /api/users` - sign up
+ `PATCH /api/users/:id` - edit user information

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `videos`
+ `GET /api/videos` - returns relevant videos (filtered by `data`/`params`)
+ `GET /api/videos/:id` - returns video
+ `POST /api/videos` - creates a video
+ `PATCH /api/videos/:id` - edit a video
+ `DELETE /api/videos/:id` - remove a video

### `channels`
+ `GET /api/channels` - returns relevant channels (filtered by `data`/`params`)
+ `GET /api/channels/:id` - returns channel
+ `POST /api/channels` - creates a channel
+ `PATCH /api/channels/:id` - edit a channel
+ `DELETE /api/channels/:id` - remove a channel

### `subscriptions`
+ `POST /api/users/:user_id/subscriptions/:channel_id` - subscribe user to channel
+ `DELETE /api/users/:user_id/subscriptions/:channel_id` - remove user from subscription

### `channels`
+ `GET /api/videos/:video_id/comments` - returns relevant comments for video
+ `POST /api/videos/:video_id/comments` - creates a comment on video
+ `PATCH /api/comments/:id` - edit a comment
+ `DELETE /api/comments/:id` - remove a comment

### `likes`
+ `POST /api/videos/:video_id/likes` - like or dislike video
+ `DELETE /api/videos/:video_id/likes` - unlike or undislike video
+ `POST /api/comments/:comment_id/likes` - like or dislike comment
+ `DELETE /api/comments/:comment_id/likes` - unlike or undislike comment


Note: likes does not include a `GET` route because we will have these routes render the `api/videos/show.json.jbuilder` view. See [Sample State](https://github.com/AdamYLiang/toobU/wiki/Sample-State-Shape).