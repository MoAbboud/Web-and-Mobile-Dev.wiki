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

![TimerApp](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP5/TimerinAppFolder.png)

![2Apps](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP5/2Apps.png)

![Module.ts](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP5/AppComponent.png)

***
## Design:

![Display1](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP5/Display.png)

I 

![Display2](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP5/Display1.png)

![Display3](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP5/Display2.png)

![Display4](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP5/Display4.png)

![Display5](https://github.com/MoAbboud/Web-and-Mobile-Dev/blob/main/Documentation/ICP5/Display5.png)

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
