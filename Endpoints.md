| Request       | Purpose  | Return Value |
| ------------- | -------- | ------------ |
| GET /api/auth/ | This fetch is sent updon intial app load and on subsequent refreshes. It returns an object representing the current user if user is logged in. | `{ 'id': INT, 'username': STRING, 'email': STRING }`
| POST /api/login/ | This fetch attempts to login a user with the provided credentials. It returns an object representing the current user, if validation succeeds. | `{ 'id': INT, 'username': STRING, 'email': STRING }`
| GET /api/logout/ | This fetch logs out a user. Upon success, it returns an object containing a success message. | `{'message': 'User logged out'}`
