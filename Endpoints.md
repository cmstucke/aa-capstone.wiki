| Request       | Purpose  | Return Value |
| ------------- | -------- | ------------ |


| GET /api/auth/ | This fetch is sent updon intial app load and on subsequent refreshes. It returns an object representing the current user if user is logged in. | 
`{
'id': INT,
'username': STRING,
'email': STRING
}`


| Example       | How it's used          | What the output/result is |
