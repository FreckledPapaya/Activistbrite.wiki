# HTML
* `GET / StaticPagesController#root`

# API Endpoints

### `users`
* `POST /api/users` - sign up
* `GET /api/users/:id` - returns user info, index of relevant events (liked and bought tickets)

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `events`
* `GET /api/events` - returns index of all events
* `GET /api/events/:id` - returns event
* `POST /api/events` - creates event
* `PATCH /api/events/:id` - updates event with edits
* `DELETE /api/events/:id` - deletes event

### `ticket`
* `GET /api/tickets/` - returns index of tickets
* `POST /api/tickets/` - creates ticket
* `PATCH /api/tickets/:id` - updates ticket with edits
* `DELETE /api/tickets/:id` - deletes ticket

### `ticketings`
* `GET /api/ticketings`- returns index of ticketings
* `GET /api/ticketings/:id`- returns ticketing
* `POST /api/ticketings` - creates ticketing (purchase of ticket)

### `categories`
* `GET /api/categories` - returns index of categories
* `GET /api/categories/:id` - returns category

### `likes`
* `GET /api/likes` - returns index of likes
* `POST /api/likes` - creates a like
* `DELETE /api/likes/:id` - removes like