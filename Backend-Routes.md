# API-Routes

Ramble uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Posts

* All users can view the most recent posts on their feed, as well as a specific post by id, and the posts on a users profile.

  * `GET /api/posts`
  * `GET /api/posts/:postId`
  * `GET /api/users/:userId/posts`

* A logged in user may create their own post, adding to the recent posts without causing a refresh/redirect.

  * `POST /api/posts`

* A logged in user may edit their own post, with visible changes without causing a refresh/redirect.

  * `PUT /api/posts/:postId`

* A logged in user may delete one of their own posts, removing it from the list of visible posts without causing a refresh/redirect.

  * `DELETE /api/posts/:postId`

## Comments

* A logged in or logged out user can view comments on a post.

  * `GET /api/posts/:postId/comments`

* A logged in user can comment on a post, adding to list of visible comments.

  * `POST /api/posts/:postId/comments`

* A logged in user can edit their comment on a post, changing it in the list of visible comments without causing a refresh.

  * `PUT /api/posts/:postId/comments/:commentId`

* A logged in user can delete their own comment from a post, removing it from the list of visible comments without causing a refresh/redirect.

  * `DELETE /api/posts/:postId/comments/:commentId`

## Follows

* A logged in user can follow or unfollow another user with visual confirmation without causing a refresh/redirect.

  * `POST /api/users/:userId/followers/`
  * `DELETE /api/users/:userId/followers/:followerId`

## Likes

* All users can view the likes visible on a post.

* All users can view the list of users who have liked a post.

* A logged in user can like or unlike a post with visible confirmation without causing a refresh/redirect.

  * `GET /api/posts/:postId/likes`
  * `POST /api/posts/:postId/likes`
  * `DELETE /api/posts/:postId/likes/:likeId`



