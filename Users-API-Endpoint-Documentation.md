# Users

The Users table can be reached via `https://dispatchr-api.herokuapp.com/users`

Each endpoint will be named as follows: __REQUEST function__, where `REQUEST` is the HTTP request type and `function` is the function name.

## GET index
__url:__ `https://dispatchr-api.herokuapp.com/users`

__Description:__ Returns a JSON of all Users.

__Parameters/Usage:__ None

__Sample Return:__ 
```
[
  {
    "id": 1,
    "name": "test_name",
    "username": "test_username",
    "email": "test@test.com",
    "reputation": "0.0",
    "numReviews": 0,
    "address": {
      "id": 1,
      "address": "6969 Test Rd Apt. 6, Goleta CA 93117",
      "latitude": "0.0",
      "longitude": "0.0",
      "created_at": "2017-02-05T20:56:04.428Z",
      "updated_at": "2017-02-05T20:56:04.428Z"
    }
  },
  {
    "id": 2,
    "name": "Bob Smith",
    "username": "bob@smith.com",
    "email": "bob123",
    "reputation": "0.0",
    "numReviews": 0,
    "address": {
      "id": 2,
      "address": "1234 Inspiration Rd, Goleta CA 93117",
      "latitude": "0.0",
      "longitude": "0.0",
      "created_at": "2017-02-06T07:03:22.005Z",
      "updated_at": "2017-02-06T07:03:22.005Z"
    }
  }
]
```

## GET show
__url:__ `https://dispatchr-api.herokuapp.com/users`

__Description:__ Returns a JSON of a specific User with input id.

__Parameters/Usage:__ `https://dispatchr-api.herokuapp.com/users/<USER_ID>`

__Sample Return:__ 
```
JSON returned from https://dispatchr-api.herokuapp.com/users/1

{
  "id": 1,
  "name": "test_name",
  "username": "test_username",
  "email": "test@test.com",
  "reputation": "0.0",
  "numReviews": 0,
  "address": {
    "id": 1,
    "address": "6504 Seville Rd Apt. 6, Goleta CA 93117",
    "latitude": "0.0",
    "longitude": "0.0",
    "created_at": "2017-02-05T20:56:04.428Z",
    "updated_at": "2017-02-05T20:56:04.428Z"
  }
}
```

## GET show_by_email
__url:__ `https://dispatchr-api.herokuapp.com/users/email`

__Description:__ Returns a JSON of a specific User with input email.

__Parameters/Usage:__ `https://dispatchr-api.herokuapp.com/users/email/?email=<EMAIL>`

__Sample Return:__ 
```
JSON returned from https://dispatchr-api.herokuapp.com/users/email/?email=test@test.com

{
  "id": 1,
  "name": "test_name",
  "username": "test_username",
  "email": "test@test.com",
  "reputation": "0.0",
  "numReviews": 0,
  "address": {
    "id": 1,
    "address": "6504 Seville Rd Apt. 6, Goleta CA 93117",
    "latitude": "0.0",
    "longitude": "0.0",
    "created_at": "2017-02-05T20:56:04.428Z",
    "updated_at": "2017-02-05T20:56:04.428Z"
  }
}
```

## GET show_by_username
__url:__ `https://dispatchr-api.herokuapp.com/users/username`

__Description:__ Returns a JSON of a specific User with input username.

__Parameters/Usage:__ `https://dispatchr-api.herokuapp.com/users/username/?username=<USERNAME>`

__Sample Return:__ 
```
JSON returned from https://dispatchr-api.herokuapp.com/users/username/?username=test_username

{
  "id": 1,
  "name": "test_name",
  "username": "test_username",
  "email": "test@test.com",
  "reputation": "0.0",
  "numReviews": 0,
  "address": {
    "id": 1,
    "address": "6504 Seville Rd Apt. 6, Goleta CA 93117",
    "latitude": "0.0",
    "longitude": "0.0",
    "created_at": "2017-02-05T20:56:04.428Z",
    "updated_at": "2017-02-05T20:56:04.428Z"
  }
}
```

## POST login
__url:__ `https://dispatchr-api.herokuapp.com/login`

__Description:__ Log into the application with email and password. Receive an AUTH token.

__Parameters/Usage:__
```
Headers:
Content-Type: application/json
{
	"email": "EMAIL",
	"password": "PASSWORD"
}
```

__Sample Return:__ 
```
{
  "user": {
    "id": 1,
    "name": "test_name",
    "username": "test_username",
    "password_digest": "$2a$10$JgJj7vJzBf//vuJtfVeerOAoRMZNKyli4QxNz0YMCA7eZEZ9ZKiaW",
    "email": "test@test.com",
    "address_id": 1,
    "created_at": "2017-02-05T20:56:04.435Z",
    "updated_at": "2017-02-05T20:56:04.435Z",
    "reputation": "0.0",
    "numReviews": 0
  },
  "auth_token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ1c2VyX2lkIjoxLCJleHAiOjE1NzMwOTI3NTB9.HASK-olLmh8uKOD5DKoP4LYFEEpY3T3x9SDXWc7Ze2s"
}
```

## POST update_reputation
__url:__ `https://dispatchr-api.herokuapp.com/users/reputation`

__Description:__ Update the reputation of a user by inputting their user_id and most recent review score. The users new reputation average will be computed and updated.

__Parameters/Usage:__ `https://dispatchr-api.herokuapp.com/users/reputation/<USERID>/<REVIEWSCORE>`

__Sample Return:__
```
JSON returned from https://dispatchr-api.herokuapp.com/users/reputation/1/5

{
  "id": 1,
  "name": "test_name",
  "username": "test_username",
  "email": "test@test.com",
  "reputation": "5.0",
  "numReviews": 1,
  "address": {
    "id": 1,
    "address": "6504 Seville Rd Apt. 6, Goleta CA 93117",
    "latitude": "0.0",
    "longitude": "0.0",
    "created_at": "2017-02-05T20:56:04.428Z",
    "updated_at": "2017-02-05T20:56:04.428Z"
  }
}
```

## PATCH/PUT update
__url:__ `https://dispatchr-api.herokuapp.com/users/`

__Description:__ Can update name, email, username, or address of user.

__Parameters/Usage:__ 
```
https://dispatchr-api.herokuapp.com/users/<USERID>
Headers:
Content-Type: application/json
{
	"email": "EMAIL",
	"password": "PASSWORD",
    "username": "USERNAME",
    "Address": {
       "address": "ADDRESS"
    }
}
```

__Sample Return:__
```
JSON returned from https://dispatchr-api.herokuapp.com/users/1/ with JSON parameters:
{
    "username": "new_test"
}

{
  "id": 1,
  "name": "test_name",
  "username": "new_test",
  "email": "test@test.com",
  "reputation": "5.0",
  "numReviews": 1,
  "address": {
    "id": 1,
    "address": "6504 Seville Rd Apt. 6, Goleta CA 93117",
    "latitude": "0.0",
    "longitude": "0.0",
    "created_at": "2017-02-05T20:56:04.428Z",
    "updated_at": "2017-02-05T20:56:04.428Z"
  }
}
```

## DELETE destroy
__url:__ `https://dispatchr-api.herokuapp.com/users/`

__Description:__ Deletes a user from the database given a user id.

__Parameters/Usage:__ `https://dispatchr-api.herokuapp.com/users/<USERID>`


__Sample Return:__
```
JSON returned from https://dispatchr-api.herokuapp.com/users/1/ 

{
  "id": 1,
  "name": "test_name",
  "username": "new_test",
  "email": "test@test.com",
  "reputation": "5.0",
  "numReviews": 1,
  "address": {
    "id": 1,
    "address": "6504 Seville Rd Apt. 6, Goleta CA 93117",
    "latitude": "0.0",
    "longitude": "0.0",
    "created_at": "2017-02-05T20:56:04.428Z",
    "updated_at": "2017-02-05T20:56:04.428Z"
  }
}
```