# Back-End Routes

## Product Listings

 - GET `/api/products/` ⇒ allows user to view all products listed

 - GET `/api/products/:id`  ⇒ allows user to view a specific product


## Shopping Cart

 - GET `/api/users/:id/cart`  ⇒ allows user to view all products added to their cart

 - POST `/api/users/:id/cart/products/:id`   ⇒ allows user to add a product to their cart

 - DELETE `/api/users/:id/cart/products/:id`   ⇒ allows user to delete a product from their cart

 - DELETE `/api/users/:id/cart/` ⇒ allows user to checkout


## Reviews and Ratings

 - POST `/api/products/:id/reviews`  ⇒  allows user to create a review/rating on a product

 - GET `/api/products/:id/reviews` ⇒  allows user to view all reviews and ratings on a product

 - PUT `/api/products/:id/reviews/:id`  ⇒ allows the user to update their review/rating

 - DELETE `/api/products/:id/reviews/:id`  ⇒ allows the user to delete their review/rating


## Favorites - Future Implementation

 - POST `/api/favorites`  ⇒ allows user add a product to their favorites list

 - GET `/api/favorites` = > allows user to view a list of their favorited products

 - DELETE `/api/favorites/:id`  ⇒ allows user to delete a favorited product