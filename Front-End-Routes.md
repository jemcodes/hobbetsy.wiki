# FRONT-END ROUTES

## User Session
 - POST `/signup` ⇒ User can sign up
 - GET `/signup` ⇒ User can sign up
 - POST `/login` ⇒ User can log in
 - GET `/login` ⇒ User can log in

## Product Listings
 - GET `/products` ⇒ User can see all product listings
 - GET `/products/:id` => User can see an individual listing
 --- Bonus Only: Come back to favorites / a heart on the navbar

## Shopping Cart
 - GET `/cart` => Users can view the contents of their cart

## Reviews and Ratings
 - GET `/products/:id/reviews` => Users can view all the reviews and ratings associated with that product
 - GET `/products/:id/reviews/new` => Users can see a form to create a new review and rating
 - PUT `/products/:id/reviews/:id/update` => User can see a form to update their review and rating
 - DELETE `/products/:id/reviews/:id` => User can see a delete button to remove their review and rating

## Search
  GET `/products/search` => Full text search in all products

## Favorites
  GET `/users/:id/favorites` => User can view all their favorited products