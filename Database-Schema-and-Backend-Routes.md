## Database Schema
<img width="620" alt="image" src="https://github.com/jwoff1991/OverLoad/assets/129722365/c2281b3d-f858-44ee-bd53-8b7c116a4565">


## Backend Routes
### Users
GET /api/users/
Returns the information for all users

GET /api/users/:id
Returns the information for one user

### Sessions
GET /api/auth/
Returns the information for the logged in user

POST /api/auth/signup
Signs a new user up

POST /api/auth/login
Logs in a user

DELETE /api/auth/
Logs out a user

### Articles
Get /api/articles
Returns the information for all articles

POST /api/new-article
Creates a new article

GET /api/articles/:id
Returns the information for one article

PUT /api/articles/:id
Edits a current article

DELETE/api/articles/:id
Deletes the current article

### Articles
GET /api/articles/:id/comments
Returns the comment information for one article

POST /api/articles/:id/comments/new
Creates a new comment based of article id

PUT /api/articles/:id/comments/:id
Edits a current comment

DELETE /api/articles/:id/comments/:id
Deletes the current article

### FOLLOWS
GET api/user/:userid/follows
Returns all the information on users the logged in user is following

PUT api/user/:userid/follows
Allows logged in user to add others to his/her follow list

DELETE api/user/:userid/follows
Allows logged in user to delete users from follow list

### Reading List
GET api/user/:userid/readinglist
Returns all the information on current users reading list

POST api/user/:userid/readinglist/:articleId
Add the atricle information to users reading list

PUT api/user/:userid/readinglist/:articleId
Allows user to edit his current reading list

DELETE api/user/:userid/readinglist/:articleId
Removes article from users reading list


