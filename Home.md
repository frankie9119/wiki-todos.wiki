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

