# Backend Routes

## HTML
* `GET / StaticPagesController#root`

## API Endpoints

### `users`
* `GET /api/users` -> should show the blogs on the feed
* `POST /api/users` -> should show sign up page

### `session`
* `POST /api/session` -> should log in user
* `DELETE /api/session` -> should log out user

### `blogs`
* `GET /api/blogs` -> should return all blogs
* `GET /api/blogs/:id` -> should return a blog
* `POST /api/blogs` -> should create a blog
* `PATCH /api/blogs/:id` -> should edit/update a blog
* `DELETE /api/blogs/:id` -> should remove a blog

### `likes`
* `POST /api/blogs/:blogId/likes` -> the user likes a blog
* `DELETE /api/blogs/:blogId/likes` -> the user unlikes a blog

### `follows`
* `POST /api/blogs/:blogId/follows` -> the user follows a blog "thread"
* `DELETE /api/blogs/:blogId/follows` -> the user unfollows a blog "thread"

Notes:
* `likes` does not need a `GET` route since `/api/blogs/show.json.jbuilder` view will be rendered
* `follows` does not need a `GET` route either since the show view will be rendered also