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
* `PATCH` `/api/listings/:id/rentals/update` - Updates a booking
* `DELETE` `/api/listings/:id/rentals` - Cancels a booking

### `Reviews`
* `POST` `/api/listings/:id/reviews` - Posts a review on a listing(only after rentals_id has been confirmed)
* 'PATCH' `/api/listings/:id/reviews/update` - Edits and Updates a review
* `DELETE` `/api/listings/:id/reviews` - Deletes a review


### BONUS => `Listings`
* `GET` `/api/listings` - Returns all the listings available in the area
* `GET` `/api/listings/:id` - Returns a show page of a particular listings
* `POST` `/api/listings` - Creates a listing
* `PATCH` `/api/listings/:id` - Updates/Edits a listing
* `DELETE` `/api/listings/:id` - Removes a listing