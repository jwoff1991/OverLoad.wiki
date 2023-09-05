
## Users
### Sign Up
As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
When I'm on the /signup page:
I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
I would like the website to log me in upon successful completion of the sign-up form.
So that I can seamlessly access the site's functionality
When I enter invalid data on the sign-up form:
I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
So that I can try again without needing to refill forms I entered valid data into.
### Log in
As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
When I'm on the /login page:
I would like to be able to enter my email and password on a clearly laid out form.
I would like the website to log me in upon successful completion of the lob-up form.
So that I can seamlessly access the site's functionality
When I enter invalid data on the log-up form:
I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
So that I can try again without needing to refill forms I entered valid data into.
### Demo User
As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
When I'm on either the /signup or /login pages:
I can click on a Demo User button to log me in and allow me access as a normal user.
So that I can test the site's features and functionality without needing to stop and enter credentials.
### Log Out
As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
While on any page of the site:
I can log out of my account and be redirected to a page displaying recent articles.
So that I can easily log out to keep my information secure.

## 1. Articles
### Create Articles

As a logged in user, I want to be able to post new Articles.
When I'm on the /new-article page:
I can write and submit a new article.
So that I can share my thoughts and memes with my friends.

### Viewing Articles
As a logged in or logged out user, I want to be able to view a selection of the most recent Articles.

When I'm on the /articles page:
I can view the ten most recently posted articles.
So that I can read and interact with the thoughts and memes of my friends.
As a logged in or logged out user, I want to be able to view a specific articles and its associated article comments and FauxLikes.

When I'm on the /articles/:id page:
I can view the content of the articles, as well as the associated comments.
I can add comments to the article.

### Updating articles
As a logged in user, I want to be able to edit my articles by clicking an Edit button associated with the article on the article details page or my articles page.
When I'm on the /articles/:id, or /users/:id/articles pages:
I can click "Edit" to make permanent changes to articles I have posted.
So that I can fix any errors I make in my articles.

### Deleting articles
As a logged in user, I want to be able to delete my articles by clicking a Delete button associated with the FauxTweet on the article details page or my articles page
When I'm on the /articles/:id, or /users/:id/articlespages:
I can click "Delete" to permanently delete a articlesI have posted.
So that when I realize I shouldn't have publicly said something, I can easily remove it.


## 2. Comments
### Create Comments
As a logged in user, I want to be able to post new comments.
When I'm on the /articles/:id page:
I should be able to click on the "create comment" button.
I can write and submit a new comment on an article.

### Viewing Comments
As a logged in or logged out user, I want to be able to view a selection of the most recent comments on a article.
When I'm on the /articles/:id page:
I can view all posted comments.

### Updating Comments
As a logged in user, I want to be able to edit my comments by clicking an Edit button associated with the comment.
When I'm on the /articles/:id, or /users/:id/articles pages:
I can click "Edit" to make permanent changes to comments that I have posted.
So that I can fix any errors I make in my comments.

### Deleting Comments
As a logged in user, I want to be able to delete my comments by clicking a Delete button associated with the comment.
When I'm on the /articles/:id, or /users/:id/articlespages:
I can click "Delete" to permanently delete a Comment I have posted.
So that when I realize I shouldn't have publicly said something, I can easily remove it.


## 3. Following
Logged in users can follow and unfollow other users.
Logged in users can view their followers and who they follow.


## Reading List
Logged in users can add to and remove from their reading list.
Logged in users can view their reading list.

## Future Implementation/Bonus Features
Likes
Logged in users can like and unlike posts
Bonus Features
AWS Implementation
When submitting a post, logged in users can upload image files of approved file extensions.
Search
Logged in users can search other user's profiles and view them.
Footer
