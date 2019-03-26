# Backend Routes

## HTML

* `GET/StaticPagesController#root`

## API Endpoints

### `Users`
* `GET` `/api/users` - returns the user information with the his/her own listings as well as the list of reserved listings
* `POST` `/api/users` - Sign Up

### `Session`
* `POST` `/api/session` - Log In
* `DELETE` `/api/session` - Log Out

### `Rentals`
* `POST` `/api/listings/:id/rentals` - Books a listing
* `DELETE` `/api/listings/:id/rentals` - Cancels a booking

### `Reviews`
* `POST` `/api/listings/:id/reviews` - Post a review on a listing(only after rentals_id has been confirmed)
* `DELETE` `/api/listings/:id/reviews` - Delete a review


### `Listings` => BONUS
* `GET` `/api/listings` - Returns all the listings available in the area
* `GET` `/api/listings/:id` - Returns a show page of a particular listings
* `POST` `/api/listings` - Create a listing
* `PATCH` `/api/listings/:id` - Update/Edit a listing
* `DELETE` `/api/listings/:id` - Remove a listing