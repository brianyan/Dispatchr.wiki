# Requests
This page describes any endpoints related to the Requests table.

The Requests table can be reached via `https://dispatchr-api.herokuapp.com/requests`

The Requests table __requires authentication__ via token in order to access. When making requests to this table, please include `Authorization: <AUTH_TOKEN_HERE>` in the header.

Each Request has an associated `status`. The default is 0.
```
0 -> An unaccepted request
1 -> An accepted (by hero) request
2 -> A fully completed request
```

Each endpoint will be named as follows: __REQUEST function__, where `REQUEST` is the HTTP request method and `function` is the function name.

## GET index
__url:__ `https://dispatchr-api.herokuapp.com/requests`

__Description:__ Returns a JSON of all requests in reverse chronological order (newest->oldest).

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

## GET show
__url:__ `https://dispatchr-api.herokuapp.com/requests/<REQUEST_ID>`

__Description:__ Returns a JSON of a single request given a request_id.

__Parameters/Usage:__ 
```
Headers:
Authorization: <AUTH_TOKEN_HERE>

https://dispatchr-api.herokuapp.com/requests/<REQUEST_ID>
```

__Sample Return:__ 
```
JSON returned from https://dispatchr-api.herokuapp.com/requests/2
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
  }
   ]
  }
]
```

## GET search_user
__url:__ `https://dispatchr-api.herokuapp.com/requests/user/<USER_ID>`

__Description:__ Returns a JSON of all Requests (in reverse chronological) made by a user given a user_id.

__Parameters/Usage:__ 
```
Headers:
Authorization: <AUTH_TOKEN_HERE>

https://dispatchr-api.herokuapp.com/requests/user/<USER_ID>
```

__Sample Return:__ 
```
JSON returned from https://dispatchr-api.herokuapp.com/requests/user/1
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

## POST create
__url:__ `https://dispatchr-api.herokuapp.com/requests/`

__Description:__ Creates a new request with request items. `status` is defaulted to 0 and `hero_id` is defaulted to null.

__Parameters/Usage:__ 
```
Headers:
Authorization: <AUTH_TOKEN_HERE>

{
    "request":{
        "user_id": 1,
        "expiration_date":"DD-MM-YYYY",
        "request_items":[
            {
                "name":"item1",
                "max_price":10,
                "quantity_description":"description 1"
            },
            {
                "name":"item2",
                "max_price":12,
                "quantity_description":"description 2"
            }
        ]
    }
}
```

__Sample Return:__ 
```
JSON returned from https://dispatchr-api.herokuapp.com/requests/

{
  "id": 3,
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
  "expiration_date": "0011-03-17T00:00:00.000Z",
  "request_items": [
    {
      "id": 3,
      "request_id": 3,
      "item": {
        "id": 3,
        "name": "Bananas",
        "created_at": "2017-02-10T05:15:39.851Z",
        "updated_at": "2017-02-10T05:15:39.851Z"
      },
      "max_price": "10.0",
      "quantity_description": "3 pounds"
    },
    {
      "id": 4,
      "request_id": 3,
      "item": {
        "id": 4,
        "name": "lettuce",
        "created_at": "2017-02-10T05:15:39.862Z",
        "updated_at": "2017-02-10T05:15:39.862Z"
      },
      "max_price": "3.5",
      "quantity_description": "2 heads"
    }
  ]
}
```

## POST accept_request
__url:__ `https://dispatchr-api.herokuapp.com/requests/accept/<ACCEPT_ID>`

__Description:__ Sets the status of a request to accepted (status = 1) and sets the hero_id to the current user associated with the auth token.

__Parameters/Usage:__ 
```
Headers:
Authorization: <AUTH_TOKEN_HERE>

https://dispatchr-api.herokuapp.com/requests/accept/<ACCEPT_ID>
```

__Sample Return:__ 
```
JSON returned from https://dispatchr-api.herokuapp.com/requests/accept/2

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
  "hero_id": 2,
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
}
```

## POST complete_request
__url:__ `https://dispatchr-api.herokuapp.com/requests/complete/<REQUEST_ID>`

__Description:__ Sets the status of a request to completed (status = 2).

__Parameters/Usage:__ 
```
Headers:
Authorization: <AUTH_TOKEN_HERE>

https://dispatchr-api.herokuapp.com/requests/complete/<REQUEST_ID>
```

__Sample Return:__ 
```
JSON returned from https://dispatchr-api.herokuapp.com/requests/complete/2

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
  "hero_id": 2,
  "status": 2,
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
}
```

##PATCH/PUT update
__url:__ `https://dispatchr-api.herokuapp.com/requests/<REQUEST_ID>`

__Description:__ Can update any attribute of request.

__Parameters/Usage:__ 
```
Headers:
Authorization: <AUTH_TOKEN_HERE>

https://dispatchr-api.herokuapp.com/requests/<REQUEST_ID>

{
    "request": {
      "id" : "",
      "hero_id" : "",
      "expiration_date" : ""
    }
}
```

__Sample Return:__ 
```
JSON returned from https://dispatchr-api.herokuapp.com/requests/2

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
  "hero_id": 2,
  "status": 2,
  "expiration_date": "0011-03-17T00:00:00.000Z",
  "request_items": [
    {
      "id": 2,
      "request_id": 2,
      "item": {
        "id": 2,
        "name": "New Chips",
        "created_at": "2017-02-05T20:59:22.587Z",
        "updated_at": "2017-02-05T20:59:22.587Z"
      },
      "max_price": "10.0",
      "quantity_description": "20"
    }
  ]
}
```

## DELETE destroy
__url:__ `https://dispatchr-api.herokuapp.com/requests/<REQUEST_ID>`

__Description:__ Deletes a user from the database given a user id.

__Parameters/Usage:__ 
```
Headers:
Authorization: <AUTH_TOKEN_HERE>

https://dispatchr-api.herokuapp.com/requests/<REQUEST_ID>
```


__Sample Return:__
```
JSON returned from https://dispatchr-api.herokuapp.com/requests/1/ 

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
```
