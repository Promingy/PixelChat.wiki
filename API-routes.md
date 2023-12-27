# API Documentation

## USER AUTHENTICATION/AUTHORIZATION

### Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

* Request
  * Method: POST
  * URL: /api/auth/login
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "credential": "john.smith@gmail.com",
      "password": "secret password"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": {
        "id": 1,
        "first_name": "John",
        "last_name": "Smith",
        "email": "john.smith@gmail.com",
        "username": "JohnSmith",
        "bio": "Hey there! I'm John Smith, your go-to adventurer in this digital realm!",
        "image_url": "https://pixel-chat-image-bucket.s3.us-west-1.amazonaws.com/demo_user.jpeg",
        "location": "Brooklyn",
        "theme": "default",
        "servers":
          1: {
            "id": 1,
            "owner_id": 1,
            "name": "Unity Universe",
            "description": "Welcome to Unity Universe, the intergalactic gaming fiesta where even the aliens can't resist a round of Among Us!",
            "image_url": "https://pixel-chat-image-bucket.s3.us-west-1.amazonaws.com/Default_Server_Image.svg"
        }
      }
    ```

* Error Response: Invalid credentials
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "email": [
        "Email provided not found."
      ],
      "password": [
        "No such user exists."
      ]
    }
    ```

* Error Response: Invalid password
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "password": [
        "Password was incorrect."
      ]
    }
    ```

* Error response: Body validation errors
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "email": [
        "This field is required."
      ],
      "password": [
        "This field is required."
      ] 
    }
    ```

### Log Out a User

Logs out a current user with valid credentials and returns a logout message

* Request
  * Method: GET
  * URL: /api/auth/logout

* Successful Response
  * Status Code: 200
  * Body:

    ```json
    {
      "message": "User logged out"
    }
    ```

### Authenticate a User

Authenticates a current user with valid credentials and returns the current user's
information.

* Request
  * Method: GET
  * URL: /api/auth/

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": {
        "id": 1,
        "first_name": "John",
        "last_name": "Smith",
        "email": "john.smith@gmail.com",
        "username": "JohnSmith",
        "bio": "Hey there! I'm John Smith, your go-to adventurer in this digital realm!",
        "image_url": "https://pixel-chat-image-bucket.s3.us-west-1.amazonaws.com/demo_user.jpeg",
        "location": "Brooklyn",
        "theme": "default",
        "servers":
          1: {
            "id": 1,
            "owner_id": 1,
            "name": "Unity Universe",
            "description": "Welcome to Unity Universe, the intergalactic gaming fiesta where even the aliens can't resist a round of Among Us!",
            "image_url": "https://pixel-chat-image-bucket.s3.us-west-1.amazonaws.com/Default_Server_Image.svg"
        }
      }
    ```

* Error Response: Invalid user
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": {
        "message": "Unauthorized"
      }
    }
    ```

### Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

* Request
  * Method: POST
  * URL: /api/auth/signup
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "email": "john.smith@gmail.com",
      "first_name": "John",
      "last_name": "Smith",
      "username": "JohnSmith",
      "password": "secret password",
      "bio": "Hey there! I'm John Smith, your go-to adventurer in this digital realm!",
      "location": "Brooklyn"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": {
        "id": 1,
        "first_name": "John",
        "last_name": "Smith",
        "email": "john.smith@gmail.com",
        "username": "JohnSmith",
        "bio": "Hey there! I'm John Smith, your go-to adventurer in this digital realm!",
        "image_url": "https://pixel-chat-image-bucket.s3.us-west-1.amazonaws.com/demo_user.jpeg",
        "location": "Brooklyn",
        "theme": "default",
        "servers": {}
      }
    ```

* Error response: Email already in use
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "email": [
        "Email address is already in use."
      ]
    }
    ```

* Error response: Username already in use
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "username": [
        "Username is already in use."
      ]
    }
    ```

* Error response: Body validation errors
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "email": [
        "This field is required."
      ],
      "username": [
        "This field is required."
      ],
      "first_name": [
        "This field is required."
      ],
      "last_name": [
        "This field is required."
      ],
      "password": [
        "This field is required."
      ] 
    }
    ```
