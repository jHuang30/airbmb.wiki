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
    + `search form` <!--  need this one?  -->

+ `/users/:userId`
  + `ProfileComponent`

+ `/users/:userId/bookings`
  + `BookingsIndex`

+ `/spots`
  + `SpotsIndex` 

+ `/spots/new`
  + `SpotsForm`

+ `/spots/:id`
  + `SpotComponent`
    + `ReviewsIndex`
    + `BookingRequest`

+ `/spots/:id/edit`
  + `SpotForm`

+ `/spots/:id/reviews/new`
  + `ReviewForm`

+ `/spots/:id/review/:reviewId/edit`
  + `EditReviewForm`

