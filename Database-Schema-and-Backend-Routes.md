
<img width="1030" alt="Screenshot 2024-08-20 at 2 56 59 PM" src="https://github.com/user-attachments/assets/e5aee0dc-67a0-4408-9ed0-b0c08ad00086">


# Backend Routes
## Users
`GET /api/users/`
> * Returns the information for all users

`GET /api/users/:id`
> * Returns the information for one user

## Sessions

`GET /api/auth/`
> * Returns the information for the logged in user

`POST /api/auth/signup`
> * Signs a new user up

`POST /api/auth/login`
> * Logs in a user

`DELETE /api/auth/`
> * Logs out a user