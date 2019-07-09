#  Database Schema

## `users`
|    column name    |  datatype  |          details           |
|-------------------|------------|----------------------------|
|`id`                 |  integer   |not null, primary key       |
|`fname`              |  string    |                            |
|`lname`              |  string    |                            |
|`email`              |  string    |not null, indexed, unique   |
|`organizer_title`    |  string    |                            |
|`password_digest`    |  string    |not null                    |
|`session_token`      |  string    |not null, indexed, unique   |
|`created_at`         |  datetime  |not null                    |
|`updated_at`         |  datetime  |not null                    |
* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_many` `organized_events`, `likes`, `ticketings` (optional)
* `has_many` (through) `liked_events`, `tickets`, ``ticketed_events


## `events`
|    column name    |  datatype  |          details             |
|-------------------|------------|------------------------------|
|`id`                 |  integer   |not null, primary key         |
|`title`              |  string    |not null, indexed             |
|`body`               |  string    |not null                      |
|`location`           |  string    |not null                      |
|`start_date`         |  datetime  |not null, indexed             |
|`end_date`           |  datetime  |not null                      |
|`image_url`          |  datetime  |not null                      |
|`organizer_id`       |  integer   |not null, indexed, foreign key|
|`category_id`        |  integer   |not null, indexed, foreign key|
|`created_at`         |  datetime  |not null                      |
|`updated_at`         |  datetime  |not null                      |
* index on `title`
* index on `date_time`
* `category_id` references `categories` 
* `organizer_id` references `users` 
* `has_many` `likes`, `tickets`
* `has_many` (through) `ticketings`, `attendees`, `likers`

## `tickets`
|    column name    |  datatype  |          details             |
|-------------------|------------|------------------------------|
|`id`                 |  integer   |not null, primary key         |
|`type`               |  string    |not null                      |
|`description`        |  string    |not null                      |
|`price`              |  integer   |not null                      |
|`num_available`      |  integer   |not null                      |
|`onsale_date`        |  datetime  |not null                      |
|`expiry_date`        |  datetime  |not null                      |
|`event_id`           |  integer   |not null, indexed, foreign key|
|`created_at`         |  datetime  |not null                      |
|`updated_at`         |  datetime  |not null                      |
* index on `event_id`
* `event_id` references `events`

## `ticketing`
|    column name    |  datatype  |          details             |
|-------------------|------------|------------------------------|
|`id`                 |  integer   |not null, primary key         | 
|`ticket_id`          |  integer   |not null, indexed, foreign key|
|`buyer_id`           |  integer   |not null, indexed, foreign key|
* `ticket_id` references `tickets`
* `buyer_id` references `users`

## `categories`
|    column name    |  datatype  |          details             |
|-------------------|------------|------------------------------|
|`id`               |  integer   |not null, primary key         |
|`name`             |  string    |not null, indexed             | 
|`created_at`       |  datetime  |not null                      |
|`updated_at`       |  datetime  |not null                      |
* index on `name, unique: true`   
* has_many `events`

## `likes`
|    column name    |  datatype  |          details             |
|-------------------|------------|------------------------------|
|`id`               |  integer   |not null, primary key         | 
|`event_id`         |  integer   |not null, indexed, foreign key|
|`liker_id`         |  integer   |not null, indexed, foreign key|
* `event_id` references `events`
* `liker_id` references `users`
