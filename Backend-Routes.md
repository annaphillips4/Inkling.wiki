# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Users
* A user can sign in to use the website's features
  * `POST /api/login`
* A user can sign up to be able to use the website's features
  * `POST /api/signup`

## Notebooks
* A logged in user can CRUD notebooks to organize their notes.
  * `GET /api/notebooks`
  * `POST /api/notebooks`
  * `PUT /api/notebooks/<int:notebook_id>`
  * `DELETE /api/notebooks/<int:notebook_id>`

## Notes
* A logged in user can CRUD notes.
  * `GET /api/notes`
  * `POST /api/notes`
  * `PUT /api/notes/<int:note_id>`
  * `DELETE /api/notes/<int:note_id>`

