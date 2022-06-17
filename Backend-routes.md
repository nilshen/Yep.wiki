### HTML
* GET  / - StaticPagesController#root

### API Endpoints
### users
* GET  /api/users - returns the user information of displayed comments and for the User Search feature
* POST /api/users - sign up

### session
* POST  /api/session - log in
* DELETE  /api/session - log out

### comments
* GET  /api/comments - returns relevant comments (filtered by data/params)
* GET  /api/comments/:id - returns comment
* POST  /api/comments - creates a comment
* PATCH  /api/comments/:id - edit a comment
* DELETE  /api/comments/:id - remove a comment

### likes
* POST  /api/likes - like a comment
* DELETE  /api/likes/:id - unlike a comment