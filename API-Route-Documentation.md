# SESSION

## Sign Up

* Method: POST
* URL: /api/users

* Headers:
    * Content-Type: application/json

* Body:

    ```json
    {
      "firstname": "Demo",
      "lastname": "lition",
      "email": "demo@aa.io",
      "username": "Demo",
      "password": "password",
    }
    ```

## Log In / Demo Log In

* Method: POST
* URL: /api/session

* Headers:
    * Content-Type: application/json

* Body:

    ```json
    {
      "email": "demo@aa.io",
      "password": "password"
    }
    ```

## Log Out

* Method: DELETE
* URL: /api/session
* Body: none



# Sever

## GET All Severs

* Require Authentication: true

* Method: GET
* URL: /api/servers
* Body: none

## GET Server Detail

* Require Authentication: true

* Method: GET
* URL: /api/server/:id
* Body: none

## Edit a server

* Require Authentication: true

* Method: PUT
* URL: /api/servers
* Body: * Body:  
  ```json
    {
      "sever_id": 1,
      "name": "Friends",
      "description" : "YAY",
    }
    ```

## Delete a server

* Method: DELETE
* URL: /api/server/:id
* Body: none


# Channels

## GET All Channels

* Require Authentication: true

* Method: GET
* URL: /api/server/:id/channel
* Body: none

## GET Channel Detail

* Require Authentication: true

* Method: GET
* URL: /api/server/:id/channel/:id
* Body: none

## Edit a Channel

* Require Authentication: true

* Method: PUT
* URL: /api/servers/:id/channel/:id
* Body: * Body:  
  ```json
    {
      "sever_id": 1,
      "name": "Friends",
      "description" : "YAY",
    }
    ```

## Delete a Channel

* Method: DELETE
* URL: /api/server/:id/channel/:id
* Body: none

# Friend

## Get All Friend

* Require Authentication: true

* Method: GET
* URL: /api/friend
* Body: none

## GET A Friend

* Require Authentication: true

* Method: GET
* URL: /api/friend/:id
* Body: none

## Delete a Friend

* Method: DELETE
* URL: /api/friend/:id
* Body: none


# Direct Message

## GET A Direct Message

* Require Authentication: true

* Method: GET
* URL: /api/friend/:id/messages
* Body: none

## Delete a Message

* Method: DELETE
* URL: /api/friend/:id/messages/:id
* Body: none

