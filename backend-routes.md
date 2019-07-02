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
* `GET /api/events/:id` - return event
* `DELETE /api/events/:id` - deletes specified event

### `ticket`
* `GET /api/tickets/` - returns index of tickets
* `DELETE /api/tickets/:id` - deletes specified ticket

### `ticketings`
* `GET /api/ticketings`- returns index of ticketings
* `GET /api/ticketings/:id`- returns ticketing
* `POST /api/ticketings` - creates ticketing (purchase of ticket)
* `DELETE /api/ticketings/:id`- removes ticketing (after event occurs)

### `categories`
* `GET /api/categories` - returns index of categories
* `GET /api/categories/:id` - returns category

### `likes`
* `GET /api/likes` - returns index of likes
* `POST /api/likes` - creates a like
* `DELETE /api/likes/:id` - removes like