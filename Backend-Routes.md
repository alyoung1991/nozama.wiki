# `users`
* `GET` `/api/users/:id` - get user account information
* `POST` `/api/users` - create new user account

# `session`
* `POST` `/api/session` - login
* `DELETE` `/api/session` - logout

# `products`
* `GET` `/api/products` - products index
* `GET` `/api/products/:id` - product show
* `GET` `/api/products/search` - show products based on search criteria

# `departments`
* `GET` `/api/departments` - departments index
* `GET` `/api/departments/:id` - department show
* `GET` `/api/departments/search` - show products based on department

# `reviews`
* `POST` `/api/reviews/:id` - create review
* `PATCH` `/api/reviews/:id` - edit review
* `DELETE` `/api/reviews/:id` - delete (current logged in user's) review

# `cart_items`
* `GET` `/api/cart_itmes` - (logged in user's) cart items index
* `POST` `/api/cart_itmes/:id` - add/edit quantity of (logged in user's) cart item
* `DELETE` `/api/cart_itmes/:id` - remove (logged in user's) cart item