## HTML

* `GET / StaticPagesController#root`

## API Endpoints

### `Users`

* `POST /api/users/` - Sign up page
* `GET /api/users/:id` - User information page 

### `Session`

* `POST /api/session` - Log in user
* `DELETE /api/session` - Log out user

### `Events`

* `GET /api/events` - View list of events
* `GET /api/events/:event_id` -View single event info
* `POST /api/events` - Create and host a new event
* `DELETE /api/events/:event_id` - Withdraw or remove an event

### `Categories`

* `GET /api/category` - View lift of events sorted by category
