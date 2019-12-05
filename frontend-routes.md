Frontend Routes
---

Component organization:
* `Root`
    * `App`
        * `NavBar` 
        * `Main Component`
        * `Footer`

The following frontend routes defined in `App` will render the components in `Main Component`.
* `/`
    * `Splash page`
* `/signup`
    * `SessionForm`
* `/login`
    * SessionForm
* `/notes`
    * `NoteIndex`
        * `NoteIndexItem`
* `/notes/new`
    * `NoteForm`
* `/notes/:noteId`
    * `NoteShow`
* `/notes/:noteId/edit`
    * `NoteForm`
* `/notebooks`
    * `NotebookIndex`
        * `NotebookIndexItem`
* `/notebooks/new`
    * `NotebookForm`
* `/notebooks/:notebookId`
    * `NotebookShow`
* `/notebooks/:notebookId/edit`
    * `NotebookForm`
* `/tags`
    * `TagIndex`
        * `TagIndexItem`
* `/tags/new`
    * `TagForm`
* `/tags/:TagId`
    * `TagShow`
* `/tags/:TagId/edit`
    * `TagForm`
