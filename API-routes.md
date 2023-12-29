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

## USERS

### Get all users

Returns all the users.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/users
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
    "users": [
        {
            "bio": "Hey there! I'm Demo-lition, your go-to adventurer in this digital realm. Armed with a keyboard and a knack for smashing bugs, I'm here to explore and ensure a seamless user experience on this fantastic website!",
            "email": "demo@aa.io",
            "first_name": "Demo",
            "id": 1,
            "image_url": "https://pixel-chat-image-bucket.s3.us-west-1.amazonaws.com/demo_user.jpeg",
            "last_name": "Lition",
            "location": "Brooklyn",
            "servers": {
                "2": {
                    "description": "Welcome to Unity Universe, the intergalactic gaming fiesta where even the aliens can't resist a round of Among Us! It's the server where Sonic tries to outrun Fortnite dancers, and Geralt of Rivia debates the best potion recipes with Cooking Mama. Join our cosmic carnival where the quests are epic, the banter is legendary, and the respawn points are like mushrooms - they keep popping up when you least expect them. Get ready for a Unity Universe experience that's out of this world and into the realm of hilarity!",
                    "id": 2,
                    "image_url": "https://pixel-chat-image-bucket.s3.us-west-1.amazonaws.com/Default_Server_Image.svg",
                    "name": "Unity Universe",
                    "owner_id": 2
                },
                "3": {
                    "description": "",
                    "id": 3,
                    "image_url": "http://pixel-chat-image-bucket.s3.amazonaws.com/715528522cbd42eba91e6a8ad2734087.jpg",
                    "name": "Test",
                    "owner_id": 1
                }
            },
            "theme": "default",
            "username": "Demo"
        },
        {
            "bio": "Hello! I'm Zelda, your royal companion in the digital realm. Navigating Hyrule and this website with a touch of elegance, I'm here to make your online adventure legendary!",
            "email": "zelda@aa.io",
            "first_name": "Princess",
            "id": 2,
            "image_url": "https://www.thefandomentals.com/wp-content/uploads/2017/07/breath-of-the-wild-zelda-featured.jpg",
            "last_name": "Zelda",
            "location": "Hyrule",
            "servers": {
                "2": {
                    "description": "Welcome to Unity Universe, the intergalactic gaming fiesta where even the aliens can't resist a round of Among Us! It's the server where Sonic tries to outrun Fortnite dancers, and Geralt of Rivia debates the best potion recipes with Cooking Mama. Join our cosmic carnival where the quests are epic, the banter is legendary, and the respawn points are like mushrooms - they keep popping up when you least expect them. Get ready for a Unity Universe experience that's out of this world and into the realm of hilarity!",
                    "id": 2,
                    "image_url": "https://pixel-chat-image-bucket.s3.us-west-1.amazonaws.com/Default_Server_Image.svg",
                    "name": "Unity Universe",
                    "owner_id": 2
                }
            },
            "theme": "default",
            "username": "Zelda"
        },
        {
            "bio": "Hey, it's-a me, Mario Mario! Plumbing through pipes by day and saving Princess Peach from Bowser's antics by night. Jump into the adventure with me and let's make the Mushroom Kingdom great again!",
            "email": "mario@aa.io",
            "first_name": "Mario",
            "id": 3,
            "image_url": "https://i.pinimg.com/736x/66/34/60/663460a2eeb7cf400b00127099695548.jpg",
            "last_name": "Mario",
            "location": "Mushrooom Kingdom",
            "servers": {
                "2": {
                    "description": "Welcome to Unity Universe, the intergalactic gaming fiesta where even the aliens can't resist a round of Among Us! It's the server where Sonic tries to outrun Fortnite dancers, and Geralt of Rivia debates the best potion recipes with Cooking Mama. Join our cosmic carnival where the quests are epic, the banter is legendary, and the respawn points are like mushrooms - they keep popping up when you least expect them. Get ready for a Unity Universe experience that's out of this world and into the realm of hilarity!",
                    "id": 2,
                    "image_url": "https://pixel-chat-image-bucket.s3.us-west-1.amazonaws.com/Default_Server_Image.svg",
                    "name": "Unity Universe",
                    "owner_id": 2
                }
            },
            "theme": "default",
            "username": "Mario"
        },
        {
            "bio": "Pika, Pikachu, pi. Pikachu pi, pika. Pika pi Pikachu, pika pi!",
            "email": "pikachu@aa.io",
            "first_name": "Pikachu",
            "id": 4,
            "image_url": "https://i.pinimg.com/736x/e1/9b/f0/e19bf09954ad5231ad9a89cb8db03ec4.jpg",
            "last_name": "Sparktail",
            "location": "Pokemon World",
            "servers": {
                "2": {
                    "description": "Welcome to Unity Universe, the intergalactic gaming fiesta where even the aliens can't resist a round of Among Us! It's the server where Sonic tries to outrun Fortnite dancers, and Geralt of Rivia debates the best potion recipes with Cooking Mama. Join our cosmic carnival where the quests are epic, the banter is legendary, and the respawn points are like mushrooms - they keep popping up when you least expect them. Get ready for a Unity Universe experience that's out of this world and into the realm of hilarity!",
                    "id": 2,
                    "image_url": "https://pixel-chat-image-bucket.s3.us-west-1.amazonaws.com/Default_Server_Image.svg",
                    "name": "Unity Universe",
                    "owner_id": 2
                }
            },
            "theme": "default",
            "username": "Pikachu"
        },
        {
            "bio": "Swinging into action as Peter Parker, your friendly neighborhood Spider-Man! Web-slinging through cityscapes and cracking jokes, because saving the world is a serious business, but not too serious!",
            "email": "spiderman@aa.io",
            "first_name": "Peter",
            "id": 5,
            "image_url": "https://hips.hearstapps.com/hmg-prod/images/spiderman-lead-1535732273.jpg",
            "last_name": "Parker",
            "location": "New York City",
            "servers": {},
            "theme": "default",
            "username": "Spiderman"
        },
        {
            "bio": "Hi, Kirby Dreamstar, pink puffball appetite! Inhaling enemies, stealing powers – float through digital dreamland!",
            "email": "kirby@aa.io",
            "first_name": "Kirby",
            "id": 6,
            "image_url": "https://files.cults3d.com/uploaders/22884090/illustration-file/b9323e03-4ad2-462c-88f3-e51c86250a58/Kirby-bored.jpg",
            "last_name": "Dreamstar",
            "location": "Dream Land",
            "servers": {
                "2": {
                    "description": "Welcome to Unity Universe, the intergalactic gaming fiesta where even the aliens can't resist a round of Among Us! It's the server where Sonic tries to outrun Fortnite dancers, and Geralt of Rivia debates the best potion recipes with Cooking Mama. Join our cosmic carnival where the quests are epic, the banter is legendary, and the respawn points are like mushrooms - they keep popping up when you least expect them. Get ready for a Unity Universe experience that's out of this world and into the realm of hilarity!",
                    "id": 2,
                    "image_url": "https://pixel-chat-image-bucket.s3.us-west-1.amazonaws.com/Default_Server_Image.svg",
                    "name": "Unity Universe",
                    "owner_id": 2
                }
            },
            "theme": "default",
            "username": "Kirby"
        },
        {
            "bio": "Hey, I'm Frisk Freedom, navigating the Underground with determination. Making choices, facing monsters, and hoping for a happy ending. Join me on this journey, where friendships are forged and love conquers all.",
            "email": "frist.undertale@aa.io",
            "first_name": "Frisk",
            "id": 7,
            "image_url": "https://i.pinimg.com/736x/fa/81/26/fa8126687030dc4fe84db3e6aeceeaab.jpg",
            "last_name": "Freedom",
            "location": "Underground",
            "servers": {
                "2": {
                    "description": "Welcome to Unity Universe, the intergalactic gaming fiesta where even the aliens can't resist a round of Among Us! It's the server where Sonic tries to outrun Fortnite dancers, and Geralt of Rivia debates the best potion recipes with Cooking Mama. Join our cosmic carnival where the quests are epic, the banter is legendary, and the respawn points are like mushrooms - they keep popping up when you least expect them. Get ready for a Unity Universe experience that's out of this world and into the realm of hilarity!",
                    "id": 2,
                    "image_url": "https://pixel-chat-image-bucket.s3.us-west-1.amazonaws.com/Default_Server_Image.svg",
                    "name": "Unity Universe",
                    "owner_id": 2
                }
            },
            "theme": "default",
            "username": "Frisk"
        },
        {
            "bio": "Greetings, Steve Craftman, square-headed explorer of pixelated world. Building epic structures, surviving zombie invasions, mine, craft to victory!",
            "email": "steve@minecraft.com",
            "first_name": "Steve",
            "id": 8,
            "image_url": "https://cdnb.artstation.com/p/assets/images/images/028/121/791/large/danilo-damiani-cartoon-steve-com-ao.jpg",
            "last_name": "Craftsman",
            "location": "Minecraft",
            "servers": {
                "2": {
                    "description": "Welcome to Unity Universe, the intergalactic gaming fiesta where even the aliens can't resist a round of Among Us! It's the server where Sonic tries to outrun Fortnite dancers, and Geralt of Rivia debates the best potion recipes with Cooking Mama. Join our cosmic carnival where the quests are epic, the banter is legendary, and the respawn points are like mushrooms - they keep popping up when you least expect them. Get ready for a Unity Universe experience that's out of this world and into the realm of hilarity!",
                    "id": 2,
                    "image_url": "https://pixel-chat-image-bucket.s3.us-west-1.amazonaws.com/Default_Server_Image.svg",
                    "name": "Unity Universe",
                    "owner_id": 2
                }
            },
            "theme": "default",
            "username": "Steve"
        },
        {
            "bio": "Hey there! I'm John Smith, your go-to adventurer in this digital realm!",
            "email": "john.smith@gmail.com",
            "first_name": "John",
            "id": 9,
            "image_url": "https://pixel-chat-image-bucket.s3.us-west-1.amazonaws.com/demo_user.jpeg",
            "last_name": "Smith",
            "location": "Brooklyn",
            "servers": {},
            "theme": "default",
            "username": "JohnSmith"
        }
    ]
}
    ```

### Get user by id

Query for a user by id and returns that user in a dictionary.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/users/:userid
  * Body: none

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

## SERVERS

### Get all servers

Returns all the servers.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/servers
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
    "2": {
      "id": 2,
      "owner_id": 2,
      "name": "Unity Universe",
      "description": "Welcome to Unity Universe, the intergalactic gaming fiesta where even the aliens can't resist a round of Among Us!",
      "image_url": "https://pixel-chat-image-bucket.s3.us-west-1.amazonaws.com/Default_Server_Image.svg"
      }
    }
  ```

### Get all server info

Grabs all Server data, all of channels for the server, the first 15 messages for each of the channels, and all of the reactions for each message

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/servers/:serverid
  * Body: none
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
  ```json
    {
    "channels": [
        {
            "description": "Channel description",
            "id": 13,
            "messages": [
                {
                    "body": "Poyo!\n",
                    "channel_id": 13,
                    "created_at": "Wed, 27 Dec 2023 13:27:23 GMT",
                    "id": 69,
                    "pinned": false,
                    "reactions": [],
                    "user_id": 6
                },
                {
                    "body": "Salutations!\n",
                    "channel_id": 13,
                    "created_at": "Wed, 27 Dec 2023 13:26:38 GMT",
                    "id": 68,
                    "pinned": false,
                    "reactions": [],
                    "user_id": 2
                },
                {
                    "body": "Welcome to the Batcave!\n",
                    "channel_id": 13,
                    "created_at": "Wed, 27 Dec 2023 13:26:08 GMT",
                    "id": 67,
                    "pinned": false,
                    "reactions": [],
                    "user_id": 1
                }
            ],
            "name": "Batcave",
            "owner_id": 1,
            "server_id": 3,
            "topic": null
        }
    ],
    "description": "Add a description",
    "id": 3,
    "image_url": "http://pixel-chat-image-bucket.s3.amazonaws.com/715528522cbd42eba91e6a8ad2734087.jpg",
    "name": "Test",
    "owner_id": 1,
    "users": [
        {
            "bio": "Hey there! I'm Demo-lition, your go-to adventurer in this digital realm. Armed with a keyboard and a knack for smashing bugs, I'm here to explore and ensure a seamless user experience on this fantastic website!",
            "email": "demo@aa.io",
            "first_name": "Demo",
            "id": 1,
            "image_url": "https://pixel-chat-image-bucket.s3.us-west-1.amazonaws.com/demo_user.jpeg",
            "last_name": "Lition",
            "location": "Brooklyn",
            "servers": {
                "2": {
                    "description": "Welcome to Unity Universe, the intergalactic gaming fiesta where even the aliens can't resist a round of Among Us! It's the server where Sonic tries to outrun Fortnite dancers, and Geralt of Rivia debates the best potion recipes with Cooking Mama. Join our cosmic carnival where the quests are epic, the banter is legendary, and the respawn points are like mushrooms - they keep popping up when you least expect them. Get ready for a Unity Universe experience that's out of this world and into the realm of hilarity!",
                    "id": 2,
                    "image_url": "https://pixel-chat-image-bucket.s3.us-west-1.amazonaws.com/Default_Server_Image.svg",
                    "name": "Unity Universe",
                    "owner_id": 2
                },
                "3": {
                    "description": "Add a description",
                    "id": 3,
                    "image_url": "http://pixel-chat-image-bucket.s3.amazonaws.com/715528522cbd42eba91e6a8ad2734087.jpg",
                    "name": "Test",
                    "owner_id": 1
                }
            },
            "theme": "default",
            "username": "Demo"
        },
        {
            "bio": "Hello! I'm Zelda, your royal companion in the digital realm. Navigating Hyrule and this website with a touch of elegance, I'm here to make your online adventure legendary!",
            "email": "zelda@aa.io",
            "first_name": "Princess",
            "id": 2,
            "image_url": "https://www.thefandomentals.com/wp-content/uploads/2017/07/breath-of-the-wild-zelda-featured.jpg",
            "last_name": "Zelda",
            "location": "Hyrule",
            "servers": {
                "2": {
                    "description": "Welcome to Unity Universe, the intergalactic gaming fiesta where even the aliens can't resist a round of Among Us! It's the server where Sonic tries to outrun Fortnite dancers, and Geralt of Rivia debates the best potion recipes with Cooking Mama. Join our cosmic carnival where the quests are epic, the banter is legendary, and the respawn points are like mushrooms - they keep popping up when you least expect them. Get ready for a Unity Universe experience that's out of this world and into the realm of hilarity!",
                    "id": 2,
                    "image_url": "https://pixel-chat-image-bucket.s3.us-west-1.amazonaws.com/Default_Server_Image.svg",
                    "name": "Unity Universe",
                    "owner_id": 2
                },
                "3": {
                    "description": "Add a description",
                    "id": 3,
                    "image_url": "http://pixel-chat-image-bucket.s3.amazonaws.com/715528522cbd42eba91e6a8ad2734087.jpg",
                    "name": "Test",
                    "owner_id": 1
                }
            },
            "theme": "default",
            "username": "Zelda"
        },
        {
            "bio": "Hi, Kirby Dreamstar, pink puffball appetite! Inhaling enemies, stealing powers – float through digital dreamland!",
            "email": "kirby@aa.io",
            "first_name": "Kirby",
            "id": 6,
            "image_url": "https://files.cults3d.com/uploaders/22884090/illustration-file/b9323e03-4ad2-462c-88f3-e51c86250a58/Kirby-bored.jpg",
            "last_name": "Dreamstar",
            "location": "Dream Land",
            "servers": {
                "2": {
                    "description": "Welcome to Unity Universe, the intergalactic gaming fiesta where even the aliens can't resist a round of Among Us! It's the server where Sonic tries to outrun Fortnite dancers, and Geralt of Rivia debates the best potion recipes with Cooking Mama. Join our cosmic carnival where the quests are epic, the banter is legendary, and the respawn points are like mushrooms - they keep popping up when you least expect them. Get ready for a Unity Universe experience that's out of this world and into the realm of hilarity!",
                    "id": 2,
                    "image_url": "https://pixel-chat-image-bucket.s3.us-west-1.amazonaws.com/Default_Server_Image.svg",
                    "name": "Unity Universe",
                    "owner_id": 2
                },
                "3": {
                    "description": "Add a description",
                    "id": 3,
                    "image_url": "http://pixel-chat-image-bucket.s3.amazonaws.com/715528522cbd42eba91e6a8ad2734087.jpg",
                    "name": "Test",
                    "owner_id": 1
                }
            },
            "theme": "default",
            "username": "Kirby"
        }
    ]
  }
  ```

* Error Response: Invalid server
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Server Not Found"
    }
    ```

### Create a server

Creates a server and returns a response

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/servers
  * Body: 
    ```json
    {
    "name": "Postman",
    "image_url": "https://www.britannica.com/explore/100women/wp-content/uploads/sites/3/2020/03/walker-hero-scaled.jpg",
    "description": "Postman description"
    }
    ```
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body: 
    ```json
    {
    "id": 4,
    "owner_id": 1,
    "name": "Postman",
    "image_url": "https://www.britannica.com/explore/100women/wp-content/uploads/sites/3/2020/03/walker-hero-scaled.jpg",
    "description": "Postman description"
    }
    ```

* Error Response: Body Validation Errors
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": {
        "name": [
          "This field is required."
        ]
      }
    }
    ```

### Edit a server

Edit a server and returns a response

* Require Authentication: true
* Request
  * Method: PUT
  * URL: /api/servers/:serverid
  * Body: 
    ```json
    {
    "name": "Postman Edit",
    "image_url": "https://leverageedu.com/blog/wp-content/uploads/2021/02/Alice-Walker-2320x3093.jpeg",
    "description": "Postman edit description"
    }
    ```
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body: 
    ```json
    {
    "id": 4,
    "owner_id": 1,
    "name": "Postman Edit",
    "image_url": "https://leverageedu.com/blog/wp-content/uploads/2021/02/Alice-Walker-2320x3093.jpeg",
    "description": "Postman edit description",
    "channels": [],
    "users": []
    }
    ```

* Error Response: Unauthorized user
  * Status Code: 403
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

### Delete a server 

Deletes a server and returns a response

* Require Authentication: true
* Request
  * Method: DELETE
  * URL: /api/servers/:serverid
  * Body: none
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted"
    }
    ```

* Error Response: Invalid server/unauthorized user
  * Status Code: 403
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

### Add user to server

Add a user to a server and returns a response

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/servers/:serverid/users/add
* Body:

    ```json
    {
      "id": 9
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
    "id": 2,
    "owner_id": 2,
    "name": "Unity Universe",
    "description": "Welcome to Unity Universe, the intergalactic gaming fiesta where even the aliens can't resist a round of Among Us!",
    "image_url": "https://pixel-chat-image-bucket.s3.us-west-1.amazonaws.com/Default_Server_Image.svg",
    }
    ```

* Error Response: Body Validation Errors
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": {
        "id": [
          "This field is required."
        ]
      }
    }
    ```

### Remove user from server

Removes a user from a server and returns a response

* Require Authentication: true
* Request
  * Method: DELETE
  * URL: /api/servers/:serverid/users/:userid
  * Body: none
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
    "description": "Add a description",
    "id": 3,
    "image_url": "http://pixel-chat-image-bucket.s3.amazonaws.com/715528522cbd42eba91e6a8ad2734087.jpg",
    "name": "Test",
    "owner_id": 1
    }
    ```

* Error Response: Invalid user
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": {
        "message": "User could not be found"
      }
    }
    ```

* Error Response: Invalid server
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": {
        "message": "Server could not be found"
      }
    }
    ```

## CHANNELS

### Get messages in channel

Get the next 15 messages in a designated channel

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/channels/:channelid
  * Body: none
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
    "description": "A friendly place to introduce youself to other server members!",
    "id": 3,
    "messages": [
        {
            "body": "Hello everyone! I just navigated through the Undertale Underground. Ready for some lighthearted gaming discussions. 💙",
            "channel_id": 3,
            "created_at": "Thu, 05 Jan 2023 12:54:18 GMT",
            "id": 40,
            "pinned": false,
            "reactions": [],
            "user_id": 8
        }
    ],
    "name": "general",
    "owner_id": 2,
    "server_id": 2,
    "topic": "Introduce yourself!"
    }
    ```

* Error Response: Invalid channel
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Channel Not Found"
    }
    ```

### Create a channel

Create a channel and return a response

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/servers/:serverid/channels
  * Body:

    ```json
    {
    "name": "Test Channel",
    "description": "test description",
    "topic": "test topic"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
    
    ```json
    {
    "id": 22,
    "owner_id": 1,
    "server_id": 3,
    "name": "Test Channel",
    "description": "test description",
    "topic": "test topic"
    }
    ```

* Error Response: Body Validation Errors
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": {
        "name": [
          "This field is required."
        ]
      }
    }
    ```

### Update a channel by ID

Updates a channel and returns a response

* Require Authentication: true
* Request
  * Method: PUT
  * URL: /api/channels/:channelid
  * Body:

    ```json
    {
    "name": "Test Edit Channel",
    "description": "test edit description",
    "topic": "test edit topic"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
    
    ```json
    {
    "id": 22,
    "owner_id": 1,
    "server_id": 3,
    "name": "Test Edit Channel",
    "description": "test edit description",
    "topic": "test edit topic",
    "messages": []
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

### Delete a channel

Deletes a channel and returns a response

* Require Authentication: true
* Request
  * Method: DELETE
  * URL: /api/channels/:channelid
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
    
    ```json
    {
    "message": "Successfully deleted"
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

## MESSAGES

### Create a new message for a channel

Create a new message for a channel and return a response

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/channels/:channelid/messages
  * Body:

    ```json
    {
    "body": "Test message",
    "pinned": false
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
    
    ```json
    {
    "id": 70,
    "user_id": 1,
    "channel_id": 4,
    "body": "Test message",
    "pinned": false,
    "created_at": "Thu, 28 Dec 2023 13:53:42 GMT",
    "reactions": []
    }
    ```

* Error Response: Body Validation Errors
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": {
        "body": [
          "This field is required."
        ]
      }
    }
    ```

### Pin message in a channel

Pin a message in a channel and return a response

* Require Authentication: true
* Request
  * Method: PUT
  * URL: /api/messages/:messageid
  * Body:

    ```json
    {
    "body": "Test message",
    "pinned": true
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
    
    ```json
    {
    "id": 70,
    "user_id": 1,
    "channel_id": 4,
    "body": "Test message",
    "pinned": true,
    "created_at": "Thu, 28 Dec 2023 13:53:42 GMT",
    "reactions": []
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

### Delete a message

Deletes a message and returns a response

* Require Authentication: true
* Request
  * Method: DELETE
  * URL: /api/messages/:messageid
  * Body: none
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted"
    }
    ```

* Error Response: Invalid user
  * Status Code: 403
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

## REACTIONS

### Create a reaction

Creates a reaction and returns a response

* Request
  * Method: POST
  * URL: /api/messages/:messageid/reactions
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "emoji": "😊"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 55,
      "user_id": 2,
      "message_id": 70,
      "emoji": "😊"
    }
    ```

* Error Response: Invalid message
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": {
        "message": "Message does not exist"
      }
    }
    ```

* Error Response: Body Validation Errors
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": {
        "emoji": [
          "This field is required."
        ]
      }
    }
    ```

### Delete a reaction

Deletes a reaction and returns a response

* Require Authentication: true
* Request
  * Method: DELETE
  * URL: /api/reactions/:reactionid
  * Body: none
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted"
    }
    ```

* Error Response: Invalid user
  * Status Code: 403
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