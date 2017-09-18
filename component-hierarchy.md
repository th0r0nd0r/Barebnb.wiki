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
    + State: `spots[:id], users[:id]`, `ui`

+ `SpotFormContainer` + `SpotForm`
    + Route: `/#/spots/new`
    + State `errors.spotForm`

