# Frontend Routes

Component organization:
* `Root`
  * `App`
    * `Navbar`
    * (main component here, changes based on route specified in `App`)
    * `Footer`

The following routes will render components between NavBar and Footer:

* `/`
  * `Splash`
  * `HomeEventsIndex`
    * `HomeEventsIndexItem`
  * `CategoriesIndex` 

* `/login`
  * `SessionForm`

* `/signup`
  * `SessionForm`

* `/users/:userId`
  * `ProfileComponent`
  * `EventIndex`
    * `EventItem`
  * There will be two event index components rendered: one for ticketed events, one for liked events

* `/events/:eventId`
  * `EventShow`

* `/events/:eventId/tickets`
  * `TicketingForm`

* `/categories/:categoryId`
  * `SearchEventIndex`
    * `SearchEventItem`