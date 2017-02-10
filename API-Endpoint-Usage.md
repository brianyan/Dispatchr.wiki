This page will show how to use the Dispatchr API.

# Users

The Users table can be reached via `https://dispatchr-api.herokuapp.com/users`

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

__Parameters/Usage:__ `https://dispatchr-api.herokuapp.com/users/:id`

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

