#Sample State

```js
{
  entities: {
    products: {
      1: {
        id: 1,
        title: "LibTech Snowboard 158cm"
        body: "Used 5 times last season",
        price: 260,
        sellerId: 25,
        lat: 40.7831,
        lng: -73.968565,
        sold: false,
        category: "Winter Sports"
        imageUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
        favoredUsersIds: [25]
      },
      2: {
        id: 2,
        title: "Lost Mayhem Quiver Killer"
        body: "A must have for any surfer in LA",
        price: 375,
        sellerId: 15,
        lat: 34.0522,
        lng: 118.2437,
        sold: false,
        category: "Surf"
        imageUrl: https://unsplash.com/photos/oC32cy4x-ZA,
        favoredUsersIds: [25]
      },
      3: {
        id: 3,
        title: "OneWheel XR"
        body: "Like snowboarding on concrete",
        price: 1300,
        sellerId: 25,
        lat: 44.0522,
        lng: 101.2437,
        sold: false,
        category: "Skate",
        imageUrl: https://www.google.com/url?sa=i&source=images&cd=&ved=2ahUKEwj7__Onxs_eAhWCZd8KHTlxBkUQjRx6BAgBEAU&url=https%3A%2F%2Fwww.riverboundsports.com%2Fonewheel%2F&psig=AOvVaw3ZdOqiHFguuyOuLjZM_-_-&ust=1542135963010216,
        favoredUsersIds: [15]
      }
    },
    users: {
      15: {
        id: 15,
        username: "Josh James",
        productIds: [2],
        favoredIds: [3],
        reviewId: [1],
        chats: null,
        rating: 4.6 
      },
      25: {
        id: 25,
        username: "Linda May",
        productIds: [4, 25, 33],
        favoredIds: [6, 17], 
        reviewId: null,
        chats: [1],
        rating: 4.9 
      }
    },
    messages: { 
       5: {
         id: 5,
         authorId: 25,
         productId: 3,
         chatId: 2,
         messageBody: "The price is firm"
       }
    },
    chats: {
       1: {
         id: 1,
         userId: 25,
         messageId: 5
       }
    },
    reviews: {
       1: {
         id: 1,
         body: "Great working with you."
         rating: 4.7,
         authorId: 15,
         reviewedUserId: 25
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    productForm: ["Product title cannot be blank", "Product description cannot be blank", "Price must be filled in"],
  },
  session: { currentUserId: 25 }
}
```
