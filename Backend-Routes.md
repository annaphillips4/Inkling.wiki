# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Users
* A user can sign in to use the website's features
  * `POST /api/login`
* A user can sign up to be able to use the website's features
  * `POST /api/signup`
* A logged in user can also view other collaborator's tasks
  * `GET /api/user/:id`

## Notebooks
* A logged in user can CRUD notebooks to organize their notes.
  * `GET /api/notebooks`
  * `POST /api/notebooks`

  * `GET /api/notebooks/#notebookId`
  * `PUT /api/notebooks/#notebookId`
  * `DELETE /api/notebooks/#notebookId`

## Notes
* A logged in user can CRUD notes.
  * `GET /api/notes`
  * `GET /api/notebooks/#notebookId/notes`
  * `POST /api/notebooks/#notebookId/notes`

  * `GET /api/notes/#notesId`
  * `PUT /api/notes/#notesId`
  * `DELETE /api/notes/#notesId`

