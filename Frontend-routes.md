## Frontend Routes
Our components are organized as follows:
+ `Root`
  + `App`
    + `NavBar`
      + `SearchBar`
    +  `Main Components`
    + `Footer`

### Main Component

+ `/`
  + `splash`  
    + `search form`
    + `SpotsIndex` 
      + `SpotsIndexItem`

+ `/users/:userId/bookings`
  + `BookingsIndex`
    + `BookingIndexItem`

+ `/spots`
  + `SpotsIndex` 
    + `SpotsIndexItem`

+ `/spots/new`
  + `SpotsForm`

+ `/spots/:id`
  + `SpotComponent`
    + `ReviewsIndex`
      + `ReviewsIndexItem`
    + `BookingRequest`
  + `MapComponent`
  + `ReviewForm`

+ `/spots/:id/edit`
  + `SpotForm`


+ `/spots/:id/review/:reviewId/edit`
  + `EditReviewForm`

