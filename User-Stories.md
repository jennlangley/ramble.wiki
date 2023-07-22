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
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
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
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.

## Posts

### Create Posts

* As a logged in user, I want to be able to create new Posts.
  * When I'm on the `/new-post` page:
    * I can create and submit a new Post.
      * So that I can share my thoughts with my followers.

### Viewing Posts

* As a logged in _or_ logged out user, I want to be able to view a selection of the most recent Posts.
  * When I'm on the `/posts` page:
    * I can view the ten most recently created Posts.
      * So that I can read and interact with the thoughts of other users.

* As a logged in _or_ logged out user, I want to be able to view a specific Post and its associated comments and likes.
  * When I'm on the `/post/:id` page:
    * I can view the content of the Post, as well as the associated comments and likes.
      * So that I can read and interact with other users, and add my own comments.

### Updating Posts

* As a logged in user, I want to be able to edit my Posts by clicking an Edit button associated with the Post anywhere that Post appears.
  * When I'm on the `/posts`, `/posts/:id`, or `/users/:id/posts` pages:
    * I can click "Edit" to make permanent changes to Posts I have created.
      * So that I can fix any errors I make in my Posts.

### Deleting Posts

* As a logged in user, I want to be able to delete my Posts by clicking a Delete button associated with the Post anywhere that Post appears.
  * When I'm on the `/posts`, `/posts/:id`, or `/users/:id/posts` pages:
    * I can click "Delete" to permanently delete a Post I have created.
      * So that I can easily remove Posts I no longer want.

## Comments

### Create Comments

* As a logged in user, I want to be able to Comment on Posts.
  * When I'm on the `/posts/` page:
    * I can create and submit a new Comment.
      * So that I can share my thoughts on a Post.

### Viewing Comments

* As a logged in _or_ logged out user, I want to be able to view the Comments of any Post.
  * When I'm on the `/posts` page:
    * I can view all of the Comments to a Post.
      * So that I can read with the thoughts of other users.

### Updating Comments

* As a logged in user, I want to be able to edit my Comment by clicking an Edit button associated with the Comment on the Post that Comment appears.
  * When I'm on the `/posts`, `/posts/:id`, or `/users/:id/comments` pages:
    * I can click "Edit" to make permanent changes to Comments I have created.
      * So that I can fix any errors I make in my Comments.

### Deleting Comments

* As a logged in user, I want to be able to delete my Comments by clicking a Delete button associated with the Comment on the Post that Comment appears.
  * When I'm on the `/posts`, `/posts/:id`, or `/users/:id/Comments` pages:
    * I can click "Delete" to permanently delete a Comment I have created.
      * So that I can easily remove Comments I no longer want.
