![image](https://github.com/PjSingh22/Zesty/assets/47789898/3480b33b-9f6d-48d2-8181-2f132232c376)

### Backend Routes
## Users
`GET /api/users/`
* Returns the information for all users

`/api/users/:id`
* Returns the information for one user

## Session
`GET /api/auth/`
* Return the information for the logged in user

`POST /api/auth/signup`
* Signs a new user up

`POST /api/auth/login`
* Logs in a user

`DELETE /api/auth/`
* Logs out a user

## Listings
`GET /api/listings`
* Returns all listings

`POST /api/listings`
* Creates a listing

`PUT /api/listings/:id`
* Updates a listing

`DELETE /api/listings/:id`
* Deletes a listing

## Reviews
`GET /api/listings/:id/reviews`
* Get all reviews for a listing

`POST /api/listings/:id/reviews`
* Create a review for a listing

`PUT /api/listings/:id/reviews/:id`
* update a review for a listing

`DELETE /api/listings/:id/reviews/:id`
* Delete a review for a listing

## Liked
`POST /likes`
* Create a like for an item

`DELETE /likes/`
* Deletes a like for an item

## follows
`POST /follows`
* Create a follow for a user

`DELETE /follows`
* Delete a follow for a user
