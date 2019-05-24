# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `POST /api/users` 
- sign up

+ `POST /api/users/:id` 
- profile

### `session`
+ `POST /api/session` 
- log in

+ `DELETE /api/session` 
- log out

### `spots`
+ `GET /api/spots`  
- return all spots filterd by params

+ `GET /api/spots/:id` 
- return single spot, by id.

+ `POST /api/spots` 
- create a new spot 

+ `PATCH /api/spots/:id` 
- update a existing spot 

+ `DELETE /api/spots/:id` 
- remove a spot 


### `photos`
+ `POST /api/photos` 
  - create a new photo
+ `DELETE /api/photos/:id` 
  - remove a photo

### `reviews`
+ `POST /api/reviews` 
  - create a new review
+ `PATCH /api/reviews/:id`
  - edit a review
+ `DELETE /api/reviews/:id` 
  - remove a review

### `bookings`
+ `POST /api/bookings` 
  - create a new booking
+ `PATCH /api/bookings/:id`
  - edit a booking (primarily for status, maybe dates as well)
+ `DELETE /api/bookings/:id` 
  - remove a booking

### `amenities` (Primarily used for bonuses 2 & 3)
+ `POST /api/spots/:spot_id/amenities` 
  - create a new amenity
  - if amenity with same name already exists, will add row to joins table
+ `DELETE /api/spots/:spot_id/amenities/:id` 
  - remove row in amenities joins table

Note: photos, amenities, reviews, and bookings do not have any 'GET' routes as this data will always be associated with a specific spot and will be returned by the spots routes