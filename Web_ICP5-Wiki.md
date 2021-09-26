# ICP 5 Wiki

1. To-Do List.
2. Countdown Timer.

***

## Overview:

In the beginning, I needed to install angular on my machine.

1. I visited the [Node.js](https://nodejs.org/en/) website. Clicked on the 14.17.6 LTS, which downloaded a file and I continued with the installation to make sure Node.js has been successfully installed.

![Node](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP5/NodeJSPic.png)

2. Next I visited [Angular CLI](https://angular.io/cli) page that had further details about installing Angular on my machine using:

**ng new To-Do**

**cd To-Do**

**ng serve**

![Angular1](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP5/AngularCode.png)

3. The To-Do directory in which the ICP 5 assignment will be typed was ready to use. **ng serve** was used so that a local development server is deployed and the code would be compiled and displayed in the web browser by using the link **http://localhost:4200/**. It is constantly running so whatever change is made in the backend, it will loaded automatically into the web browser.

4. When the directory is successfully created and running without errors, I began adding references to the bootstrap in the **angular.json** file in the directory. I added the following lines to the scripts line:

![Angular.json](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP5/AngularJson.png)

"./node_modules/jquery/dist/jquery.min.js",
"./node_modules/popper.js/dist/popper.js",
"./node_modules/bootstrap/dist/js/bootstrap.min.js",
"./node_modules/jquery/dist/jquery.slim.min.js",
"./node_modules/popper.js/dist/umd/popper.min.js",
"./node_modules/bootstrap/dist/js/bootstrap.min.js"

and to the styles line:

"src/styles.css",
"./node_modules/bootstrap/dist/css/bootstrap.min.css"

5. Once the scripts were added, I was ready to continue with the project. I first completed the To-Do list task and then created a sub folder inside the app folder called **Timer**. Through the Angular 5 tutorial that was provided in the assignment, I was able to use one of the methods taught to include 2 projects in one.

![2Apps](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP5/2Apps.png)

* I created the subfolder Timer that will be a new component which will be added to the first app, which is the to-do task. I was able to build the timer application inside this subfolder that contains an html, typescript, and css file. Once that is done, I can reference the Timer component in the **app.module.ts** file.

![Module.ts](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP5/AppComponent.png)

* In the NgModule class, I add to the declarations the **TimerComponent** in addition to the **import { TimerComponent } from './Timer/Timer.component'** which will work as a reference to the Timer component files. I will discuss this more in the code, but for starters in order to reference the Timer component HTML file, in the main app HTML file I added the **<app-timer></app-timer>**.

***
## Design:

![Display1](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP5/Display.png)

* The design is very simple, I focused mainly on the functionality of the application and understanding how Angular works.
* The To-Do task is in the beginning and the Countdown Timer task is at the bottom.

![Display2](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP5/Display1.png)

* Using the input field at the top, the user can add the information he/she wants to add as part of the to-do list. As demonstrated in the screenshot above, I already added 2 values and entered a third which I will add in the next screenshot.

![Display3](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP5/Display2.png)

* After entering the information "Test1, test2, test3", the text in the input field is added to the list and connected with a delete button that can be used to remove the element from the to-do list. The next screenshot will demonstrate what will happen if we delete "test2" from the list, by clicking on the delete button.

![Display3](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP5/Display3.png)

* After deleting "test2", all the elements stay in the same order they were before deletion. Therefore when the delete occurs, it occurs at the exact same spot where the element want, so the list isn't reorganized or effected by a delete to the first, last or middle element.

![Display4](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP5/Display4.png)

* Next is the countdown task, which is also has a simple design elements. Using the input date time picker button at the far right of the input element, a small table will open that will allow the user to select the exact data and time he/she wishes to choose to start the countdown timer.

![Display5](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP5/Display5.png)

* By clicking the desired date and time, the interface will automatically begin the computation and start the countdown timer from that exact moment. The user can choose any date or time he/she wants to choose. Moreover, to add more clarity to the interface, I display to the user the exact date and time that the user has chosen to start the countdown timer.


## Code:

## To-Do Task:

### HTML:

![To-DoHTML](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP5/ToDoHTML.png)

* Since the To-Do and Timer HTML codes are in separate files yet the Timer Component is referenced inside the To-Do HTML code and they are both connected through the **app.module.ts** page.
* Through the scripts that I added in the **angular.json**, I was able to include bootstrap to my project. Using the container, row, and column classes that are built in bootstrap, I organized my interface to make it more responsive.

1. In the first row, I included the title of the task to separate between the To-Do task and the countdown timer.
2. Next I added another row, that contains 2 columns, one for the input and the other for the button.

* The input element contains **[(ngModel)]="newTask"** Which will provide bidirectional data binding of information between typescript and html. Using this technique, we can reference data through the **newTask** back to the typescript. Through the "Add Task" button an **click** property is used that will trigger the function **addToList()** which will be used to push tasks entered in the input element into an array of tasks. I will discuss this more when we reach the typescript code.

3. Next is the 3rd row that will contain the **ngFor** directive, which is used to constantly repeat a section of the HTML over and over again according to the amount of values that are found in the **items** array. The repeated code will be in the form of 2 columns, the first will have the string which is the information the user entered to be part of the to-do list in the input element at the top, and the second column will contain the delete button which will allow the user to delete the item if it is completed or he/she doesn't want to do it anymore.

4. Finally at the bottom of the page, I added the **<app-timer></app-timer>** which is a reference to the Timer component HTML, which I will talk about in the Timer section at the bottom.

### TypeScript:

![To-DoTS](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP5/TodoTypeScript4.png)

1. At the top of the page we can find the import methods that reference and allow the directives and methods to function.
2. Next we have the **@Component** which contains the **selector** that identifies this directive in the template. Also we can find the **templateUrl** which contains the reference to the html file that will be used to reference all the html elements and design. Finally we have the **styleUrls** that contains the reference to the CSS file which contains all the CSS attributes and modifications to the design.
3. In the **export class AppComponent()** we can start creating and initializing all the variables and methods in typescript that we wish to integrate into the project. First we being with declaring the **items** array that will contain the tasks the users have entered.

![To-DoTS2](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP5/TodoTypeScript3.png)

4. The typescript file contains the 2 methods, the **addtolist()** and **deleteTask(index: number)**:
* The addtolist() contains an **if-statement** that checks the input field if it is empty or not, if it is empty we don't want to add an empty field with a delete button, so only when the input field is not empty, a new task will be pushed into the **items** array.
* The **deleteTask(index: number)**, the parameter indicates the index at which position the user wants to delete the task he/she wants to get rid of. Then using **this.items.splice(index, 1);** we remove the item at the location of the index and we indicate the amount of items we want to delete, which is just one.

## Countdown Timer:

### HTML:

![CountdownTimerHTML](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP5/TimerHTML.png)

1. Similarly like the To-do task, it has the same div elements, containers, rows, and columns, I will not explain it as before as it is the same.
2. The first row contains the span elements which display the days, hours, minutes, seconds. That contain the innerHTML components for each span that will be declared in the typescript.
3. The second row contains the input element which has the **type="datetime-local"** that will prompt the user a button, that when clicked will open a date and time picker which will automatically create a string with the date and time data. Using the **(input)="getTime($event)"** I am able to trigger an event in typescript called **getTime($event)** which will send the datetime string to the typescript where it will be saved in a string variable. Also I have a paragraph element that will display to the user more information about the date he/she selected.

### TypeScript:

![CountdownTS](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP5/TimerCode1.png)

1. Similarly to the first app component. The component class contains the selector, templateUrl, and styleUrl. Also included the import features that will be used in the typescript code.
2. The TimerComponent class implements the OnInit and OnDestroy.
* OnInit: That will allow us to call the **ngOnInit()** that will be used to create a start interval to start the countdown timer clock. The interval takes in a time interval in which a specified function **this.getTimeDifference();** will be called every interval period repeatedly, in this case it is 1000ms = 1 second. The function will be continuously and repeatedly called until the application is stopped or when **ngOnDestroy** is called.
* OnDestroy: Will allow us to call the **ngOnDestroy** function that will terminate the subscription variable and stop the countdown timer.
3. A **subscription** object is declared at the top of the class, the subscription object is known as an observable which will provide support for passing data throughout the application. It will be used at the bottom functions which will be discussed at the end.
4. Next I created a date variable that contains the current date and time information. After that I declared the basic information needed for time elements, such as declaring the amount of milliseconds in a second, hours in a day, minutes in an hour, seconds in a minute. Then initializing the elements that will be used to display the values in the HTML interface: **timeDifference**, **secondsToDday**, **minutesToDday**, **hoursToDday**, and **daysToDday**.
5. Finally we have the **getTimeDifference()** method that will get the difference of milliseconds between the user selected date and the current date time. As long as the difference is greater than zero, we will call the **this.allocateTimeUnits(this.timeDifference);** passing it the **timeDifference **value that we got from the beginning of the method, which is the difference in milliseconds.

![CountdownTS1](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP5/TimerCode2.png)

1. The **private allocateTimeUnits(timeDifference: number)** function, will take in the **timeDifference** and be processed in-order to display the count down timer values.
* To get the seconds from the milliseconds, we first divide the timeDifference with the number of milliseconds in a second modulo the number of seconds in a minute.
* To get the minutes from the milliseconds, we first divide the timeDifference with the number of milliseconds in a second multiplied with the number of minutes in an hour modulo the number of seconds in a minute.
* To get the hours from the milliseconds, we first divide the timeDifference with the number of milliseconds in a second multiplied with the number of minutes in an hour and number of seconds in a minute modulo the number of hours in a day.
* Finally, to get the days from the milliseconds, we first divide the timeDifference with the number of milliseconds in a second multiplied with the number of minutes in an hour and number of seconds in a minute and the number of hours in a day.
* When all the calculation is done, the values are then displayed in the HTML components that will be displayed for the user.
2. The **getTime(event: any)** stores the value that is entered into the input element in the HTML using a unidirectional flow of data from HTML to typescript. The string value that is entered is converted to a date using the **new Date();** and stored in a date variable **date** that is used in the **getTimeDifference()** function above.

![CountdownTS2](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP5/TimerCode3.png)

1. **ngOnInit()**: Declares the subscription object and adds an interval function that runs every 1000 milliseconds, which will call subscribe and take the function **this.getTimeDifference();**. As a result it will repeatedly run the function every second.

2. **ngOnDestroy()**: This function will call **this.subscription.unsubscribe();** function that will cause the subscribe function called in the **ngOnInit()** to stop and the interval will be halted so that the function will stop being called every seconds.


***

Video URL: https://youtu.be/n4enGb7Pz-k