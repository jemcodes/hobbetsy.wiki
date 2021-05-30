# User Stories

## Sign Up

As an unregistered, unauthorized user, I want to be able to sign up for Hobbetsy via a sign-up form.
* When I'm on the /signup page:
    * I would like to be able to enter my email, username, and password.
    * I would like Hobbetsy to log me in upon successful completion of the sign-up form.
        * So that I can access the site's functionality
* When I enter invalid information on the sign-up form:
    * I would like Hobbetsy to inform me of the validations I did not pass, and repopulate the form with my valid entries (except my password)
         * So that I can retry without needing to reenter any valid data.
* When I am successfully signed up:
    * I would like to be directed to the product feed
        * So that I can browse products

## Log In

As a registered, unauthorized user, I want to be able to log in to Hobbetsy via a log-in form.
* When I'm on the /login page:
    * I would like to be able to enter my email and password.
    * I would like Hobbetsy to log me in upon successful completion of the log-in form
        * So that I can access the site's functionality
* When I enter invalid data on the log-up form:
    * I would like Hobbetsy to inform me of the validations I did not pass, and repopulate the form with my valid entries (except my password)
        * So that I can retry without needing to reenter any valid data.
* When I am successfully logged in:
    * I would like to be directed to the product feed
        * So that I can browse products.

## Demo User

As an unregistered, unauthorized user, I would like an easy-to-find button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
* When I'm on either the /signup or /login pages:
    * I would like to be able to click a Demo User button to log me in and allow me access as a normal user.
        * So that I can test the site's features and functionality without needing to enter credentials.

## Log Out

As a logged-in user, I want to log out via an easy-to-find log-out button on the navigation bar.
* While on any page of the site:
    * I would like to click a log-out button to leave my account and be redirected to a page displaying the gatewall
        * So that I can easily leave the site and keep my information secure.
* When I am successfully logged out:
    * I would like to be directed to the gatewall
        * So that I can verify I've been logged out or, if I need to log back in, I can view my options to regain access to the site.

## Product Listings

As a logged-in user I want to be able to view a feed of available products.
* When I'm viewing the /products page:
    * I would like to be able to click an Add To Cart button from /products/:id page
        * So that I can purchase the items I've shopped for

## Shopping Cart

As a logged-in user I want to be able to interact with my shopping cart.
* When I'm viewing the /cart page:
    * I would like to be able to click a Remove From Cart button 
        * So that I can delete items from my cart.
    * I would like to be able to click a Checkout button
        * So that I can complete my order.
* When I have successfully checked out:
    * I would like to be rerouted to a confirmation page 
        * So that I can verify that my order has been processed
* When I click continue shopping button:
    * I would like to be rerouted to /products page
        * So that I can continue my shopping experience 

## Ratings/Reviews

As a logged in user I want to be able to create a review/rating on a /products/:id page
* When I am viewing the /products/:id page
    * I would like to be able to create a review/rating on that product
        * So that I can share my experience and insight on the product with other users
    * I would like to be able to read all review/rating on that product
        * So that I can be a more informed user
    * I would like to be able to update a review/rating that I have created on that product
        * So that I can give an ongoing account of my experience with that product
    * I would like to be able to delete a review/rating that I have created on that product
        * So that I can remove my review/rating

## Search

As a logged in user I want to be able to look up an individual product by its name
* When I am searching for a product on the navigation bar
    * I would like to be able to find the product
        * So that I can learn more or purchase the product
* When I find a product in the search results
    * I would like to be able to click on the desired product
        * So that I am redirected to the selected product page

## Categories - Future Implementation 

As a logged-in user I want to be able to see a list of categories
* When I am browsing 
    * I would like to be able to click on a category
        * So that I can find related products.

## Favorites - Future Implementation 

As a logged-in user I want to be able to favorite a product listing.
* When I click to like a product
    * I would like that product added to my list of favorites.
        * So that I can keep track of what I might like to purchase. 
* When I navigate to my favorites page
    * I would like to see my list of favorite products. 
        * So that I can view the products I have liked.
    * I would like to be able to remove a product from my favorite list.
        * So that I can keep my favorites list curated the way I want.
