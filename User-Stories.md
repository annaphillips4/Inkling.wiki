# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, first name, last name, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a landing page.
      * So that I can easily log out to keep my information secure.

## Notebooks

### Creating a Notebook

* As a logged in user, I want to be able to create new notebooks.
  * When I'm on the `/app` page:
    * I can add a notebook by clicking in a field labeled 'Add a Notebook' and enter a name for a new notebook.
      * So that I can organize my notes.

### Viewing Notebooks

* As a logged in user, I want to be able to view my notebooks.
  * When I'm on the `/app` page:
    * I can view all of my notebooks on the sidebar.

### Updating Notebooks

* As a logged in user, I want to be able to edit my notebooks by right clicking on the notebook, selecting 'Rename Notebook' and editing the field.
  * When I'm on the `/app` page:
    * I can edit my notebooks by right clicking on the notebook, selecting 'Rename Notebook' and editing the field.
      * So that I can fix any errors I make in my notebooks.

### Deleting Notebooks

* As a logged in user, I want to be able to delete my notebooks by right clicking on the notebook, selecting 'Delete Notebook.'
  * When I'm on the `/app` page:
    * I can delete my notebooks by right clicking on the notebook, selecting 'Delete Notebook.'
      * So that when I realize a notebook is unnecessary I can delete it permanently.

## Notes

### Creating a Note

* As a logged in user, I want to be able to create new notes in my notebooks.
  * When I'm on the `/app` page:
    * I can add a note by clicking a 'Add a New Note' button under my 'Notes' section in the sidebar.
      * So that I can organize my notes into my notebooks.

### Editing a Note

* As a logged in user, I want to be able to edit the name of my note.
  * When I'm on the `/app/notebook/:notebookId/note/:noteId` page:
    * I can edit the name of a note by clicking the note's name.

### Deleting Notes

* As a logged in user, I want to be able to delete my notes.
  * When I'm on the `/app/notebook/:notebookId/note/:noteId` page:
    * I can click the button 'Delete' from the top note bar.
      * So that I can delete lists permenantly.

## Rich-text editing

 * As a logged in user, I want save and edit notes in rich text format.
  * When I'm on the `/app/notebook/:notebookId/note/:noteId` page:
    * I want to create my note in rich text, so I can edit the layout, color, and fonts.

## Search

* As a logged in user, I want to be able to search my notes.
  * When I am on the `/app` page:
    * I can search the name of my notes by clicking in the search bar and typing the name of the note I want to find.

## Auto-save

* As a logged in user, I want the app to save my note automatically without having to click the 'Save' button.
  * When I am on the `/app/notebook/:notebookId/note/:noteId` page:
    * As I am typing, my note should be saved automatically

## Print

* As a logged in user, I want to be able to print my notes.
  * When I am on the `/app/notebook/:notebookId/note/:noteId` page:
    * I can print my note by clicking the 'Print' button in the top note bar.

## Dark-mode

* As a logged in user, I want to be able to change the note theme to dark-mode.
  * When I am on the `/app` page:
    * I can click the toggle switch in the top bar to change the site's theme.