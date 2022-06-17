# Backend Routes

# Users

* GET /api/users  returns the list of all users
* GET /api/users/:id returns a user/profile
* POST /api/users : sign up
* PATCH /api/users/:id update user/profile 
* DELETE /api/users/:id:  delete user's profile

# Session

* POST /api/session login
* DELETE /api.session logout

# Posts

* GET /api/posts returns all post 
* POST /api/posts/:id creates a post
* PATCH /api/posts/:id edit user's post
* DELETE /api/posts/:id remove a post

# Comments
* POST /api/comments creates comment
* PATCH /api/comments/:id edit comment
* DELETE /api/comments/:id deletes comment

# Friends

* GET /api/friends get all user's friends
* POST /api/friends/:id create friend's request
* DELETE /api/friends/:id defriend someone or reject a friend's request

# Likes

* POST /api/likes likes a post or comment
* DELETE /api/likes/:id unlikes a post or comment