## Frontend Routes

Components are organized as follows:

* `root`
  * `App`
    * `NavBar`
    * (main component)
    * `Footer`

The following routes, defined in `App` will render components between `NavBar` and `Footer`.

* `/`
  * `Splash`
* `/login`
  * `LoginForm`
* `/signup`
  * `SignUpForm`
* `/categories`
  * `CategorySortedEvents`
* `/events`
  * `EventIndex`
* `/events/:eventId`
  * `EventShowPage`
* `/users/:userId`
  * `UserAccountPage`
* `/users/:userId/bookmarks`
  * `UserBookmarkedEvents`
* `/create`
  * `EventCreationPage`