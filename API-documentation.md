# API Documentation

## USER AUTHENTICATION/AUTHORIZATION

### Get the Current User

Returns the information about the current user that is logged in.

* Requires Authentication: True
* Request
    * Method: GET
    * URL: /api/users/
    * Body: none
* Successful Response
    * Status Code: 200
    * Headers:
        * Content-Type: application/json
    * Body:
    ```json
              {
                "id": 1,
                "firstName": "Demo",
                "email": "demo@user.com"
              }
    ```

### Log In a User

Logs in a current user with valid credentials and returns the current user's information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/auth/login
  * Headers:
    * Content-Type: application/json
  * Body:

  ```json
  {
    "email": "demo@user.com",
    "password": "password"
  }
  ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
  ```json
       {
           "email": "demo@aa.io",
           "firstName": "Demo",
           "id": 1
       }
     ```
* Error Response: Invalid credentials
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:
  ```json
    {
      "errors": [
                  "Email provided not found.",
                  "No such user exists.",
                  "Password was incorrect."
                ]
    }
  ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:
  ```json
    {
      "errors": [
                  "Email is required.",
                  "Password is required.",
                ]
    }
  ```
### Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/auth/signup
  * Headers:
    * Content-Type: application/json
  * Body:
  ```json
    {
      "firstName": "Demo",
      "email": "demo@user.com",
      "password": "password"
    }
  ```

* Successful Response:
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
  ```json
    {
      "id": 1,
      "firstName": "Demo",
      "email": "demo@user.com"
    }
  ```

* Error response: User already exists with the specified email
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:
  ```json
  {
    "errors": ["Email address already in use."]
  }
  ```


* Error response: Body validation errors
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:
  ```json
  {
    "errors": [
                "First Name Required",
                "Email Required",
                "Password Required"
              ]
  }
  ```

## Users
### Get all users
Returns a list of all users

* Require Authentication: true
* Request:
  * Method: GET
  * URL: /api/users/
  * Body: none

* Successful Response:
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
  ```json
    {
      "users": [
                  {
                    "id": 1,
                    "firstName": "Demo",
                    "email": "demo@user.com"
                  }
               ]
    }
  ```

### Get single user
Returns details about a single user

* Require Authentication: true
* Request:
  * Method: GET
  * URL: /api/users/:userId
  * Body: none

* Successful Response:
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
  ```json
        {
            "id": 1,
            "firstName": "Demo",
            "email": "demo@user.com"
        }
  ```

## Product listing

### get all product listings
return all available product listings information.
* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/products/
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
  ```json
  [
    {
        "avgRating": 3.0,
        "categoryId": 2,
        "createdAt": "Thu, 30 Mar 2023 00:00:00 GMT",
        "description": "Until ahead sea instead.",
        "id": 1,
        "images": [
            "https://i.imgur.com/G1IvGdr.jpeg",
            "https://i.imgur.com/g29u26Y.jpeg",
            "https://i.imgur.com/yZUUH3q.jpeg"
        ],
        "name": "Vine Wood Wand yes",
        "price": 350.0,
        "quantity": 10,
        "reviews": [
            {
                "comment": "Notice beat report say.",
                "createdAt": "Thu, 30 Mar 2023 22:16:10 GMT",
                "id": 2,
                "productId": 1,
                "rating": 3,
                "updatedAt": "Thu, 30 Mar 2023 22:16:10 GMT",
                "user": {
                    "email": "customer@aa.io",
                    "firstName": "customer",
                    "id": 4
                },
                "userId": 4
            },
            {
                "comment": "Upon term hand understand.",
                "createdAt": "Thu, 30 Mar 2023 22:16:10 GMT",
                "id": 5,
                "productId": 1,
                "rating": 3,
                "updatedAt": "Thu, 30 Mar 2023 22:16:10 GMT",
                "user": {
                    "email": "bobbie@aa.io",
                    "firstName": "bobbie",
                    "id": 3
                },
                "userId": 3
            }
        ],
        "seller": {
            "email": "demo@aa.io",
            "firstName": "Demo",
            "id": 1
        },
        "updatedAt": "Thu, 30 Mar 2023 00:00:00 GMT",
        "user_id": 1
    },
    {
        "avgRating": 4.5,
        "categoryId": 2,
        "createdAt": "Thu, 30 Mar 2023 00:00:00 GMT",
        "description": "Player idea total nation wind it rate.",
        "id": 2,
        "images": [
            "https://i.etsystatic.com/22012661/r/il/ea8302/3624327648/il_fullxfull.3624327648_8igx.jpg",
            "https://i.pinimg.com/originals/a1/bb/8e/a1bb8e943d04d33e1a0b4737c1ba285c.jpg"
        ],
        "name": "The Standard Book of Spells",
        "price": 140.0,
        "quantity": 5,
        "reviews": [
            {
                "comment": "Environmental piece level force....",
                "createdAt": "Thu, 30 Mar 2023 22:16:10 GMT",
                "id": 1,
                "productId": 2,
                "rating": 5,
                "updatedAt": "Fri, 31 Mar 2023 15:12:59 GMT",
                "user": {
                    "email": "demo@aa.io",
                    "firstName": "Demo",
                    "id": 1
                },
                "userId": 1
            },
            {
                "comment": "Training affect important score travel.",
                "createdAt": "Thu, 30 Mar 2023 22:16:10 GMT",
                "id": 3,
                "productId": 2,
                "rating": 4,
                "updatedAt": "Thu, 30 Mar 2023 22:16:10 GMT",
                "user": {
                    "email": "customer@aa.io",
                    "firstName": "customer",
                    "id": 4
                },
                "userId": 4
            }
        ],
        "seller": {
            "email": "marnie@aa.io",
            "firstName": "marnie",
            "id": 2
        },
        "updatedAt": "Thu, 30 Mar 2023 00:00:00 GMT",
        "user_id": 2
    }
  ]
  ```

### Get user's product listing
Returns information about all of the products owned by the current user.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/products/current
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
   ```json
    [
      {
        "avgRating": 3.0,
        "categoryId": 2,
        "createdAt": "Thu, 30 Mar 2023 00:00:00 GMT",
        "description": "Until ahead sea instead.",
        "id": 1,
        "images": [
            "https://i.imgur.com/G1IvGdr.jpeg",
            "https://i.imgur.com/g29u26Y.jpeg",
            "https://i.imgur.com/yZUUH3q.jpeg"
        ],
        "name": "Vine Wood Wand yes",
        "price": 350.0,
        "quantity": 10,
        "reviews": [
            {
                "comment": "Notice beat report say.",
                "createdAt": "Thu, 30 Mar 2023 22:16:10 GMT",
                "id": 2,
                "productId": 1,
                "rating": 3,
                "updatedAt": "Thu, 30 Mar 2023 22:16:10 GMT",
                "user": {
                    "email": "customer@aa.io",
                    "firstName": "customer",
                    "id": 4
                },
                "userId": 4
            },
            {
                "comment": "Upon term hand understand.",
                "createdAt": "Thu, 30 Mar 2023 22:16:10 GMT",
                "id": 5,
                "productId": 1,
                "rating": 3,
                "updatedAt": "Thu, 30 Mar 2023 22:16:10 GMT",
                "user": {
                    "email": "bobbie@aa.io",
                    "firstName": "bobbie",
                    "id": 3
                },
                "userId": 3
            }
        ],
        "seller": {
            "email": "demo@aa.io",
            "firstName": "Demo",
            "id": 1
        },
        "updatedAt": "Thu, 30 Mar 2023 00:00:00 GMT",
        "user_id": 1
        }
    ]
    ```

### Get Single Product
Return details of single product by product id

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/products/:productId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
  ```json
  {
        "avgRating": 3.0,
        "categoryId": 2,
        "createdAt": "Thu, 30 Mar 2023 00:00:00 GMT",
        "description": "Until ahead sea instead.",
        "id": 1,
        "images": [
            "https://i.imgur.com/G1IvGdr.jpeg",
            "https://i.imgur.com/g29u26Y.jpeg",
            "https://i.imgur.com/yZUUH3q.jpeg"
        ],
        "name": "Vine Wood Wand yes",
        "price": 350.0,
        "quantity": 10,
        "reviews": [
            {
                "comment": "Notice beat report say.",
                "createdAt": "Thu, 30 Mar 2023 22:16:10 GMT",
                "id": 2,
                "productId": 1,
                "rating": 3,
                "updatedAt": "Thu, 30 Mar 2023 22:16:10 GMT",
                "user": {
                    "email": "customer@aa.io",
                    "firstName": "customer",
                    "id": 4
                },
                "userId": 4
            },
            {
                "comment": "Upon term hand understand.",
                "createdAt": "Thu, 30 Mar 2023 22:16:10 GMT",
                "id": 5,
                "productId": 1,
                "rating": 3,
                "updatedAt": "Thu, 30 Mar 2023 22:16:10 GMT",
                "user": {
                    "email": "bobbie@aa.io",
                    "firstName": "bobbie",
                    "id": 3
                },
                "userId": 3
            }
        ],
        "seller": {
            "email": "demo@aa.io",
            "firstName": "Demo",
            "id": 1
        },
        "updatedAt": "Thu, 30 Mar 2023 00:00:00 GMT",
        "user_id": 1
  }
  ```

### Create new product listing
Create and return a new product listing.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/products/
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
     {
       "name": "Phoenix wand",
       "description": "Product Description",
       "price": 45,
       "quantity": 10,
       "image_urls": ["https://i.imgur.com/G1IvGdr.jpeg"],
       "category_id": "1"
     }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:
   ```json
    {
        "avgRating": 0,
        "categoryId": 1,
        "createdAt": "Thu, 30 Mar 2023 00:00:00 GMT",
        "description": "Product Description",
        "id": 13,
        "images": [
            "https://i.imgur.com/G1IvGdr.jpeg"
        ],
        "name": "Phoenix wand",
        "price": 45.0,
        "quantity": 10,
        "reviews": [],
        "seller": {
            "email": "demo@aa.io",
            "firstName": "Demo",
            "id": 1
        },
        "updatedAt": "Thu, 30 Mar 2023 00:00:00 GMT",
        "user_id": 1
    }
    ```

### Update product listing

Updates and returns an existing product.

* Require Authentication: true
* Require proper authorization: Current user is the owner of the product
* Request
  * Method: PUT
  * URL: /api/products/:productId
  * Headers:
    * Content-Type: application/json
  * Body:
```json
  {
    "name": "Wood wand",
    "description": "Product Description",
    "price": 45,
    "quantity": 10,
    "image_urls": ["https://i.imgur.com/G1IvGdr.jpeg"],
    "category_id": "1"
  }
```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
   ```json
    {
        "avgRating": 0,
        "categoryId": 1,
        "createdAt": "Thu, 30 Mar 2023 00:00:00 GMT",
        "description": "Product Description",
        "id": 13,
        "images": [
            "https://i.imgur.com/G1IvGdr.jpeg"
        ],
        "name": "Wood wand",
        "price": 45.0,
        "quantity": 10,
        "reviews": [],
        "seller": {
            "email": "demo@aa.io",
            "firstName": "Demo",
            "id": 1
        },
        "updatedAt": "Thu, 30 Mar 2023 00:00:00 GMT",
        "user_id": 1
    }
    ```


### Delete a Product
Deletes an existing product.

* Require Authentication:** true
* Require Proper Authorization:** User must be the owner of the product.
  * Method: DELETE
  * URL: `/api/products/:productId`
  * Body: none

* Successful Response:**
  * Status Code:** 200
  * Headers:**
   * Content-Type: application/json
  * Body:
    ```json
    {
      "message": "Successfully Removed"
    }
    ``` 

## Shopping cart

### Get all items from shopping cart

* Require Authentication: True
* Request
  * Method: GET
  * URL: /api/incart/current
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
```json
     [
    {
     "id": 1,
     "product": {
   {
    "avgRating": 0,
    "categoryId": 1,
    "createdAt": "Thu, 30 Mar 2023 00:00:00 GMT",
    "description": "Product Description",
    "id": 13,
    "images": [
        "https://i.imgur.com/G1IvGdr.jpeg"
    ],
    "name": "Wood wand",
    "price": 45.0,
    "quantity": 10,
    "reviews": [],
    "seller": {
        "email": "demo@aa.io",
        "firstName": "Demo",
        "id": 1
    },
    "updatedAt": "Thu, 30 Mar 2023 00:00:00 GMT",
    "user_id": 1
    },
     "product_id": 1,
     "quantity": 2,
     "user_id": 1
    }
  ]
```

### Add item to shopping cart
Create and add item to the shopping cart.
* Requires Authentication: true
* Request:
  * Method: POST
  * URL: /api/incart/current
  * Headers:
    * Content-Type: application/json
  * Body:
  ```json
    {
      "user_id": 1,
      "product_id": 1,
      "quantity": 1
    }
  ```

* Successful Response:
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:
  ```json
     [
        {
            "id": 1,
            "product": {
                "avgRating": 0,
                "categoryId": 1,
                "createdAt": "Thu, 30 Mar 2023 00:00:00 GMT",
                "description": "Product Description",
                "id": 13,
                "images": [
                    "https://i.imgur.com/G1IvGdr.jpeg"
                ],
                "name": "Wood wand",
                "price": 45.0,
                "quantity": 10,
                "reviews": [],
                "seller": {
                    "email": "demo@aa.io",
                    "firstName": "Demo",
                    "id": 1
                },
                "updatedAt": "Thu, 30 Mar 2023 00:00:00 GMT",
                "user_id": 1
            },
            "product_id": 1,
            "quantity": 2,
            "user_id": 1
        }
     ]
    ```

### Update shopping cart
Change the quantity of items in shopping cart.
* Request:
  * Method: PUT
  * URL: /api/incart/current
  * Headers:
    * Content-Type: application/json
  * Body:
  ```json
  {
            "user_id": 1,
            "product_id": 1,
            "quantity": 1
  }
  ```

* Successful Response:
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:
  ```json
    [
        {
            "id": 1,
            "product": {
                "avgRating": 0,
                "categoryId": 1,
                "createdAt": "Thu, 30 Mar 2023 00:00:00 GMT",
                "description": "Product Description",
                "id": 13,
                "images": [
                    "https://i.imgur.com/G1IvGdr.jpeg"
                ],
                "name": "Wood wand",
                "price": 45.0,
                "quantity": 10,
                "reviews": [],
                "seller": {
                    "email": "demo@aa.io",
                    "firstName": "Demo",
                    "id": 1
                },
                "updatedAt": "Thu, 30 Mar 2023 00:00:00 GMT",
                "user_id": 1
            },
            "product_id": 1,
            "quantity": 2,
            "user_id": 1
        }
    ]
  ```