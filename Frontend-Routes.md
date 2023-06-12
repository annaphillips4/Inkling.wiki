# User-facing routes

## Log in page

### `/login`

This page displays a log in form

  * `GET /login`
  * `POST /login`

## Sign up page

### `/signup`

This page displays a signup form.

  * `GET /signup`
  * `POST /signup`

## Landing page

### `/`

This page displays the home page when a user is not logged in.

  * `GET /`

## Note page

### `/app/notebook/:notebookId/note/:noteId`

This page displays the current note.

  * `GET /app/notebook/:notebookId/note/:noteId`
  * `POST /app/notebook/:notebookId/note/:noteId`
  * `PUT /app/notebook/:notebookId/note/:noteId`
  * `DELETE /app/notebook/:notebookId/note/:noteId`