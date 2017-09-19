# Routes

## API Endpoints

### `users`
+ `POST /api/users` - sign up

### `spots`
+ `GET /api/spots` - returns spots and map from the Spot Search feature
+ `GET /api/spots/:id` - returns spot
+ `POST /api/spots` - creates a spot
+ `PATCH /api/spots/:id` - edit a spot
+ `DELETE /api/spots/:id` - remove a spot

### `reviews`
+ `POST /api/spots/:id/reviews` - creates a review
+ `PATCH /api/spots/:spotId/reviews/:reviewId` - edit a review
+ `DELETE /api/spots/:spotId/reviews/:reviewId` - remove a review

### `bookings`
+ `GET /api/users/:userId/bookings` - returns a users's bookings
+ `POST /api/users/:userId/bookings` - creates a booking
+ `PATCH /api/users/:userId/bookings/:bookingId` - edit a booking
+ `DELETE /api/spots/:userId/bookings/:bookingId` - remove a booking

### `sessions`
+ `POST /api/session` - creates a new session
+ `DELETE /api/session` - destroys the current session
---
## Frontend Routes

+ `/login`
+ `/signup`
+ `/users/:userId` - user homepage, with bookings
+ `/spots/new` - create a spot
+ `/spots/:spotId` - spot show
+ `/spots/:spotId/edit` update a spot
+ `/users/:userId/bookings/new` - create a booking
+ `/users/:userId/bookings/:bookingId/edit` - edit a booking