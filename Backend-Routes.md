## Backend Routes

# HTML

* `GET /` - `StaticPagesController#root`

# API Endpoints

`users`

* `GET /api/users` - returns the users information for listings can be used for search feature
* `POST /api/users` - sign up

`session`

* `POST /api/session` - log in
* `DELETE /api/session` - log out

`listings`

* `GET /api/listings` - returns relevant listings (filtered by `location / price` 
* `GET /api/listings/:id` - returns listing
* `POST /api/listings` - creates a listing
* `PATCH /api/listings/:id` - edits a listing
* `DELETE /api/listings/:id` - deletes a listing

`comments`

* `POST /api/comments` - comment on a listing
* `DELETE /api/comments/:id` - delete a comment

`ratings`

* `POST /api/ratings` - rate a listing
* `DELETE /api/ratings/:id` - delete a rating


`likes`

* `POST /api/likes` - likes a comment
* `DELETE /api/likes/:id` - removes a like


