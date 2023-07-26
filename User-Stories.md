# User Stories

## Users

### Sign up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in   

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the login form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the login form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent Posts.
      * So that I can easily log out to keep my information secure.

## Posts

### Create Posts

* As a logged in user, I want to be able to create new posts.
  * When I'm on the `/new-post` page:
    * I can create and submit a new post.
      * So that I can share my thoughts with my followers.

### Viewing Posts

* As a logged in _or_ logged out user, I want to be able to view a selection of the most recent posts.
  * When I'm on the `/posts` page:
    * I can view the ten most recently created posts.
      * So that I can read and interact with the thoughts of other users.
  * When I'm on the `/users/:id/posts` page:
    * I can view the profile and posts of any user.

* As a logged in _or_ logged out user, I want to be able to view a specific post and its associated comments and likes.
  * When I'm on the `/posts/:id` page:
    * I can view the content of the post, as well as the associated comments and likes.
      * So that I can read and interact with other users, and add my own comments.

### Updating Posts

* As a logged in user, I want to be able to edit my posts by clicking an Edit button associated with the post anywhere that post appears.
  * When I'm on the `/posts`, `/posts/:id`, or `/users/:id/posts` pages:
    * I can click "Edit" to make permanent changes to posts I have created.
      * So that I can fix any errors I make in my posts.

### Deleting Posts

* As a logged in user, I want to be able to delete my posts by clicking a Delete button associated with the post anywhere that post appears.
  * When I'm on the `/posts`, `/posts/:id`, or `/users/:id/posts` pages:
    * I can click "Delete" to permanently delete a post I have created.
      * So that I can easily remove posts I no longer want.

## Comments

### Create Comments

* As a logged in user, I want to be able to comment on posts.
  * When I'm on the `/posts` or `/posts/:id`  page:
    * I can create and submit a new comment.
      * So that I can share my thoughts on a post.

### Viewing Comments

* As a logged in _or_ logged out user, I want to be able to view the comments on a post.
  * When I'm on the `/posts` or `/posts/:id` page:
    * I can view all of the comments on a post.
      * So that I can read with the thoughts of other users.

### Updating Comments

* As a logged in user, I want to be able to edit my comment by clicking an Edit button associated with the comment on the post that comment appears.
  * When I'm on the `/posts`, `/posts/:id`, or `/users/:id/comments` pages:
    * I can click "Edit" to make permanent changes to comments I have created.
      * So that I can fix any errors I make in my comments.

### Deleting Comments

* As a logged in user, I want to be able to delete my comments by clicking a Delete button associated with the comment on the post that comment appears.
  * When I'm on the `/posts`, `/posts/:id`, or `/users/:id/comments` pages:
    * I can click "Delete" to permanently delete a comment I have created.
      * So that I can easily remove comments I no longer want.

## Likes

### Liking Posts

* As a logged in user, I want to be able to like a post.
  * When I'm on the `/posts`, `/posts/:id`, or `/users/:id/posts` pages:
    * I can click a like button to like the post.

### Unliking Posts

* As a logged in user, I want to be able to unlike a post that I previously Liked.
  * When I'm on the `/posts`, `/posts/:id`, or `/users/:id/posts` pages:
    * I can click the like button again to unlike the post.


## Follows

### Following Users

* As a logged in user, I want to be able to follow another User.
  * When I'm on the `/posts`, `/posts/:id`, or `/users/:id` pages:
    * I can click a follow button to follow the User.

### Unfollowing Users

* As a logged in user, I want to be able to unfollow another User.
  * When I'm on the `/posts`, `/posts/:id`, or `/users/:id` pages:
    * I can click an unfollow button to unfollow the User.

