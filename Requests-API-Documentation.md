# Requests
This page describes any endpoints related to the Requests table.

The Requests table can be reached via `https://dispatchr-api.herokuapp.com/requests`

The Requests table __requires authentication__ via token in order to access. When making requests to this table, please include `Authorization: <AUTH_TOKEN_HERE>` in the header.

Each endpoint will be named as follows: __REQUEST function__, where `REQUEST` is the HTTP request method and `function` is the function name.

## GET index
__url:__ `https://dispatchr-api.herokuapp.com/requests`

__Description:__ Returns a JSON of all requests.

__Parameters/Usage:__ 
```
Headers:
Authorization: <AUTH_TOKEN_HERE>
```

__Sample Return:__ 
```
[
  {
    "id": 2,
    "user": {
      "id": 1,
      "name": "test_name",
      "username": "new_test",
      "password_digest": "$2a$10$JgJj7vJzBf//vuJtfVeerOAoRMZNKyli4QxNz0YMCA7eZEZ9ZKiaW",
      "email": "test@test.com",
      "address_id": 1,
      "created_at": "2017-02-05T20:56:04.435Z",
      "updated_at": "2017-02-10T02:44:35.957Z",
      "reputation": "5.0",
      "numReviews": 1
    },
    "hero_id": 1,
    "status": 1,
    "expiration_date": "0005-02-17T00:00:00.000Z",
    "request_items": [
      {
        "id": 2,
        "request_id": 2,
        "item": {
          "id": 2,
          "name": "Chips",
          "created_at": "2017-02-05T20:59:22.587Z",
          "updated_at": "2017-02-05T20:59:22.587Z"
        },
        "max_price": "10.0",
        "quantity_description": "20"
      }
    ]
  },
  {
    "id": 1,
    "user": {
      "id": 1,
      "name": "test_name",
      "username": "new_test",
      "password_digest": "$2a$10$JgJj7vJzBf//vuJtfVeerOAoRMZNKyli4QxNz0YMCA7eZEZ9ZKiaW",
      "email": "test@test.com",
      "address_id": 1,
      "created_at": "2017-02-05T20:56:04.435Z",
      "updated_at": "2017-02-10T02:44:35.957Z",
      "reputation": "5.0",
      "numReviews": 1
    },
    "hero_id": null,
    "status": 0,
    "expiration_date": "0005-02-17T00:00:00.000Z",
    "request_items": [
      {
        "id": 1,
        "request_id": 1,
        "item": {
          "id": 1,
          "name": "Candy",
          "created_at": "2017-02-05T20:58:45.041Z",
          "updated_at": "2017-02-05T20:58:45.041Z"
        },
        "max_price": "10.0",
        "quantity_description": "3"
      }
    ]
  }
]
```

## POST sign_up
__url__: `https://dispatchr-api.herokuapp.com/sign_up`

__Description:__ Signup up for the application. Receive an AUTH token.

__Parameters/Usage:__ 
```
Headers:
Content-Type: application/json

{
  "name":"test_name2",
  "email": "test2@test.com",
  "username": "test_username",
  "password": "test_pass",
  "address": {
    "address": "6969 Test Rd Apt. 6, Goleta CA 93117",
    "latitude": 0,
    "longitude": 0
  }
  
}
```

__Sample Return__:
```
{
  "user": {
    "id": 4,
    "name": "test_name2",
    "username": "test_username",
    "password_digest": "$2a$10$pschO83GZbimLCcflXzot.ZOmPlU2KqrzUxtej.4UFoWbQPd3PmOO",
    "email": "test2@test.com",
    "address_id": 4,
    "created_at": "2017-02-10T02:52:50.103Z",
    "updated_at": "2017-02-10T02:52:50.103Z",
    "reputation": "0.0",
    "numReviews": 0
  },
  "auth_token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ1c2VyX2lkIjo0LCJleHAiOjE1NzMwOTUxNzB9.1sZ5bMLJtF72F9FtD5QB6ACSxLTPPXmCGp4sfrd4fP0"
}
```