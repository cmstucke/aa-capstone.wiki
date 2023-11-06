| Request       | Purpose  | Return Value |
| ------------- | -------- | ------------ |
| GET /api/auth/ | This fetch is sent updon intial app load and on subsequent refreshes. It returns an object representing the current user if user is logged in. | `{ 'id': INT, 'username': STRING, 'email': STRING }`
| POST /api/login/ | This fetch attempts to login a user with the provided credentials. It returns an object representing the current user, if validation succeeds. | `{ 'id': INT, 'username': STRING, 'email': STRING }`
| GET /api/logout/ | This fetch logs out a user. Upon success, it returns an object containing a success message. | `{'message': 'User logged out'}`
| POST /api/signup/ | This fetch attempts to create a new user with the provided credentials. It returns an object representing the current user, if validation succeeds. | `{ 'id': INT, 'username': STRING, 'email': STRING }`
| GET /api/users/shops | This fetches all the user's created shops and returns them in an array of objects. | `[{...user_shop_1}, {...user_shop_2}]`
| GET /api/users/products | This fetches all the user's created products and returns them in an array of objects. | `[{...user_product_1}, {...user_product_2}]`