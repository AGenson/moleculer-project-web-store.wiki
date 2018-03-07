![Moleculer logo](http://moleculer.services/images/banner.png)

# moleculer-project-web-store

First time using [moleculer](https://github.com/moleculerjs/moleculer), especially [moleculer-web](https://github.com/moleculerjs/moleculer-web).

Here's a Rest-API simulating a web store.

# Features

- Rest-API
- HTTP requests
- Users management (Create & Modify)
- Products management (Create & Modify & Stock-management)
- Orders management (Create & Add-product & Quantity-product & Validate)

# HTTP Requests

The following HTTP requests are based on the **localhost** IP Adresse, like it would be if you test this project in local: 

***http://localhost:3000***

## Users

### POST /api/v1/user

Create a new user

| Parameter   | Type     | Description                       |
| :---------: | :------: | --------------------------------- |
| `email`     | `String` | The email address of the new user |
| `firstname` | `String` | The firstname of the new user     |
| `lastname`  | `String` | The lastname of the new user      |

### GET /api/v1/users

Get all users that exists

| Parameter   | Type     | Description |
| :---------: | :------: | ----------- |
| -           | -        | -           |

### GET /api/v1/user/:email

Get a specific user from his email address

| Parameter   | Type     | Description                   |
| :---------: | :------: | ----------------------------- |
| `email`     | `String` | The email address of the user |

### GET /api/v1/user/:email/verify

Verify if a user exists from his email address

| Parameter   | Type     | Description                   |
| :---------: | :------: | ----------------------------- |
| `email`     | `String` | The email address of the user |

### PATCH /api/v1/user/:email

Update a user information from his email address

| Parameter   | Type     | Description               |
| :---------: | :------: | ------------------------- |
| `firstname` | `String` | The firstname of the user |
| `lastname`  | `String` | The lastname of the user  |

---

## Products

### POST /api/v1/product

Create a new product

| Parameter     | Type     | Description                        |
| :-----------: | :------: | ---------------------------------- |
| `title`       | `String` | The name of the new product        |
| `description` | `String` | The description of the new product |
| `price`       | `Number` | The price of the new product       |

### GET /api/v1/products

Get all products that exists

| Parameter   | Type     | Description |
| :---------: | :------: | ----------- |
| -           | -        | -           |

### GET /api/v1/product/:id_product

Get a specific product from its id

| Parameter    | Type     | Description             |
| :----------: | :------: | ----------------------- |
| `product_id` | `String` | The id of the product |

### GET /api/v1/product/:id_product/verify

Verify that a product exists from its id

| Parameter    | Type     | Description             |
| :----------: | :------: | ----------------------- |
| `product_id` | `String` | The id of the product |

### PATCH /api/v1/product/:id_product

Update a product information from its id

| Parameter     | Type     | Description                    |
| :-----------: | :------: | ------------------------------ |
| `product_id`  | `String` | The id of the product          |
| `title`       | `String` | The name of the product        |
| `description` | `String` | The description of the product |
| `price`       | `Number` | The price of the product       |

### PATCH /api/v1/product/:id_product/quantity_op/:quantity

Add or remove quantity of a product from its id

| Parameter    | Type     | Description                                                          |
| :----------: | :------: | -------------------------------------------------------------------- |
| `product_id` | `String` | The id of the product                                                |
| `quantity`   | `String` | The quantity you want to add (positive nbr) or remove (negative nbr) |

### PATCH /api/v1/product/:id_product/increment

Increment a product's quantity from its id

| Parameter    | Type     | Description                                                          |
| :----------: | :------: | -------------------------------------------------------------------- |
| `product_id` | `String` | The id of the product                                                |

### PATCH /api/v1/product/:id_product/decrement

Decrement a product's quantity from its id

| Parameter    | Type     | Description                                                          |
| :----------: | :------: | -------------------------------------------------------------------- |
| `product_id` | `String` | The id of the product                                                |

---

## Orders
