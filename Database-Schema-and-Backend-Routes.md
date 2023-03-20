

# Database Schema and Backend Routes

## Database Schema
![threadit-schema](https://user-images.githubusercontent.com/47682357/226485248-0294de75-5d72-4a80-8ac1-e130bf223a91.png)


### Schema Explanation:
This schema makes sense because it follows a relational database structure that provides a clear and organized way to store and manage data for a Reddit clone.

* The Users table stores information about each user including their username, email, and password, and uses a unique id as a primary key.

* The Subreddits table stores information about each subreddit including its name, description, creation timestamp, and creator's id. The creator_id field is a foreign key that references the id field in the Users table, allowing us to easily link subreddits to their creators.

* The Posts table stores information about each post including its title, content, creation timestamp, author's id, and subreddit's id. The author_id and subreddit_id fields are foreign keys that reference the id fields in the Users and Subreddits tables, respectively. The upvotes and downvotes fields store the number of upvotes and downvotes for each post.

* The Comments table stores information about each comment including its content, creation timestamp, author's id, and post's id. The author_id and post_id fields are foreign keys that reference the id fields in the Users and Posts tables, respectively. The upvotes and downvotes fields store the number of upvotes and downvotes for each comment.

* The Votes table stores information about each vote including its type, creation timestamp, user's id, and either the post's id or comment's id that the vote is associated with. The user_id field is a foreign key that references the id field in the Users table, while the post_id and comment_id fields are foreign keys that reference the id fields in the Posts and Comments tables, respectively. This table allows us to track and manage votes made by users on both posts and comments.

* Overall, this schema provides a logical and efficient way to store and manage data for a Reddit clone, allowing us to easily link users, subreddits, posts, comments, and votes together while maintaining data integrity and ensuring efficient querying.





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





