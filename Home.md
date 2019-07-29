INTRODUCTION:

The TO-DO app is an application that helps people to manage tasks. It can simplify the file of everyone, from professionals to private users.
The user can add new tasks to the list, when the task is done it can be marked as completed or deleted.
The app is very easy to use and has a minimalistic design.

ARCHITECTUAL AND DESIGN:

This app has been created by using the Model-View-Controller (MVC): an architectural design pattern that separated three main functionalities: Model, View and Controller.
MVC has been used here to add dynamical functionality, the user can add new task without reloading the page like Single Page Application (SPA).

MODEL: is the central component of the pattern. It is the application's dynamic data structure, independent of the user interface. It directly manages the data, logic and rules of the application.

VIEW: Any representation of information such as a chart, diagram or table. It displays, manages the user interaction with the application, manipulates DOM structure and represents its functionality.
 
CONTROLLER: Accepts input and converts it to commands for the model or view.


 
PROGRAM SPECIFICATION:

Description:

Controller Object – controls interactions between Model and View.

PARAMETERS: model object and view object

PROTOTYPES:

•	setView (loads and initialize the view)
•	setView (loads and initialize the view)
•	showAll (displays all items in the todo-list)
•	showActive (renders uncompleted tasks)
•	showComplited(renders completed tasks)
•	addItem (creates new todo task, saving it in the local storage by adding ID)
•	editItem (starts editing mode of todo task by matching with the correct ID)
•	editItemSave (successfully edits item and save the changing by using matched ID)
•	editItemCancel (cancels the item editing mode)
•	removeItem (removes item from to-do-list and storage by using its ID as a parameter)
•	removeCompletedItems (removes all completed tasks)
•	toggleComplete (gives ID and updates the state of completeness of task in the storage)
•	toggleAll (change the state of completeness of the tasks: on/off)

Model Object – creates new Model instance and connects it with the storage.

PARAMETERS: storage object

PROTOTYPES:

•	create (creates a new todo model and saves it in the storage)
•	read (finds and returns a model in storage, if the query isn’t given, returns everything)
•	update (updates a model, every action based on unique ID)
•	remove (removes a model from storage)
•	removeAll (removes all data from storage)
•	getCount (counting active, completed and total tasks by finding the in the storage)
View Object – manipulates DOM structures attached to user interaction. It has two simple entry points:

•	bind ( takes a todo application event and registers the handler)
•	render(renders the given command with the options)

Storage Object:

•	manages data storage by using the local session storage.

Helpers:

•	a bunch of helper methods for querying the selectors and encapsulating the DOM

Template:

•	delivers template function to display list items, change button states, escape characters


TESTING RESULTS:


TWO BUGS FOUND MANUALLY:

1.	Type mistake:

o	./js/controller.js (line 95)
o	controller.protorype.adddItem

Fixed: I removed a “d”.

2.	The input has been associated with a class:

o	./index.html

<input class=”toggle-all” type=”checkbox”>
<label for=”toggle-all”>Mark all as completed</label>
		
		Fixed: <input class=”toggle-all” id=”toggle-all” type=”checkbox”>


JASMINE UNIT TESTING:

In order to understand the tests result, download the whole repository from GitHub, go in the folder called “TEST”, open SpecRunner.html in your browser.

Here is a list of the tests run:

♣	'should show entries on start-up’
o	the ‘todo’ array should be empty, when the application starts
♣	‘should show all entries without "all" route’
o	shows total count of the tasks, array can be empty or filled it with the tasks
♣	‘should show active entries’
o	the completed tasks which are set to false (completed = false)
♣	'should show completed entries'
o	the completed tasks which are set to true (completed = true)
♣	'should show the content block when todos exists'
o	create a list of the tasks, when they exist
♣	'should highlight "All" filter by default'
o	sets 'all' as default, takes total count, even if it's empty
♣	'should toggle all todos to completed'
o	updates all tasks as completed (model component)
♣	'should update the view'
o	updates the status as completed (view component)
♣	'should add a new todo to the model'
o	adds new task to the list
♣	'should remove an entry from the model'
o	removes todo task (model component), empty array


AUDIT PERFORMANCE:

Loading page


Files loaded




Adding Todos



AUDIT COMPETITOR’S APP:

Loading:



Files loaded:




Adding todos:




AUDIT COMPARISION:

The audit was performed using Developer Tools in Google Chrome browser on a Mac OS machine.

The table bellows shows the results of comparison between two our application (todos-app) and Todolistme.
Why I did this comparison? Comparing the results helps to optimaze the beter solution and helps by choosing the best method to create in the future similar application. Also allows us to see if we can do something to make our application faster.


Todos-app
Todolistme
Loading time
30.3ms
84.7ms
Transferred
45.2kb
128kb
JS memory heap
2.5MB – 3.7MB
11.0MB – 25.5MB





ADIT CONCLUSION:

Todos-app
	PROS (+)
•	basic design (faster to load)
•	Page load faster
•	Easy to read code
•	Low memory consumption
•	Page doesn’t need a large amount of memory
•	Simple application, light, no heavy fonts, animations, style 

CONS (-)
•	Very limited functionality
•	Local storage

Todolistme
	PROS (+)
•	Many functionalities
•	Remotely storage

CONS (-)
•	Slow loading time
•	Google Ads
•	To many global variables

***

