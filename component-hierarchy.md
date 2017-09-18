# React Component Hierarchy
## Functional Component Hierarchy
+ `App`
    + `NavBar`
    + `MainPage`
    + `Map`
    + `Footer`
## NavBar
+ `NavBar`
    + Components
        + `SessionButtonsContainer` + `SessionButtons`
            + State: `session`
        + `SearchBarContainer` + `SearchBar`
            + State: `spots`

**Note** All other components are rendered inside of `MainPage`

## Spots
+ `SpotIndexContainer` + `SpotIndex`
    + Route: `/#/spots`
    + State: `spots`, `users`
    + Components:
        + `SpotIndexItem`
            + State: `spots[:id]`, `users[:id]`, `ui`

+ `SpotShowContainer` + `SpotShow`
    + Route: `/#/spots/:spotId`
    + State: `spots[:id]`, `users[:id]`, `ui`
    + Components:
        + `ReviewIndexContainer` + `ReviewIndex`
            + Route: `/#/spots/:spotId/reviews`
            + State: `spots[:id]`, `users[:id]`, `reviews[:id]`, `ui`
        + `ReviewFormContainer` + `ReviewForm`
            + Route: `/#/spots/:spotId/reviews/new`
            + State: `errors.reviewForm`

+ `SpotFormContainer` + `SpotForm`
    + Route: `/#/spots/new`
    + State: `errors.spotForm`

## Bookings
+ `BookingIndexContainer` + `BookingIndex`
    + Route: `/#/users/:userId/bookings`
    + State: `spots`, `bookings`, `users`
    + Components:
        + `BookingIndexItem`
            + State: `spots[:id]`, `users[:id]`, `bookings[:id]`, `ui`

+ `BookingShowContainer` + `BookingShow`
    + Route: `/#/users/:userId/bookings/:bookingId`
    + State: `spots[:id], users[:id]`, `bookings[:id]`, `ui`

+ `BookingFormContainer` + `BookingForm`
    + Route: `/#/users/:userId/bookings/new`
    + State `errors.bookingForm`

## Session
+ `SessionFormContainer` + `SessionForm`
    + Route: `/#/login` and `/#/signup`
    + State: `errors.login`

## SpotSearch
+ `SpotSearchIndexContainer` + `SpotSearchIndex`
    + Route: `/#/`
    + State: `ui`
    + Components:
        + `SpotSearchIndexItem`
        + `MapContainer` + `Map`
        + State: none