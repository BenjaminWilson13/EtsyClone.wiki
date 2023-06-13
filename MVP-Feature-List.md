Customey, an ecommerce app, is a website where users are able post their custom made goods for sale to other users of the site. Users may comment and rate products based on their experiences with them. 

## 1. New account creation, log in, log out, and guest/demo login
* Users can sign up, log in, and log out.
* Users can use a demo login to try the site.
* Users can't use certain features without logging in (like posting characters and commenting on them).
* Logged in users are directed to their profile page which displays their characters.
* Logged out users are directed to a page displaying several recent character posts.

## 2. Hosting on Render

## 3. Products
* Logged in users can post tabletop Products.
* Logged in users can edit and delete their own Products.
* All users can view a sampling of the most recent Products.

## 4. Shopping Cart
* Logged in users will have a shopping card they can add items to for purchase. 
* User's shopping cart will persist between sessions. 
* Logged out users will not have a shopping but instead a login/signup form button. 

## 5. Comments
* Logged in users can add comments and ratings to products they're interested in. 
* Logged out users will not be able to comment or rate, but will be able to see the comments that have been left. 
* Logged in users can delete their comments and ratings. 

## 6. Categories
* When a logged in user creates a product, they can add it to a category. 
* Categories make finding products easier for users looking for specific products. 

## 7. Production README
* This app is a clone of the website Etsy
* Start the development environment by first running `pipenv install -r requirements.txt`. CD into the react-app directory and run `npm install` then `npm start`. Start a new terminal at the root of the application and enter the command `pipenv run flask run`
* Technologies used - React, Flask, Python, JavaScript, Redux, Flask-Form, HTML5, CSS3

* Link to live site - 
* Link to Wiki docs - https://github.com/BenjaminWilson13/EtsyClone/wiki

## 8. Bonus Features
Categories: Users will be able find products based on what category the product falls under. 
Favorites: Users will be able to create and maintain a list of favorite items on their account. 