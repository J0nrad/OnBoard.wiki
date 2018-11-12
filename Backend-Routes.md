# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns the user information of their displayed products and for the User's Search feature
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `products`
+ `GET /api/products` - returns relevant products (filtered by `data`/`params`)
+ `GET /api/products/:id` - returns product
+ `POST /api/products` - creates a product
+ `PATCH /api/products/:id` - edit a product
+ `DELETE /api/products/:id` - remove a product

### `favorites`
+ `GET /api/users/:id/favorites` - returns a list of favorite products
+ `POST /api/users/:id/favorites` - favorite a product
+ `DELETE /api/users/:id/favorites/:id` - remove a favorite product

### `reviews`
+ `GET /api/users/:id/reviews` - returns users reviews and rating
+ `POST /api/users/:id/reviews` - write a review of a user

### `chats`
+ `GET /api/users/:id/chats` - returns chats 

### `messages`
+ `GET /api/users/:id/chats/messages` - returns message for user
+ `POST /api/users/:id/chats/messages/:id` - create a new message
+ `DELETE /api/users/:id/chats/messages/:id` - remove a message from chat



