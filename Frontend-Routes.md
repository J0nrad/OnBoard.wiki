## Frontend Routes
Our components are organized as follows:
+ `Root`
  + `App`
    + `NavBar`
    + (main component goes here)
    + `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

+ `/`
  + `Splash`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`
+ `/ProductsFeed`
  + `ProductsIndex`
    + `ProductsIndexItem`
+ `/users/:userId`
  + `ProfileComponent`
  + `ProductsIndex`
    + `ProductsIndexItem`
  + `FavoriteComponent`
    + `FavortiesIndex`
      + `FavoritesIndexItem`
  + `ChatsComponent`
    + `ChatsIndex`
      + `ChatsIndexItem`
    + `MessagesComponent`
  + `ReviewsComponent`
    + `ReviewsIndex`
+ `/products/new`
  + `ProductForm`
+ `/products/:productId`
  + `ProductShow`
+ `/products/:productId/edit`
  + `ProductForm`
+ `/users/:userId/favorites/new`
  + `FavoritesForm`
+ `/users/:userId/favorites/favoritesId`
  + `FavoritesShow`
+ `users/:userId/favorites/favoritesId`
  + `FavoritesFrom`
+ `users/:userId/reviews/new`
  + `ReviewsForm`
+ `users/:userId/reviews`
  + `ReviewsForm`
+ `users/:userId/reviews/reviewerId`
  + `reviewsForm`
