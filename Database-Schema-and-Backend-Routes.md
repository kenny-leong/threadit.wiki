

# Database Schema and Backend Routes

## Database Schema
![threadit-schema](https://user-images.githubusercontent.com/47682357/226474102-48b7fe0e-d557-48b6-8670-bf5e19f2296f.png)


## Backend Routes

### Authentication Routes
* POST /api/auth/signup - sign up a new user
* POST /api/auth/login - log in an existing user
* DELETE /api/auth/logout - log out the current user

### User Routes

* POST /api/users - create a new user
* GET /api/users - get all users
* GET /api/users/:id - get a single user by id
* PUT /api/users/:id - update a user by id
* DELETE /api/users/:id - delete a user by id

### Subreddit Routes

* POST /api/subreddits - create a new subreddit
* GET /api/subreddits - get all subreddits
* GET /api/subreddits/:id - get a single subreddit by id
* PUT /api/subreddits/:id - update a subreddit by id
* DELETE /api/subreddits/:id - delete a subreddit by id

### Post Routes

* POST /api/posts - create a new post
* GET /api/posts - get all posts
* GET /api/posts/:id - get a single post by id
* PUT /api/posts/:id - update a post by id
* DELETE /api/posts/:id - delete a post by id

### Comment Routes

* POST /api/posts/:postId/comments - create a new comment on a post
* GET /api/posts/:postId/comments - get all comments on a post
* GET /api/comments/:id - get a single comment by id
* PUT /api/comments/:id - update a comment by id
* DELETE /api/comments/:id - delete a comment by id

### Vote Routes

* POST /api/posts/:postId/upvotes - upvote a post
* POST /api/posts/:postId/downvotes - downvote a post
* POST /api/comments/:commentId/upvotes - upvote a comment
* POST /api/comments/:commentId/downvotes - downvote a comment





