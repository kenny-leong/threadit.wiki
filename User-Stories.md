# Reddit Clone User Stories

## Users
### Sign Up
As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.

**Acceptance Criteria**
* A clearly laid out sign-up form with fields for email, username, and password.
* Upon successful completion of the sign-up form, the user should be logged in and able to access the site's functionality.
* If the user enters invalid data on the sign-up form, the website should inform the user of the validations they failed to pass and repopulate the form with their valid entries (except the password).

### Log In
As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.

**Acceptance Criteria**
* A clearly laid out log-in form with fields for email and password.
* Upon successful completion of the log-in form, the user should be logged in and able to access the site's functionality.
* If the user enters invalid data on the log-in form, the website should inform the user of the validations they failed to pass and repopulate the form with their valid entries (except the password).

### Demo User
As an unregistered and unauthorized user, I want an easy-to-find and clear button on both the sign-up and log-in pages to allow me to visit the site as a guest without signing up or logging in.

**Acceptance Criteria**
* A clearly labeled "Demo User" button on the sign-up and log-in pages.
* Clicking on the "Demo User" button should log the user in and grant them access as a normal user.

### Log Out
As a logged-in user, I want to log out via an easy-to-find log-out button on the navigation bar.

**Acceptance Criteria**
* An easy-to-find log-out button on the navigation bar.
* Clicking on the log-out button should log the user out and redirect them to the homepage.

## Subreddits

### Create Subreddit
As a logged-in user, I want to be able to create a new subreddit.

**Acceptance Criteria**
* A clearly laid out "New Subreddit" page with fields for the subreddit name and description.
* Upon submitting the new subreddit, the subreddit should be added to the site for others to view.

### View Subreddits
As a logged-in or logged-out user, I want to be able to view a selection of the most popular subreddits on the site.

**Acceptance Criteria**
* A page displaying the ten most popular subreddits on the site.
* Each subreddit should display the name, description, and the number of posts and users subscribed to the subreddit.

### View Subreddit
As a logged-in or logged-out user, I want to be able to view a specific subreddit and its associated posts.

**Acceptance Criteria**
* A page displaying a specific subreddit and its associated posts.
* Each post should display the username, post title, post content, and a timestamp.
* The number of upvotes/downvotes should be displayed for each post.

### Update Subreddit
As a logged-in user, I want to be able to edit my subreddits by clicking an "Edit" button associated with the subreddit anywhere that subreddit appears.

**Acceptance Criteria**
* An "Edit" button associated with each subreddit that the user has created.
* Upon clicking the "Edit" button, the user should be taken to a page where they can make permanent changes to the subreddit.
* Upon submitting the edited subreddit, the updated subreddit should be added to the site for others to view.

### Delete Subreddit
As a logged-in user, I want to be able to delete my subreddits by clicking a "Delete" button associated with the subreddit anywhere that subreddit appears. By clicking the delete button, it also deletes all posts and comments associated with the deleted subreddit.

**Acceptance Criteria**
* A "Delete" button associated with each subreddit that the user has created.
* By clicking the delete button, it also deletes all posts and comments associated with the deleted subreddit.

## Posts
### Create Post
As a logged-in user, I want to be able to create a new post on the subreddit.

**Acceptance Criteria**
* A clearly laid out "New Post" page with fields for the post title and content.
* Upon submitting the new post, the post should be added to the subreddit for others to view.

### View Posts
As a logged-in or logged-out user, I want to be able to view a selection of the most recent posts on the subreddit.

**Acceptance Criteria**
* A page displaying the ten most recently posted posts on the subreddit.
* Each post should display the username, post title, post content, and a timestamp.
* As a logged-in or logged-out user, I want to be able to view a specific post and its associated comments and upvotes/downvotes.
* A page displaying a specific post and its associated comments and upvotes/downvotes.
* Each comment should display the username, comment content, and a timestamp.
* The number of upvotes/downvotes should be displayed for each post.

### Update Post
As a logged-in user, I want to be able to edit my posts by clicking an "Edit" button associated with the post anywhere that post appears.

**Acceptance Criteria**
* An "Edit" button associated with each post that the user has posted.
* Upon clicking the "Edit" button, the user should be taken to a page where they can make permanent changes to the post.
* Upon submitting the edited post, the updated post should be added to the subreddit for others to view.

### Delete Post
As a logged-in user, I want to be able to delete my posts by clicking a "Delete" button associated with the post as long as the post belongs to me. It will also delete any comments associated with that post.

**Acceptance Criteria**
* A "Delete" button associated with each post that the user has posted.
* * By clicking the delete button, it also deletes the comments associated with the deleted post.


