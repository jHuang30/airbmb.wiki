
# Database Schema  
## Users  
|Column|Type|Details|
|---|:-:|---|
|id|integer|not null, primary key|
|email|string|not null, indexed, unique|
|fname|string|not null|
|lname|string|not null|
|password_digest|string|not null|
|session_token|string|not null, indexed, unique|
|created_at|datetime|not null|
|updated_at|datetime|not null|  

* index on `email, unique: true`  
* index on `session_token, unique: true`  

## Spots
|Column|Type|Details|
|---|:-:|---|
|id|integer|not null, primary key|
|title|string|not null|
|host_id|integer|not null, foreign key|
|price|integer||
|lat|float|not null|
|long|float|not null|
|description|text|not null|
|address|text|not null|
|num_bedrooms|integer|not null|
|num_beds|integer|not null|
|num_guests|integer|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|  

* `host_id` refers to `users`  

## Bookings
|Column|Type|Details|
|---|:-:|---|
|id|integer|not null, primary key|
|spot_id|integer|not null, foreign key|
|owner_id|integer|not null, foreign key|
|guest_id|integer|not null, foreign key|
|num_guest|integer|not null|
|start_date|datetime|not null |
|end_date|datetime|not null |
|created_at|datetime|not null|
|updated_at|datetime|not null|  

* `spot_id` refers to `spot`
* `owner_id` refers to `user`
* `guest_id` refers to `user`

## Reviews
|Column|Type|Details|
|---|:-:|---|
|id|integer|not null, primary key|
|spot_id|integer|not null, foreign key|
|user_id|integer|not null, foreign key|
|body|text|not null|
|rating|integer|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|  
 
* `spot_id` refers to `spot`
* `user_id` refers to `user`

## Amenities
|Column|Type|Details|
|---|:-:|---|
|id|integer|not null, primary key|
|name|string|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null| 

## Amenities_Spots
|Column|Type|Details|
|---|:-:|---|
|id|integer|not null, primary key|
|amenity_id|integer|not null, indexed, foreign key|
|spot_id|integer|not null, indexed, foreign key|
|created_at|datetime|not null|
|updated_at|datetime|not null| 

* `amenity_id` refers to `Amenities`
* `spot_id` refers to `spot`

