# Frontend Routes

The components will be structured like so:
* `Root`
  * `App`
    * `NavBar`
    * (main components here)
    * `Footer`

The following routes, defined under `App`, will render components between NavBar and Footer:

* `/`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/feed`
  * `BlogIndex`
    * `BlogIndexItem`
* `/users/:userId`
  * `ProfileComponent`
  * `BlogIndex`
    * `BlogIndexItem`
* `/blogs/new`
  * `BlogForm`
* `/blogs/:blogId`
  * `BlogShow`
* `/blogs/:blogId/edit`
  * `BlogForm`