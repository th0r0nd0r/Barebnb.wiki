# Database Schema
## `users`

| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key|
`username`|string|not null, indexed
`email`|string|not null, indexed, unique
`img_url`|string|not null
`password_digest`|string|not null
`session_token`|string|not null, indexed, unique
`created_at`|datetime|not null
`updated_at`|datetime|not null
+ `img_url` has a default image at the database level

## `spots`

| column name | data type | details |
| --- | --- | --- |
`id`|integer|not null, primary key
`title`|string|not null
`body`|string|not null
`img_url`|string|not null
`host_id`|integer|not null, indexed, foreign key
`created_at`|datetime|not null
`updated_at`|datetime|not null
+ `host_id` references `users`

## `reviews`

| column name | data type | details |
| --- | --- | --- |
`id`|integer|not null, primary key
`body`|string|not null
`author_id`|integer|not null, indexed, foreign key
`spot_id`|integer|not null, indexed, foreign key
`created_at`|datetime|not null
`updated_at`|datetime|not null
+ `author_id` references `users`
+ `spot_id` references `spots`
+ index on `[:spot_id, :author_id], unique: true`

## `bookings`

| column name | data type | details |
| --- | --- | --- |
`id`|integer|not null, primary key
`guest_id`|integer|not null, indexed, foreign key
`spot_id`|integer|not null, indexed, foreign key
`checkin`|datetime|not null
`checkout`|datetime|not null
`created_at`|datetime|not null
`updated_at`|datetime|not null

+ `guest_id` references `users`
+ `spot_id` references `spots`
+ index on `[:spot_id, :author_id], unique: true`

