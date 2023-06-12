# Database Schema and Backend Routes

## Database Schema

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
* Creates a new products

`GET /api/products/:id`
* Returns the information for one products

`DELETE /api/products/:id`
* Deletes a products

### Shopping Cart
`GET /api/shopping-cart/`
* Returns the information for all shopping-cart

`POST /api/shopping-cart/`
* Creates a new shopping-cart

`GET /api/shopping-cart/:id`
* Returns the information for one shopping-cart

`PUT /api/shopping-cart/:id`
* Edits the information for one shopping-cart

`DELETE /api/shopping-cart/:id`
* Deletes a shopping-cart

`POST /api/characters/:id/shopping-cart/`
* Creates a new comment for a specific shopping-cart
