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

