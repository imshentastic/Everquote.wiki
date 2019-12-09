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
    * `NoteShow`
* `/notebooks`
    * `NotebookIndex`
        * `NotebookIndexItem`
    * `NotebookShow`
* `/shortcuts`
    * `ShortcutIndex`
* `/tags`
    * `TagIndex`
        * `TagIndexItem`
* `/tags/new`
    * `TagForm`
* `/tags/:TagId`
    * `NotesShow with tag parameters`
* `/tags/:TagId/edit`
    * `TagForm`
* `/trash`
    * `NoteIndex with trashed:true`

Note: Notebooks and tags are deleted immediately, whereas notes are put in trash where they can be restored