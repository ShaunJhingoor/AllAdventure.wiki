# Backend Routes

## HTML 

* `get \` - static page/ home page 

## API endpoints 
### `users`

* `post /api/users` - Sign up

### `session` 

* `POST /api/session` - login
* `DELETE /api/session/` - logout

### `reviews` 

* `GET api/reviews` - return relevant reviews (filtered by strong params)
* `GET api/reviews/:id` - returns specific review
* `POST api/reviews` - can create a review
* `PATCH api/reviews/:id` - can edit a review
* `DELETE api/reviews/:id` - remove a review

### `trails` 

* `GET api/trails` - can see all the trails 
* `GET api/trials/:id` - can see a specific trail
