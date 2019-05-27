# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `POST /api/users` - sign up

+ `POST /api/users/:id` - profile

### `session`
+ `POST /api/session` - log in

+ `DELETE /api/session` - log out

### `spots`
+ `GET /api/spots`  - return all spots filterd by params

+ `GET /api/spots/:id` - return single spot, by id.

+ `POST /api/spots` - create a new spot 

+ `PATCH /api/spots/:id` -update a existing spot 

+ `DELETE /api/spots/:id` -remove a spot 

### `bookings`
<!-- + `GET /api/bookings` - get all existing bookings  -->

+ `POST /api/spots/:id/bookings` - create a new booking

+ `PATCH /api/bookings/:id` - edit a booking 

+ `DELETE /api/bookings/:id` - remove a booking

### `reviews`
+ `GET /api/spots/:id/reviews` - return all reviews

+ `POST /api/spots/:id/reviews` - create a new review

+ `PATCH /api/spots/:id/reviews/:id`- edit a review

+ `DELETE /api/spots/:id/reviews/:id` - remove a review

