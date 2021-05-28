# Backend Routes


## HTML

* `GET /` `StaticPagesController#root`


## API Endpoints


### `users`
* `GET /api/users` 
* `POST /api/user` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `parks`
* `GET /api/parks` - returns relevant parks (filtered by `data`/`params`)
* `GET /api/parks/:id` - return park 

### `trails`
* `GET /api/trails` - returns relevant trails (filtered by `data`/`params`)
* `GET /api/trails` - returns park

### `reviews`
* `GET /api/reviews` - returns relevant reviews (filtered by `data`/`params`)
* `GET /api/reviews/:id` - returns review 
* `POST /api/reviews` - creates a review
* `PATCH /api/reviews/:id` - edit a review
* `DELETE /api/reviews/:id` - remove a review

### `photos`
* `GET /api/photos` - returns relevant photos (filtered by `data`/`params`)
* `GET /api/photos/:id` - returns photo
* `POST /api/photos` - creates a photo
* `DELETE /api/photos/:id` - remove a photo
