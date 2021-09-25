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

* By clicking the desired date and time, the interface will automatically begin the computation and start the countdown timer from that exact moment. The user can choose any date or time he/she wants to choose.


## Code:

## To-Do Task:

### HTML:

![To-DoHTML](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP5/ToDoHTML.png)

### TypeScript:

![To-DoTS](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP5/TodoTypeScript.png)

![To-DoTS2](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP5/TodoTypeScript2.png)

## Countdown Timer:

### HTML:

![CountdownTimerHTML](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP5/TimerHTML.png)

### TypeScript:

![CountdownTS](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP5/TimerCode1.png)

![CountdownTS1](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP5/TimerCode2.png)

![CountdownTS2](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP5/TimerCode3.png)
