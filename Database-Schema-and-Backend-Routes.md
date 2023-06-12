# Database Schema and Backend Routes

## Database Schema
* Database Schema Link - https://dbdiagram.io/d/64878747722eb77494d66cb1
![Database Schema](https://media.discordapp.net/attachments/196747874552381440/1117924523220684800/image.png?width=1208&height=816)


## Backend Routes

### Users
`GET /api/users/`
* Returns the information for all users

`GET /api/users/:id`
* Returns the information for one user

### Sessions
`GET /api/auth/`
* Returns the information for the logged in user

`POST /api/auth/signup`
* Signs a new user up

`POST /api/auth/login`
* Logs in a user

`DELETE /api/auth/`
* Logs out a user

### Products
`GET /api/products/`
* Returns the information for all Products

`POST /api/products/`
* Creates a new product

`GET /api/products/:id`
* Returns the information for one product

`DELETE /api/products/:id`
* Deletes a product

### Shopping Cart
`GET /api/shopping-cart/`
* Returns the information for all shopping-cart

`POST /api/shopping-cart/`
* Purchases items in the shopping cart and clears the shopping cart

`GET /api/shopping-cart/:id`
* Returns the information for one shopping-cart

`PUT /api/shopping-cart/:id`
* Adds an item to a card

`DELETE /api/shopping-cart/:id`
* Deletes a shopping-cart

`DELETE /api/shopping-cart/:id/products/:productId`
* Deletes an item from a shopping cart

