PROGRAM SPECIFICATION:

Description:

Controller Object – controls interactions between Model and View.

PARAMETERS: model object and view object

PROTOTYPES:

•	setView (loads and initialize the view) •	setView (loads and initialize the view) •	showAll (displays all items in the todo-list) •	showActive (renders uncompleted tasks) •	showComplited(renders completed tasks) •	addItem (creates new todo task, saving it in the local storage by adding ID) • editItem (starts editing mode of todo task by matching with the correct ID) •	editItemSave (successfully edits item and save the changing by using matched ID) •	editItemCancel (cancels the item editing mode) •	removeItem (removes item from to-do-list and storage by using its ID as a parameter) •	removeCompletedItems (removes all completed tasks) •	toggleComplete (gives ID and updates the state of completeness of task in the storage) •	toggleAll (change the state of completeness of the tasks: on/off)

Model Object – creates new Model instance and connects it with the storage.

PARAMETERS: storage object

PROTOTYPES:

•	create (creates a new todo model and saves it in the storage) •	read (finds and returns a model in storage, if the query isn’t given, returns everything) •	update (updates a model, every action based on unique ID) •	remove (removes a model from storage) •	removeAll (removes all data from storage) •	getCount (counting active, completed and total tasks by finding the in the storage) View Object – manipulates DOM structures attached to user interaction. It has two simple entry points:

•	bind ( takes a todo application event and registers the handler) •	render(renders the given command with the options)

Storage Object:

•	manages data storage by using the local session storage.

Helpers:

•	a bunch of helper methods for querying the selectors and encapsulating the DOM

Template:

•	delivers template function to display list items, change button states, escape characters