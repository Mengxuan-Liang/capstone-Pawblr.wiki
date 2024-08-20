
<img width="1030" alt="Screenshot 2024-08-20 at 2 56 59 PM" src="https://github.com/user-attachments/assets/e5aee0dc-67a0-4408-9ed0-b0c08ad00086">


# Backend Routes
## Users
`GET /api/users/`
> * Returns the information for all users

`GET /api/users/:id/`
> * Returns the information for one user

## Sessions

`GET /api/auth/`
> * Returns the information for the logged in user

`POST /api/auth/signup/`
> * Signs a new user up

`POST /api/auth/login/`
> * Logs in a user

`DELETE /api/auth/`
> * Logs out a user

## Posts

`GET /api/dumposts/`
> * Returns all posts

`GET /api/blog/`
> * Returns posts belongs to current user

`POST /api/new/`
> * Create a new post

`PUT /api/blog/`
> * Edit a post

`DELETE /api/blog/`
> * Delete a post

## Comments

`GET /api/dumposts/`
> * Returns all comments belong to a post

`POST /api/dumposts/`
> * Create a new comment

`PUT /api/dumposts/`
> * Edit a comment

`DELETE /api/dumposts/`
> * Delete a comment

## Likes

`GET /api/likes/`
> * Returns all posts the current user likes

`POST /api/dumposts/`
> * like a post

`DELETE /api/dumposts/` or `DELETE /api/likes/`
> * unlike a post

## Follows

`GET /api/follow/`
> * Returns a list of users the current user follows

`POST /api/users/:id/`
> * follow a user

`DELETE /api/users/:id/` or `DELETE /api/follow/`
> * unfollow a user

## Labels

`GET /api/dumposts/` or `GET /api/blog/`
> * Returns labels associated with posts

`POST /api/blog/`
> * Create a new label

`PUT /api/blog/`
> * Edit a label

`DELETE /api/blog/`
> * Delete a label